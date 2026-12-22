# Mirrored CRDs

Byte-for-byte copies of upstream CRD directories that Argo CD applies directly
(git source, not a Helm chart). Kept here so Argo does not depend on the
upstream repos staying available. Do not edit; re-copy from upstream to upgrade.

| Directory | Upstream repo | Tag | Commit | Upstream path |
|---|---|---|---|---|
| `kong-2.14.0/` | https://github.com/Kong/charts | `kong-2.14.0` | `cad98ad8c7059894d432802ecc335e7e2dbbf6ea` | `charts/kong/crds/` |
| `kube-prometheus-stack-58.7.2/` | https://github.com/prometheus-community/helm-charts | `kube-prometheus-stack-58.7.2` | `c43f4b2d3351122dd0c4aa001dcf25dcffe84a02` | `charts/kube-prometheus-stack/charts/crds/crds/` |

Argo usage: `repoURL: https://github.com/gogovan/ggx-public-helm-chart.git`,
`path: crds/<directory>/`.
