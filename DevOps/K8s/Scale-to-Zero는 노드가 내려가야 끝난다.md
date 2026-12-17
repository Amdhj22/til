---
created: '2026-12-17 15:27'
updated: '2026-12-17 15:50'
tags:
  - til
  - kubernetes
  - keda
  - karpenter
  - devops
  - cost-optimization
publish: true
---

# TIL: Scale-to-Zero는 pod가 아니라 노드가 내려가야 끝난다

dev 환경의 GPU 추론 서버에 scale-to-zero를 적용하는 PR을 리뷰하며 배운 것.

## 상황

유휴 GPU 워커를 KEDA로 0까지 내리는 변경을 리뷰했다. 설정 자체는 단순했다. 막히는 곳은 설정이 아니라 "이게 정말 돈이 멈추는가", "내릴 때 안전한가"였다.

## 핵심

- **pod를 내려도 돈은 노드가 내려가야 멈춘다.** 클라우드는 인스턴스 단위로 과금한다. pod 층(HPA, KEDA)과 노드 층(Karpenter)은 서로 모르고 연쇄로 동작한다. 마지막 작업 종료 → cooldown 5분 → pod 0 → consolidateAfter 5분 → 인스턴스 종료. 과금은 약 10분 뒤에 끝난다
- **KEDA는 HPA의 대체가 아니라 확장이다.** 0↔1은 KEDA operator가, 1↔N은 KEDA가 만든 HPA가 처리한다. 같은 Deployment에 HPA를 따로 두면 충돌한다
- **스케일 신호는 대상 pod 밖에 있어야 한다.** GPU 워커가 아니라 작업을 접수하는 API 서버가 메트릭을 낸다. 그래야 0에서 다시 깨울 수 있다
- **진짜 난점은 scale-in 때의 종료 안전성이다.**
  - cooldown 직전에 들어온 작업은 KEDA가 못 본 채 0으로 내려갈 수 있다
  - SIGTERM 후 grace period 안에 작업을 되돌리지 못하면 SIGKILL된다
  - 중간 상태로 남은 작업이 inflight 메트릭에 계속 잡히면 replicas가 1에 고정된다
- **신호 지연도 있다.** 스크레이프 주기 + KEDA 폴링만큼 늦게 본다
- `ignoreNullValues: "false"`로 두면 메트릭이 비었을 때 0으로 보지 않고 현재 replicas를 유지한다. 대신 replicas 0에서 수집이 죽으면 0이 유지되니 알림이 필요하다
- ArgoCD와 쓰면 `ignoreDifferences`(`/spec/replicas`)와 `RespectIgnoreDifferences=true`가 둘 다 필요하다

## 왜 중요한가

위험 평가는 환경에 따라 달라진다. 이미 0인 상태에서 들어온 작업은 죽일 pod가 없어서 race가 없다. 유휴가 대부분인 dev에서는 낮은 확률의 race보다 확정된 GPU 비용이 더 크다. 피해도 "항상 1대"로 돌아가는 정도다. 같은 설정이 운영에서는 다른 판단이 된다.

cold start 시간은 측정하지 않았다. 스크레이프 → 폴링 → 노드 프로비저닝 → 이미지 pull → 모델 로딩을 전부 거치니 수 분 이상 걸릴 수 있다고 본다. 검증 필요.

처음에는 `minReplicaCount: 1`로 넣어서 어노테이션, 수집, KEDA 연결, GitOps 설정부터 검증하는 게 안전하다.

## 참고

- [[GPU Scale-to-Zero 패턴]] — 신호 경로, Karpenter 설정, 함정 전체
- [[KEDA]] — HPA와의 차이, ScaledObject 항목별 의미
- [[Karpenter Consolidation Long Init Pod]] — consolidation이 노드를 회수하는 조건
- [[KEDA + Prometheus + Karpenter로 GPU 워커 Scale-to-Zero 구현하기]] — 따라 할 수 있는 구현 순서

---

**Related**: [[K8s]] | [[DevOps]]
