Git
  → Jenkins/github/gitlab(checkout)
  → Gitleaks
  → Parallel CI (Go / Node / Python / Terraform)
       → Lint
       → Unit Tests
       → SCA
       → Coverage
       → IaC Security
  → SonarQube SAST + Quality Gate
  → Docker + BuildKit
  → Trivy
  → Syft (SBOM)
  → Registry Push (ECR / Harbor)
  → Cosign Signing
  → Staging Deployment
  → Smoke + Integration Testing (curl / Newman / Pytest)
  → OWASP ZAP (DAST)
  → Production Approval
  → Production Deployment
  → Health Checks + Rollback
  → Prometheus + Grafana + Alertmanager + Loki + OTel