# 🛡️ CodeMender Enterprise Reusable Workflows

**Enterprise DevSecOps Reference Architecture (100% Stateless Runner)** for running **Google Cloud CodeMender (`cm`)** across multiple application repositories via **GitHub Actions Reusable Workflows (`workflow_call`)**, checked against enterprise DevSecOps engineering practices.

This repository centralizes keyless Zero-Trust authentication (GCP Workload Identity Federation pinned strictly to `assertion.job_workflow_ref` on release tags/`main`), pinned **CodeMender `v0.27.0`** with automatic SHA-256 binary integrity verification and read-only binary installation (`chmod 555`), allowlisted `env -i` subprocess isolation (stripping GitHub OIDC minting tokens), AI-driven vulnerability scanning (`deep`, `diff`, or `quick` modes) with deterministic cron jitter and split duration budgets, native **SARIF v2.1.0** publication to GitHub Code Scanning / ASPM (**alert-wipeout protected**), native Code Scanning dismissed-alert honoring, zero-permission inline PR annotations, autonomous **Remediation Pull Requests (`cm fix` + `gh pr`)** with atomic commits per vulnerability, a **Fail-Closed** PR Security Gate with deterministic CWE severity floors, and append-only GCS FinOps token telemetry + BigQuery analytics.

---

## ⚡ 5-Minute Quickstart

1. **Bootstrap GCP WIF, Service Account & GCS Telemetry Bucket:**
   ```bash
   export PROJECT_ID="your-gcp-project-id"
   export GITHUB_ORG="your-github-org"
   ./scripts/setup-enterprise-wif-and-gcs.sh
   ```
2. **(Optional) Provision Zero-ETL BigQuery FinOps Tables & Views:**
   ```bash
   ./scripts/setup-finops-bigquery.sh "$PROJECT_ID"
   ```
3. **Configure GitHub Organization Variables** (`Settings → Secrets and variables → Actions → Variables`):
   `GCP_QUOTA_PROJECT`, `GCP_WIF_PROVIDER`, `GCP_SA_EMAIL`, and `GCP_TELEMETRY_BUCKET`.
4. **Tag an Immutable Release** (`v1.0.0`) on this central repository and enable **Actions → Access → Accessible from repositories in the organization**.
5. **Onboard Any Application Repository** by copying the 3 files under [`examples/caller-repo/`](examples/caller-repo/) (`.cmignore`, `codemender-monthly-async.yml`, `codemender-pr-gate.yml`) and running a `0`-token `dry_run: true` dispatch to verify `.cmignore` scope.

---

## 🏗️ Enterprise DevSecOps Architecture

* **Immutable Software Supply Chain & Default-On OS Sandboxing:** Official GitHub/Google actions are pinned to 40-char commit SHAs; zero third-party community actions; `cm` CLI is pinned to **`v0.27.0`** with automatic SHA-256 verification, `chmod 555` binary lockdown, default **`gemini-4-hydrogen`** model, and default-on **`exebox` OS sandboxing (`cm_sandbox: true`)** enabled on Ubuntu 24.04+ via a binary-scoped AppArmor `userns` profile.
* **Zero-Trust WIF (`job_workflow_ref` Tag/Main Binding):** Google Cloud STS restricts token exchange to `@refs/tags/v*` or `@refs/heads/main` of the central reusable workflow; `cm` runs under an allowlisted `env -i` subprocess environment that strips `ACTIONS_ID_TOKEN_REQUEST_TOKEN` and runner tokens.
* **Alert-Wipeout-Protected SARIF & False-Positive Unblocking:** SARIF is uploaded **only** when `cm find` exits cleanly (`0`), preventing transient crashes or timeouts from auto-closing existing Code Scanning alerts. Dismissed alerts in GitHub Code Scanning are automatically honored (within `±15` lines) so developers can unblock false positives without external state databases.
* **Append-Only Audit Trail & Zero-ETL FinOps:** Runners hold only `roles/storage.objectCreator` + `--no-clobber` uploads to a retention-configured GCS bucket (manually lockable via `--lock-retention-period` for irreversible WORM), queried directly by BigQuery (`codemender_finops.scan_telemetry`) and Looker Studio / BigQuery Data Agent.
* **Autonomous Patch Delivery (`cm fix` + `gh pr`):** Strictly scoped to the repository's default branch, protected by `core.hooksPath=/dev/null`, sensitive-path patch blocking (`.github/`, `CODEOWNERS`, `.cmignore`), wall-clock guards, human-commit preservation on existing PRs, and `gh auth git-credential` (zero tokens in CLI URLs).

---

## 📂 Repository Structure

| File | Description |
| :--- | :--- |
| [`.github/workflows/codemender-reusable.yml`](.github/workflows/codemender-reusable.yml) | **Central Reusable DevSecOps Workflow (`workflow_call`)**: 100% stateless, pinned `v0.27.0` + SHA-256, `env -i` subprocess isolation, fail-closed CWE severity floors, alert-wipeout-safe SARIF upload, native dismissed-alert honoring, inline PR annotations, and atomic `cm fix` PRs. |
| [`examples/caller-repo/.github/workflows/codemender-monthly-async.yml`](examples/caller-repo/.github/workflows/codemender-monthly-async.yml) | **Monthly / On-Demand Async Audit Template**: Runs on `cron: '0 6 1 * *'` (1st of month) or manual dispatch (including `dry_run: true`) with automated remediation PRs. |
| [`examples/caller-repo/.github/workflows/codemender-pr-gate.yml`](examples/caller-repo/.github/workflows/codemender-pr-gate.yml) | **Pull Request Security Gate Template (`--diff` + Optional Stacked Fix PR)**: Skips Draft/docs-only PRs, applies adaptive `--diff-max-neighbors`, enforces `--fail-on-truncation`, emits inline file annotations, and optionally opens a stacked remediation PR targeting the developer's branch on same-repo `CRITICAL` findings (`pr_autofix_stacked_pr: true`). |
| [`examples/caller-repo/.cmignore`](examples/caller-repo/.cmignore) | **Enterprise `.cmignore` Template**: Excludes test suites (including `.tsx`/`.jsx`), lockfiles, generated stubs, and binary media while preserving SQL migrations, OpenAPI specs, and client-side JS attack surfaces. |
| [`scripts/setup-enterprise-wif-and-gcs.sh`](scripts/setup-enterprise-wif-and-gcs.sh) | **GCP Zero-Trust & Audit Storage Bootstrap Script**: Provisions the Service Account (`roles/aiplatform.user`, `roles/aiplatform.agentsUser`, `roles/serviceusage.serviceUsageConsumer`), tag/main-restricted WIF Provider, and append-only GCS bucket. |
| [`scripts/setup-finops-bigquery.sh`](scripts/setup-finops-bigquery.sh) | **BigQuery FinOps Analytics Bootstrap Script**: Enables BigQuery API, provisions `codemender_finops.scan_telemetry` External Table, and creates model-aware Executive Views (`v_repository_finops_summary`, `v_command_bucket_breakdown`). |
| [`docs/ENTERPRISE_ARCHITECTURE_GUIDE.md`](docs/ENTERPRISE_ARCHITECTURE_GUIDE.md) | **Enterprise Architecture & Customer Onboarding Guide**: Full Hub-and-Spoke topology, live multi-repo benchmarks, FinOps analytics, `v0.27.0` hardening controls, and Serverless GHA vs. Cloud Run GitOps decision matrix. |

---

## 🛠️ Exit Code & Troubleshooting Reference

| Exit Code | Meaning | Pipeline Behavior & Action |
| :---: | :--- | :--- |
| **`0`** | Clean scan completion | Uploads normalized SARIF, evaluates CWE-floored gate, runs `cm fix` on default branch if enabled. |
| **`1`** | Blocking findings or generic error | Fails closed; inspect inline PR annotations, Step Summary, or `cm-find.log`. |
| **`2`** | General CLI error or **prompt injection filter stop** (`v0.22.0+`) | Always fails job (even on async runs); inspect `cm-support-bundle.tar.gz`. |
| **`10`** | Credential failure (OAuth / WIF / ADC) | Always fails job; verify `GCP_WIF_PROVIDER`, `GCP_SA_EMAIL`, and `id-token: write`. |
| **`20`** | Configuration error (`config.yaml`, `team_id`, `kms_key`) | Always fails job; inspect validated inputs and `cm-support-bundle.tar.gz`. |
| **`30`** | Endpoint unreachable (DNS / TLS / VPC-SC) | Always fails job; check VPC-SC egress/Private Google Access. |
| **`40`** | IAM authorization failure | Always fails job; ensure SA holds `roles/aiplatform.user` and `roles/aiplatform.agentsUser`. |
| **`50`** | Execution `--duration` budget reached or `--fail-on-truncation` hit | Fails closed on PR gates (`enforce_gate: true`); warns on async runs and skips SARIF upload to protect existing alerts. |
| **`137`** | Runner OOM kill | Always fails job; lower `deep_workers`/`diff_workers`, test `enable_bash: true`, or increase runner memory. |

**Unblocking a False Positive on a PR:** Dismiss the alert in **GitHub Security → Code scanning alerts** with a documented justification (`False positive` / `Used in tests` / `Won't fix`) and re-run the PR check—`codemender-reusable.yml` automatically honors dismissed alerts within `±15` lines.

---

## 🔐 Required Operator Permissions for Bootstrap Scripts

Both bootstrap scripts run an automated **Pre-Flight Check** before provisioning resources:

### 1. [`scripts/setup-enterprise-wif-and-gcs.sh`](scripts/setup-enterprise-wif-and-gcs.sh)
* `roles/serviceusage.serviceUsageAdmin` — Enable required Google Cloud APIs (`aiplatform.googleapis.com` for Gemini Enterprise backward-compatible SDK endpoints, `iam`, `iamcredentials`, `sts`, `storage`).
* `roles/iam.serviceAccountAdmin` — Create the `codemender-ci` Service Account and bind WIF impersonation policy.
* `roles/iam.workloadIdentityPoolAdmin` — Create and configure the Workload Identity Pool and OIDC Provider.
* `roles/resourcemanager.projectIamAdmin` — Grant project-level IAM roles (`roles/aiplatform.user`, `roles/aiplatform.agentsUser`, `roles/serviceusage.serviceUsageConsumer`) to the Service Account.
* `roles/storage.admin` — Create the hardened GCS telemetry bucket and bind bucket-level `roles/storage.objectCreator`.

### 2. [`scripts/setup-finops-bigquery.sh`](scripts/setup-finops-bigquery.sh)
* `roles/serviceusage.serviceUsageAdmin` — Enable `bigquery.googleapis.com` (if not already enabled).
* `roles/bigquery.dataEditor` (or `roles/bigquery.admin`) + `roles/bigquery.jobUser` — Create the `codemender_finops` dataset, External Table (`scan_telemetry`), and executive FinOps views.
* `roles/storage.objectViewer` on `gs://<TELEMETRY_BUCKET>` — Required by BigQuery to query `.jsonl` telemetry objects in Cloud Storage.
