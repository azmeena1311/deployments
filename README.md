# Deployments

GitOps repo: what runs in the cluster. Argo CD watches this repo and syncs it. Application code,
image builds and infrastructure live in each project's own repo.

One folder per project:

```
<project>/
├── application.yaml   Argo CD Application (points at <project>/chart in this repo)
├── chart/             Helm chart with defaults
└── values-<env>.yaml  per-environment settings, including image tags
```

| Project | App repo | Environment |
|---|---|---|
| [serving-qwen](serving-qwen/) | [azmeena1311/serving-qwen](https://github.com/azmeena1311/serving-qwen) | AKS (`values-aks.yaml`) |

## How a change reaches the cluster

- **New images:** the project's Release workflow builds and pushes them to GHCR, then commits
  the new tag to `<project>/values-<env>.yaml` here. Argo CD rolls it out.
- **Config change:** edit the chart or the values file, then commit and push. Argo CD applies it
  within about 3 minutes. Prune and self-heal are on, so manual changes in the cluster are reverted.

## serving-qwen

Qwen served by vLLM on a T4 GPU node, plus a Streamlit chat frontend. To set it up, run
`infra/deploy.sh` in [serving-qwen](https://github.com/azmeena1311/serving-qwen). It:
- creates AKS and Argo CD with Terraform
- gives Argo CD read access to this repo
- applies `serving-qwen/application.yaml`
- limits the chat app's load balancer to your IP

## Checks

`.github/workflows/ci.yml` runs on every push and pull request, for every project folder:
- `helm lint --strict` for each chart with each values file
- kubeconform on the rendered manifests and on `application.yaml`
- Trivy misconfiguration scan
- actionlint
