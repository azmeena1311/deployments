# deployments

Argo CD manifests, one folder per project. Each project's Helm chart, code and image builds stay
in the project's own repo; this repo only says *what Argo CD should deploy*.

```
<project>/
└── application.yaml   Argo CD Application: which repo, branch and chart to sync
```

| Project | Chart | Namespace |
|---|---|---|
| [serving-qwen](serving-qwen/application.yaml) | [`azmeena1311/serving-qwen` → `charts/qwen-chat`](https://github.com/azmeena1311/serving-qwen/tree/main/charts/qwen-chat) | `qwen-chat` |

## How a change reaches the cluster

- **New images:** the project's Release workflow pushes them to GHCR and commits the new tag to
  its chart's `values.yaml`. Argo CD sees the commit and rolls it out.
- **Chart or settings change:** commit to the project's repo. Argo CD applies it within about 3 minutes.
- **What or where to deploy** (repo, branch, namespace, sync policy): edit `<project>/application.yaml` here.

## serving-qwen

Set up with `infra/deploy.sh` in [serving-qwen](https://github.com/azmeena1311/serving-qwen). It:
- creates AKS and Argo CD with Terraform
- gives Argo CD read access to the serving-qwen repo, where the chart lives
- applies `serving-qwen/application.yaml` from a local clone of this repo
- limits the chat app's load balancer to your IP

Don't `kubectl apply` the Application by hand: that skips the IP limit, and the chat app would be
open to anyone.

## Checks

`.github/workflows/ci.yml` validates every `<project>/*.yaml` with kubeconform (including Argo CD
CRD schemas) and runs actionlint.
