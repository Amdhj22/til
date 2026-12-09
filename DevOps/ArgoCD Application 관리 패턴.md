---
created: '2026-12-09 17:19'
updated: '2026-12-09 17:19'
tags:
  - til
  - devops
  - argocd
  - gitops
  - app-of-apps
  - applicationset
publish: true
---

# ArgoCD Application 관리 패턴

App of Apps와 ApplicationSet을 "배포 방식"이라고 부르곤 하지만, 둘은 배포 전략이 아니다. Argo CD의 `Application` 오브젝트를 누가 어떻게 만들고 관리하느냐에 대한 패턴이다. Argo CD v3.6.1 문서와 소스 기준으로 정리한다.

## 배포 전략과 무엇이 다른가

"배포"라는 말에는 서로 다른 결정이 섞여 있다.

| 층 | 결정 | 예 |
|---|---|---|
| ① 무엇을 | 배포할 매니페스트 | Helm 차트, Kustomize, plain YAML |
| ② 어떤 단위로 | `Application` 하나 = Git의 한 경로를 한 클러스터/네임스페이스에 sync하는 단위 | |
| **③ 누가 Application을 만드나** | **Application 정의 자체의 관리** | **손으로 등록, App of Apps, ApplicationSet** |
| ④ 어떤 순서로 | sync 순서 | sync-wave, hook, RollingSync |
| ⑤ 어떻게 교체하나 | 배포 전략 | rolling update, blue/green, canary |

흔히 말하는 배포 방식은 ⑤다. App of Apps와 ApplicationSet은 ③이고, 공식 문서는 이 둘을 "Cluster Bootstrapping" 장에서 다룬다.

## 두 패턴의 구조

- **App of Apps**: "Application 매니페스트만 들어 있는 경로"를 sync하는 parent Application을 둔다. child는 Git에 손으로 쓴 YAML이다
- **ApplicationSet**: generator가 만든 파라미터 목록을 template에 넣어 Application을 생성한다. 별도 컨트롤러가 생성·갱신·삭제한다

핵심 차이는 child Application의 출처다. 하나는 사람이 쓴 YAML을 그대로 적용하고, 다른 하나는 규칙에서 생성한다.

## 비교

| | App of Apps | ApplicationSet |
|---|---|---|
| Application 정의 | Git에 앱마다 YAML 하나 | Git에 템플릿 하나 + 규칙 |
| 처리 주체 | 기존 application-controller | applicationset-controller |
| 앱마다 다른 설정 | 자유 | 템플릿 범위 안에서만 |
| 앱/클러스터 증가 | YAML 복붙 증가 | 디렉터리나 클러스터를 추가하면 자동 생성 |
| 순서 제어 | `sync-wave` + Application health 설정 | RollingSync (Beta) |
| 삭제 시 | parent를 지우면 finalizer에 따라 child와 워크로드까지 연쇄 삭제 | ApplicationSet을 지우면 생성된 Application과 리소스가 함께 삭제 (기본값) |
| 권한 | parent 레포 push 권한이 사실상 admin | 생성·수정 권한은 admin 전용 |
| 잘 맞는 경우 | 서로 다르게 생긴 addon 묶음, 클러스터 한두 개 | 같은 모양의 앱 여러 개, 멀티 클러스터, PR 미리보기 |

## sync-wave는 Healthy를 기다리지 않는다

App of Apps에서 child Application에 `sync-wave`를 붙이면 순서대로 배포될 것 같지만, 기본 상태에서는 **만드는 순서만** 지킨다. Argo CD가 1.8부터 `Application` 리소스의 health를 판정하지 않기 때문이다. health가 없는 리소스는 apply 즉시 성공으로 처리된다.

공식 문서가 안내하는 대로 `argocd-cm`에 health 설정을 넣으면 parent가 wave마다 child의 Healthy를 기다린다.

```yaml
# argocd-cm
data:
  resource.customizations.health.argoproj.io_Application: |
    hs = {}
    hs.status = "Progressing"
    hs.message = ""
    if obj.status ~= nil then
      if obj.status.health ~= nil then
        hs.status = obj.status.health.status
        if obj.status.health.message ~= nil then
          hs.message = obj.status.health.message
        end
      end
    end
    return hs
```

## 켜고 나면 생기는 일

| child health | parent sync |
|---|---|
| Healthy | 다음 wave 진행 |
| Degraded, Unknown | sync 실패 |
| Progressing, Suspended | 끝나지 않고 대기 |

- **sync 타임아웃 기본값은 0(무제한)이다.** 계속 Progressing인 child가 하나 있으면 parent operation이 끝나지 않고, 그 parent의 이후 auto-sync가 건너뛰어진다. 켜기 전에 모든 child가 Healthy인지 확인한다
- **마지막 wave는 기다리지 않는다.** hook이 없으면 apply 직후 sync가 성공으로 끝난다
- **자기 자신을 관리하는 parent는 가장 큰 wave에 둔다.** parent의 health는 자식 전체의 합산이라, 앞 wave에 있으면 자기 health를 기다리다 실패한다
- **parent가 sync될 때만 적용된다.** child가 Git을 직접 추적해 스스로 sync하는 변경은 parent wave를 거치지 않는다
- **앞 wave가 Healthy가 아니면 뒤 wave의 Application 변경이 막힌다.** 차트 버전 올리기, 신규 앱 추가가 해당된다
- **PostSync hook의 성공 여부는 health에 들어가지 않는다.** "DB 초기화 완료 후 서비스 기동"까지 보장하지는 않는다

## RollingSync와 비교

| | App of Apps + health 설정 | ApplicationSet RollingSync |
|---|---|---|
| 성숙도 | 문서에 안내된 설정 | Beta (v3.3.0부터), 명시적으로 활성화 |
| 적용되는 때 | parent가 sync될 때 | 생성된 Application이 OutOfSync가 될 때마다 |
| autosync | child의 autosync, selfHeal 유지 | 생성된 Application의 autosync가 꺼짐 |

## 고르는 기준

1. 앱들이 같은 모양이면 ApplicationSet, 제각각이면 App of Apps
2. 클러스터나 환경이 계속 늘어나면 ApplicationSet. 두세 개에서 멈추면 복붙 비용이 템플릿 복잡도보다 싸다
3. selfHeal을 유지하면서 순서도 필요하면 App of Apps + health 설정
4. 섞어 써도 된다. 루트와 addon은 App of Apps, 모양이 같은 서비스 묶음만 ApplicationSet

## 참고

- Argo CD 문서: Cluster Bootstrapping, Resource Health, ApplicationSet Progressive Syncs
- 소스: `gitops-engine/pkg/sync/sync_context.go` (v3.6.1)

---

**Related**: [[DevOps]]
