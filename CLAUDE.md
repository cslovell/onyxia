## Deployment

Onyxia is deployed to **datalab.officialstatistics.org** via Helm.

```
helm upgrade --install onyxia onyxia/onyxia --namespace onyxia --values onyxia-values.yaml
```

The source-of-truth values file is at:
`/Users/cslovell/Code/code.officialstatistics.org/cslovell/modern-data-architecture/onyxia/onyxia-values.yaml`

### Key configuration overview

**Ingress**: AWS ALB, internet-facing, TLS via ACM, host `datalab.officialstatistics.org`

**API** (3 replicas):
- OIDC auth against `https://id.officialstatistics.org/realms/ungp` (client: `datalab`)
- Username claim: `url_safe_handle`, groups claim: `onyxia_groups`
- Custom JSON schemas for resource sliders (cpu/memory limits)

**Catalogs** (5 total):
| ID | Helm repo | Maintainer |
|----|-----------|------------|
| `ide` | `unglobalplatform.github.io/helm-charts-interactive-services` (our fork) | lovells@un.org |
| `capacity` | `unglobalplatform.github.io/helm-charts-interactive-services` (our fork) | lovells@un.org |
| `databases` | `inseefrlab.github.io/helm-charts-databases` (upstream) | innovation@insee.fr |
| `automation` | `unglobalplatform.github.io/helm-charts-automation` (our fork) | innovation@insee.fr |
| `viz` | `inseefrlab.github.io/helm-charts-datavisualization` (upstream) | innovation@insee.fr |

- `ide` and `capacity` catalogs use the **UNGlobalPlatform fork** — changes are pushed to `github.com/UNGlobalPlatform/helm-charts-interactive-services`, CI publishes to GitHub Pages
- `databases` and `viz` use **upstream InseeFrLab** repos (not ours to modify)
- Access restricted by group: `grp_onyxia-beta-testers`, `grp_onyxia-admins`, `grp_onyxia-capacity-building`

**Region** (`jakarta`):
- Kubernetes with per-user namespaces (`user-` prefix), group namespaces (`project-` prefix)
- Services exposed at `dev.officialstatistics.org` via APISIX ingress
- S3 via AWS STS AssumeRoleWithWebIdentity (12h token duration), shared bucket `datalab-142496269814-user-bucket`
- Vault at `vault.officialstatistics.org`, GitLab at `code.officialstatistics.org`
- User quotas: 16 CPU, 64Gi memory

**Web** (3 replicas):
- UN branding (header, splash, palette override with `#00adef` focus color)
- `RUNNING_TIME_THRESHOLD_HOURS: 12` — orange ring warning in UI

### Workload lifecycle timing (three independent systems)

| System | Threshold | Effect |
|--------|-----------|--------|
| Web UI (`RUNNING_TIME_THRESHOLD_HOURS`) | 12h | Orange warning ring on service card |
| workload-monitor (`THRESHOLD_HOURS`) | 12h | Email notification to user |
| onyxia-cleanup-cronjob (`MAX_DURATION_HOURS`) | 13h | Suspend (if supported) or delete workload |
