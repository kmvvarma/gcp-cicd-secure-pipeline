# gcp-cicd-secure-pipeline

Secure GitHub Actions CI/CD pipeline for deploying containerized apps to private GKE. Includes Checkov IaC scanning, Trivy container scanning, Workload Identity Federation (no SA keys), Binary Authorization, and Cloud Armor WAF — all gated before production deploy.

## Pipeline stages

```
Push to main
     │
     ├── security-scan (parallel)
     │   ├── Checkov — Terraform IaC scan → SARIF → GitHub Security tab
     │   └── Trivy   — Container scan     → SARIF → GitHub Security tab
     │
     ├── terraform-plan
     │   └── Posts plan diff as PR comment
     │
     ├── build-push (main branch only)
     │   └── Build + push to Artifact Registry with SBOM + provenance
     │
     ├── terraform-apply (requires environment approval)
     │
     └── deploy-gke
         └── Rolling update with digest pinning + rollout verification
```

## Security controls

- **No SA key files** — Workload Identity Federation throughout
- **Image digest pinning** — deploys by SHA256, not mutable tag
- **SBOM + provenance** — generated at build time via `docker/build-push-action`
- **IaC scan gate** — Checkov blocks HIGH/CRITICAL Terraform issues
- **Container scan gate** — Trivy blocks CRITICAL/HIGH CVEs before push
- **Binary Authorization** — GKE only admits images with valid attestations
- **Environment approval** — production deploy requires manual GitHub approval

## Required secrets

| Secret | Description |
|---|---|
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | WIF provider resource name |
| `GCP_SERVICE_ACCOUNT` | SA email for policy enforcement |
| `GCP_TERRAFORM_SA` | SA email for Terraform |
| `GCP_DEPLOY_SA` | SA email for GKE deployment |
| `GCP_PROJECT_ID` | GCP project ID |

## Tech stack
GitHub Actions, Terraform 1.9, GKE, Artifact Registry, Cloud Armor, Checkov, Trivy, Workload Identity Federation
