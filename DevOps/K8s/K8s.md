---
created: '2026-04-30 10:30'
tags:
  - til
  - devops
  - k8s
  - index
publish: true
updated: '2026-12-17 15:50'
---

# K8s

Kubernetes 관련 TIL 모음.

## 목록

- [[K8s Control Plane]] — apiserver/etcd/scheduler/controller-manager 역할과 통신 토폴로지
- [[K8s Storage]] — PV/PVC, Rook Ceph 분산 스토리지
- [[Scale-to-Zero는 노드가 내려가야 끝난다]] — pod 층과 노드 층, KEDA 0↔1, scale-in 종료 안전성
- [[KEDA + Prometheus + Karpenter로 GPU 워커 Scale-to-Zero 구현하기]] — 구현 순서: 메트릭 노출, ScaledObject, ArgoCD, Karpenter, 켜기 전 확인

---

**Related**: [[../DevOps|DevOps]]
