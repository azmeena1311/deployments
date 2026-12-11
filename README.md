# deployments

Argo CD manifests, one folder per project. Each project keeps its own code, Helm chart and image
builds in its own repo. This repo only says *what Argo CD should deploy, from where, to where*.

```
deployments/
├── <project>/
│   └── application.yaml   Argo CD Application: source repo + branch + chart path, target namespace, sync policy
└── monitoring/            cluster-wide Prometheus, Grafana, Loki and Alloy (upstream Helm charts)
```

## Projects

| Project | Deploys | Namespace | Set up with |
|---|---|---|---|
| [monitoring](monitoring/) | Upstream Helm charts: `kube-prometheus-stack` 96.2.0, `loki` 7.7.0, `alloy` 1.16.1 | `monitoring` | `infra/deploy.sh` in serving-qwen, or `kubectl apply -f monitoring/` |
| [serving-qwen](serving-qwen/application.yaml) | [`azmeena1311/serving-qwen`](https://github.com/azmeena1311/serving-qwen) → `charts/qwen-chat` on `main`, vLLM on CPU (`values-cpu.yaml`) | `qwen-chat` | `infra/deploy.sh` in serving-qwen |

## How it works

- **Argo CD watches each project's chart, not this repo.** An Application here points at a chart in the
  project repo. Argo CD syncs that chart continuously, with prune and self-heal on, so manual changes in
  the cluster are reverted.
- **New images:** the project's Release workflow pushes images to GHCR and commits the new tag to the
  chart's `values.yaml` in the project repo. Argo CD rolls that out within about 3 minutes.
- **Changing an Application** (branch, namespace, sync policy): edit `<project>/application.yaml`, push,
  then apply it. For serving-qwen, apply it by re-running `infra/deploy.sh`. A push here alone doesn't
  change the cluster.

## serving-qwen

`serving-qwen/application.yaml` deploys the vLLM server (Qwen2.5-0.5B-Instruct) and the Streamlit
frontend into `qwen-chat`. Its `valueFiles` decide where vLLM runs, and must match `accelerator` in
serving-qwen's Terraform (`deploy.sh` checks this):

| vLLM on | `valueFiles` | Terraform |
|---|---|---|
| CPU node (current) | `values.yaml`, `values-cpu.yaml` | `accelerator = "cpu"` |
| T4 GPU node | `values.yaml` | `accelerator = "gpu"` |

To set it up, run `infra/deploy.sh` in [serving-qwen](https://github.com/azmeena1311/serving-qwen),
with this repo cloned next to it as `../deployments`. It:
1. creates AKS, the CPU or GPU inference node pool and Argo CD with Terraform
2. gives Argo CD read access to `azmeena1311/serving-qwen` if you set `GIT_TOKEN` (only needed if the repo is private; it's public now)
3. applies `serving-qwen/application.yaml`
4. adds your IP as the only source allowed to reach the chat app's load balancer. The IP is deliberately not stored in Git.

Don't `kubectl apply` this Application by hand: that skips step 4, and the chat app would be open to anyone.

## monitoring

Three Applications that install upstream Helm charts with their settings inline (`helm.valuesObject`),
so each file is the whole configuration of that piece:

| File | Installs | Notes |
|---|---|---|
| `kube-prometheus-stack.yaml` | Prometheus, Grafana, kube-state-metrics, node-exporter, the Prometheus operator | 7-day metrics on a 10 GiB disk. Scrapes vLLM's `/metrics` (a ServiceMonitor for `qwen-chat`). Grafana gets Loki as a data source and a *Qwen chat: vLLM* dashboard. AKS runs the control plane, so etcd, scheduler, controller-manager and kube-proxy scrapes are off; so is Alertmanager |
| `loki.yaml` | Loki, single binary | 7-day logs on a 10 GiB disk |
| `alloy.yaml` | Grafana Alloy | Reads every pod's logs through the Kubernetes API, drops vLLM's `GET /health` lines, sends the rest to Loki |

Grafana's admin password is a Kubernetes secret, `grafana-admin`, created once by `deploy.sh` with a random
value. It is never in Git. To change a setting, edit the file and push; Argo CD applies it, the same as
for a project. To upgrade a chart, change its `targetRevision`.

## Add a project

1. Create `<project>/application.yaml`. Copy `serving-qwen/application.yaml`, then change:
   - `metadata.name`
   - `spec.source.repoURL`, `targetRevision` and `path` (the chart in the project's repo)
   - `spec.destination.namespace`
2. If the project repo is private, register it with Argo CD: a Secret labelled
   `argocd.argoproj.io/secret-type: repository`, with a read-only token.
3. Push, so CI validates it. Then `kubectl apply -f <project>/application.yaml`, or apply it from the project's own deploy script.
4. Add a row to the Projects table above.

## Checks

`.github/workflows/ci.yml` runs on every push and pull request:
- kubeconform on every `<project>/*.yaml`, including the Argo CD CRD schemas
- actionlint on the workflows
