# secops-devops-config

雲端班 DevOps 入門的 config repo：K8S manifest 放這裡，ArgoCD 盯著它。
程式在 [secops-devops-demo](https://github.com/4-learn/secops-devops-demo)；那邊的 CI 會自動改 `kev-api/deployment.yaml` 的 image tag。

- `kev-api/`：Deployment（2 份、readinessProbe、resources）、Service
- `application.yaml`：ArgoCD Application（auto-sync、prune、self-heal）

學員：fork 之後把 `application.yaml` 的 repoURL、`deployment.yaml` 的 image 改成你自己的帳號。
