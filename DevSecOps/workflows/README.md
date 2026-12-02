# DevSecOps Pipeline

**DevSecOps = DevOps + security baked into every stage, not bolted on at the end.**
Instead of one security review before release, every commit is automatically
scanned, tested, built, signed and verified — so a vulnerability, leaked secret
or broken deploy is caught in minutes, where it's cheap to fix.

This repo is a reusable GitHub Actions implementation of that idea: each stage
is a separate **reusable workflow** (`on: workflow_call`), and one caller —
`ci.yml` — chains them in the right order.

## The full pipeline

Legend: `[x]` implemented in this repo · `[ ]` planned, not built yet

```
Git push / PR
   │
   ▼
[x] Checkout                          actions/checkout — pull the code the rest will inspect
   │
   ▼
[x] Secret scanning                   Gitleaks — find API keys/passwords in full git history
   │                                  (cheapest gate; a leaked secret poisons everything after it)
   ▼
┌─────────────────────── PARALLEL CI ───────────────────────┐
│ [x] Lint / format      npm · gofmt · flake8/black/ruff    │ style + bug-pattern checks
│ [x] Unit tests         jest · go test · pytest            │ does the code work, in isolation
│ [x] SCA                Snyk                               │ known CVEs in your dependencies
│ [x] Coverage           GitHub Code Coverage / Codecov     │ how much of the code tests touch
│ [x] IaC security       tf fmt+validate · tflint ·         │ misconfigs in Terraform/CFN/k8s
│                        checkov · trivy config             │ before they reach a cloud account
└────────────────────────────┬──────────────────────────────┘
                             ▼
[x] SAST + quality gate       SonarQube — deep static analysis; the gate fails the run
   │                          on bad code smells/coverage/duplication
   ▼
[x] FS vulnerability scan     Trivy — CVEs in lockfiles, misconfigs, secrets in the tree
   │
   ▼
[x] Build                     Docker + BuildKit — multi-arch images, layer cache via `gha`
   │
   ▼
[x] Image vulnerability scan  Trivy — CVEs in lockfiles, misconfigs, secrets in the tree
   │
   ▼
[x] SBOM                      Syft — CycloneDX inventory of everything shipped (source + image)
   │
   ▼
[x] Registry push             GHCR — only on non-PR events (swap for ECR / Harbor as needed)
   │
   ▼
[x] Image signing             Cosign keyless — proves this pipeline built this image
   │
   ▼
[x] Attestations              SLSA provenance + SBOM attestation — verifiable supply-chain trail
   │
   ▼
[x] Staging deploy            GitHub Environment — scoped secrets, optional approval, deploy lock
   │
   ▼
[ ] Smoke + integration test  curl health checks / Newman collections / pytest API tests —
   │                          does the deployed app actually respond correctly
   ▼
[ ] DAST                      OWASP ZAP — attacks the running app from outside like a real user
   │
   ▼
[ ] Production approval       Environment protection rules — a human must click approve
   │
   ▼
[ ] Production deploy         blue-green / canary / rolling
   │
   ▼
[ ] Health checks + rollback  poll health endpoints → auto-rollback on failure
   │
   ▼
[ ] Observability             Prometheus + Grafana + Alertmanager + Loki + OTel
```

## How to read this pipeline

1. **Order is the point.** Cheap, fast checks run first (secrets, lint, tests)
   so failures cost seconds. Expensive, slow things run last (image build, deploy).
2. **Gates vs. reports.** `exit-code: '1'`, `soft_fail: false`, quality gates —
   these *fail the pipeline* and block merge. `continue-on-error: true` on Snyk —
   that one *reports* without blocking, because dependency findings are noisy.
3. **PRs vs. pushes behave differently.** On a PR the image is only *built*
   (`load`), never pushed — untrusted code must not reach the registry or an
   environment. Push/sign/deploy only happen on real merges.
4. **Everything lands in one place.** Scanners emit SARIF → uploaded to
   GitHub **Security → Code Scanning** so all findings live in one dashboard.
5. **Supply-chain evidence.** SBOM + signed digest + SLSA attestation = anyone
   can verify what went into the image and which pipeline produced it.
6. **Reusable workflows** (`workflow_call`) mean the same files work in any repo —
   the caller just passes `inputs:` (like `push-images`) and `secrets: inherit`.

## File map

| File | Trigger | Stage |
|---|---|---|
| `ci.yml` | push `main`, PR, manual | Orchestrator — calls every stage with `uses:` + `needs:` |
| `secret-scanning.yml` | `workflow_call` | Gitleaks over full history (`fetch-depth: 0`) |
| `code-quality.yml` | `workflow_call` | linters (npm/go/python), Snyk SCA, coverage upload |
| `unit-test.yml` | `workflow_call` | node 20/22 matrix, go test, pytest |
| `sonarqube.yml` | `workflow_call` | SonarQube scan + blocking quality gate |
| `build-and-scan.yml` | `workflow_call` + `push-images` input | trivy fs, docker buildx, cosign, SBOM, attestation, trivy image scan |
| `ephemeral-deploy.yml` | `workflow_call` | staging deploy w/ Environment + concurrency lock |
| `smoke-integration-testing.yml` | `workflow_call` | smoke + integration tests — **stub** |
| `iaac-security.yml` | PR paths + `workflow_call` | terraform fmt/validate, tflint, checkov, trivy config |
| `checkout.yml` | manual only | reference snippet, not part of the pipeline |

Every yml is commented line-by-line — read any file top to bottom to learn what
each key, input and action does.

## One-time setup per repo

1. **Secrets** (Settings → Secrets): `SNYK_TOKEN`, `SONAR_TOKEN`, `SONAR_HOST_URL`,
   `CODECOV_TOKEN` (optional), `GITLEAKS_LICENSE` (org repos only).
2. **Variable:** `STAGING_URL`.
3. **Environment:** create `staging` in Settings → Environments (add reviewers for a manual gate).
4. **Repo files:** `sonar-project.properties`, `package.json` + lockfile, `go.mod`,
   `python/requirements.txt`, `python|go|node/Dockerfile` — or edit the matrix/paths.
5. **Branch protection:** require `ci.yml` jobs + Code Scanning checks before merge.
6. **GitHub Code Quality:** enable it for `actions/upload-code-coverage` (Team/Enterprise only) —
   otherwise delete those steps and keep Codecov.

## Key design choices

- Every stage is reusable → call the same files from any repo; caller controls
  behavior via `inputs:` (e.g. `push-images`) and `secrets: inherit`.
- All findings go to **Security → Code Scanning** via SARIF uploads (`security-events: write`).
- Least-privilege `permissions:` per workflow — never `write-all`.
- `if: always()` on SARIF uploads so you see findings even when the scan fails the job.
- Signing/attestation uses the build step's **digest**, never a mutable tag.
- Actions pinned to real major tags (verified against the GitHub API); full SHA
  pinning is the next hardening step if your org requires it.

## Still to build (remaining stages of the map)

- `smoke-integration-testing.yml` — real tests, then add `needs: deploy-staging` in `ci.yml`
- DAST stage — OWASP ZAP (`zaproxy/action-baseline` or `action-full-scan`)
- Production deploy + approval — same `environment:` pattern as staging, with required reviewers
- Health checks + auto-rollback — post-deploy job polling health endpoints
- Observability stack — Prometheus / Grafana / Alertmanager / Loki / OTel deployment or config
