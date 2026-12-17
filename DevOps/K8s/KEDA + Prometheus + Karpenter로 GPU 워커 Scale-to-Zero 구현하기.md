---
created: '2026-12-17 15:50'
updated: '2026-12-17 15:50'
tags:
  - til
  - kubernetes
  - keda
  - karpenter
  - prometheus
  - argocd
  - devops
  - cost-optimization
publish: true
---

# TIL: KEDA + Prometheus + Karpenter로 GPU 워커 Scale-to-Zero 구현하기

유휴 시간이 긴 GPU 워커를 0까지 내리는 구성을 순서대로 정리했다.

> [!warning] 끝까지 검증하지 않은 구성
> 리뷰 단계에서 정리한 구성이다. 클러스터에 적용해서 끝까지 동작하는 것을 확인하지 않았다. 확인하지 않은 항목은 [[#8. 검증 결과 (아직 확인하지 않음)]]에 남겼다.

## 상황

유휴 시간이 긴 GPU 워커를 replicas 1로 두면 GPU 인스턴스가 계속 과금된다.

목표는 두 가지다.

- 작업이 없으면 pod 0 → 노드 회수
- 작업이 오면 다시 1

왜 이런 구조인지(신호 위치, 두 층의 연쇄, scale-in 위험)는 [[Scale-to-Zero는 노드가 내려가야 끝난다]]와 [[GPU Scale-to-Zero 패턴]]에 있다. 이 글은 따라 할 수 있는 순서만 다룬다.

예시 이름은 이렇다.

| 이름 | 역할 |
|---|---|
| `api-server` | 작업 접수, 메트릭 노출 |
| `inference-worker` | GPU 워커 (스케일 대상) |
| `app_inflight_jobs` | 미완료 작업 수 메트릭 |
| `app` | namespace |
| `gpu` | Karpenter nodepool |

## 1. 왜 HPA만으로는 안 되는가

| | HPA | KEDA |
|---|---|---|
| 기본 신호 | 대상 pod의 CPU·메모리 | Prometheus, SQS, Kafka, cron 등 scaler |
| 다른 서비스의 값 | metrics adapter(prometheus-adapter 등)를 따로 설치·설정 | scaler 설정 몇 줄. KEDA가 adapter 역할을 겸함 |
| 0으로 내리기 | 기본 최소 1 | `minReplicaCount: 0` |
| 설정 리소스 | `HorizontalPodAutoscaler` | `ScaledObject` |
| 0↔1 판정 | 비율 계산 (`현재 replicas × 현재 값 / 목표 값`) | trigger가 active인가 (`activationThreshold` 초과) + `cooldownPeriod` |
| 동작 주체 | HPA controller | 0↔1은 KEDA operator, 1↔N은 KEDA가 만든 HPA |

짧게 풀면 이렇다.

- **신호.** GPU 워커는 유휴와 작업 중을 CPU로 구분하기 어렵다. 진짜 신호는 "대기 중인 작업 수"다. 이 값은 워커가 아니라 다른 서비스(API 서버의 DB)에 있다. HPA로 쓰려면 adapter가 필요하다.
- **0으로 내리기.** HPA에도 `HPAScaleToZero` feature gate가 있다. v1.37에서 beta(기본 활성)가 된 것으로 알려져 있다. GA는 아니다. Object/External 메트릭이 최소 하나 필요해서 adapter는 여전히 필요하다. 서드파티 출처라서 단정하지 않는다. kubernetes.io의 feature gates 문서로 확인이 필요하다.
- **HPA를 대체하지 않는다.** 1↔N은 KEDA가 만든 HPA(`keda-hpa-<이름>`)가 처리한다. 같은 Deployment에 HPA를 따로 두면 충돌한다.
- **0↔1은 비율이 아니다.** pod가 0이면 HPA 공식은 읽을 메트릭이 없어서 시작할 수 없다. KEDA는 trigger 값이 `activationThreshold`를 넘었는지만 본다.

상세는 [[KEDA]]에 있다.

## 2. Step 1 — 스케일 신호를 워커 밖에서 노출하기

신호가 워커 안에 있으면 0에서 다시 깨울 수 없다. 작업을 접수하는 `api-server`가 낸다.

- `/metrics`에 미완료 작업 수 gauge `app_inflight_jobs{status="..."}`를 노출한다
- 수집 실패와 "작업 없음"을 구분하도록 상태 지표 `app_inflight_jobs_up`도 같이 낸다. 알림에 쓴다

수집기가 대상을 찾도록 pod 어노테이션을 단다.

```yaml
podAnnotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "9090"
  prometheus.io/path: "/metrics"
```

- 메트릭 포트는 서비스 포트와 분리된 별도 리스너로 둔다. Service와 Ingress에는 노출하지 않는다
- 어노테이션 포트와 앱의 메트릭 포트가 어긋나면 에러 없이 메트릭만 빈다

## 3. Step 2 — ScaledObject 작성

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: inference-worker
  namespace: app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: inference-worker
  minReplicaCount: 0
  maxReplicaCount: 1
  pollingInterval: 30
  cooldownPeriod: 300
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://mimir-gateway.monitoring/prometheus
        query: sum(max by (status) (app_inflight_jobs))
        threshold: "1"
        activationThreshold: "0"
        ignoreNullValues: "false"
        customHeaders: X-Scope-OrgID=<tenant>
```

항목 정의는 [[KEDA#ScaledObject 예시]]에 있다. 여기서는 값을 왜 이렇게 골랐는지만 적는다.

- **`maxReplicaCount: 1`.** 용량을 늘리려는 게 아니다. 유휴 시간만 없애려는 것이다.
- **`max by (status)` 후 `sum`.** `api-server` replica가 여러 개면 같은 DB 집계를 각자 낸다. 그냥 `sum`하면 중복 합산된다. status별로 먼저 dedup한다.
- **`ignoreNullValues: "false"`.** 모를 때는 스케일하지 않는다. 기본값(true)은 빈 결과를 0으로 봐서 수집이 끊기면 조용히 scale-in된다.
- **`cooldownPeriod: 300`.** 짧으면 작업 사이사이에 내렸다 올렸다 하면서 cold start를 반복한다. 길면 절감이 줄어든다.

## 4. Step 3 — GitOps(ArgoCD)가 replicas를 되돌리지 않게 하기

KEDA가 바꾼 replicas를 ArgoCD가 OutOfSync로 보고 되돌린다. Application에 두 설정이 모두 필요하다.

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - RespectIgnoreDifferences=true
  ignoreDifferences:
    - group: apps
      kind: Deployment
      name: inference-worker
      jsonPointers:
        - /spec/replicas
```

- 둘 다 필요한 이유: `ignoreDifferences`는 diff 표시에서만 제외한다. sync 때도 덮어쓰지 않으려면 `RespectIgnoreDifferences=true`가 있어야 한다
- ScaledObject는 CRD다. KEDA가 먼저 설치돼 있어야 sync된다
- Helm 차트 밖의 ScaledObject는 multi-source Application에 raw manifest 디렉터리를 source로 하나 더 추가해서 같은 Application에 묶을 수 있다

## 5. Step 4 — Karpenter가 빈 GPU 노드를 회수하게 하기

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
```

위는 disruption 부분만 발췌했다. 워커는 이 nodepool에만 올린다.

```yaml
# inference-worker pod spec
nodeSelector:
  karpenter.sh/nodepool: gpu
```

pod를 내리는 것만으로는 과금이 멈추지 않는다. 노드가 종료돼야 멈춘다.

```
마지막 작업 → cooldown 5분 → pod 0 → consolidateAfter 5분 → 인스턴스 종료
```

- **전용화.** GPU nodepool에 taint가 없으면 다른 pod가 올라와 회수를 지연시킬 수 있다. NodePool에 taint를 걸고 워커에 toleration을 단다

```yaml
# NodePool: spec.template.spec.taints
taints:
  - key: dedicated
    value: gpu
    effect: NoSchedule
```

```yaml
# inference-worker pod spec
tolerations:
  - key: dedicated
    operator: Equal
    value: gpu
    effect: NoSchedule
```

- **회수를 막는 것.** PDB, `karpenter.sh/do-not-disrupt` 어노테이션, disruption budget. 워커에 걸려 있는지 확인한다
- consolidation이 노드를 회수하는 조건은 [[Karpenter Consolidation Long Init Pod]]에 있다. 노드 층 개념은 [[Karpenter/Overview|Karpenter]]를 본다

## 6. 켜기 전에 확인할 것

- **graceful shutdown.** 워커가 SIGTERM을 받으면 grace period 안에 진행 중 작업을 재시도 가능 상태로 되돌려야 한다. 안 되면 SIGKILL로 작업이 중간 상태에 남는다. 그 작업이 메트릭에 계속 잡혀서 replicas가 1에 고정된다. scale-in race는 [[GPU Scale-to-Zero 패턴]]에 있다
- **기존 고착 작업.** 이미 미완료 상태로 오래 남은 작업이 하나라도 있으면 쿼리가 계속 0보다 크다. scale-in이 한 번도 일어나지 않는다. 켜기 전에 조회한다
- **수집 경로.** pod 안에서 localhost로 curl하는 건 검증이 아니다. service mesh의 mTLS를 우회한다. 저장소에 시리즈가 실제로 들어오는지로 확인한다
- **단계적으로 켜기.** `minReplicaCount: 1`로 먼저 넣어서 어노테이션, 수집, KEDA 연결, GitOps 설정의 배선을 검증한다. 그다음 0으로 내린다

## 7. 검증 명령

```bash
# ScaledObject 상태: READY / ACTIVE
kubectl -n app get scaledobject inference-worker

# KEDA가 만든 HPA
kubectl -n app get hpa keda-hpa-inference-worker

# 유휴 약 10분 뒤 GPU 노드가 사라지는지
kubectl get nodes -l karpenter.sh/nodepool=gpu
```

저장소에는 직접 PromQL을 던져서 값을 확인한다.

```promql
sum(max by (status) (app_inflight_jobs))
```

## 8. 검증 결과 (아직 확인하지 않음)

아래는 모두 미확인이다. 확인하면 값과 함께 채운다.

- [ ] 유휴 시 실제로 replicas 0이 되는지
- [ ] GPU 노드가 실제로 회수되는지, 걸리는 시간
- [ ] 0→1 cold start 실제 소요 시간
- [ ] mesh 환경에서 수집기가 메트릭을 가져오는지
- [ ] 절감액
- [ ] `HPAScaleToZero`의 v1.37 beta 여부 (kubernetes.io 문서 기준)

## 9. 참고

- [[GPU Scale-to-Zero 패턴]] — 신호 경로, 함정, trade-off
- [[KEDA]] — HPA와의 차이, ScaledObject 항목, GitOps 설정
- [[Scale-to-Zero는 노드가 내려가야 끝난다]] — 이 구성의 교훈 요약
- [[Karpenter Consolidation Long Init Pod]] — consolidation 회수 조건

---

**Related**: [[K8s]] | [[DevOps]]
