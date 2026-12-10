# 🛡️ Google Cloud CodeMender — Enterprise DevSecOps Reference Architecture & Customer Onboarding Guide

**Target Audience:** Enterprise Cloud & Security Architects, DevSecOps Platform Teams, and Application Engineering Leads  
**Architecture Pattern:** Hub-and-Spoke GitHub Actions Reusable Workflow (`workflow_call`) + 100% Stateless Runner + Zero-Trust Keyless GCP WIF (`job_workflow_ref` Bound) + Native SARIF v2.1.0 + Autonomous Remediation PRs + Append-Only FinOps Telemetry  
**Live Reference Repositories:**
- **Central Governance Hub:** [`Cotomacio/codemender-enterprise-workflows`](https://github.com/Cotomacio/codemender-enterprise-workflows)
- **Sample Consumer Repository (Team A — Payments):** [`Cotomacio/team-a-payments`](https://github.com/Cotomacio/team-a-payments)
- **Sample Consumer Repository (Team B — Checkout):** [`Cotomacio/team-b-checkout`](https://github.com/Cotomacio/team-b-checkout)

---

## Executive Summary

When rolling out AI-powered vulnerability detection and autonomous code remediation (**Google Cloud CodeMender CLI — `cm`**) across multiple application repositories in an enterprise organization, copying complex CI/CD scripts into every repository creates governance, security, and maintenance debt.

This guide documents a production-verified **Hub-and-Spoke DevSecOps Reference Architecture** checked against enterprise DevSecOps engineering practices where:
1. **The Central AppSec / Platform Team** maintains a **single reusable workflow repository** (`codemender-enterprise-workflows`) hardened against script injection, tag hijacking, lateral OIDC token minting, and fail-open errors.
2. **Application Teams (Team A, Team B, ... Team N)** onboard in **under 5 minutes** by dropping lightweight, declarative YAML caller files (`~40 lines` with explicit least-privilege `permissions:`) and a `.cmignore` policy into their repository—with **zero secrets, zero JSON service account keys, and zero bash scripts** to maintain.
3. **Every execution is 100% Stateless, Fail-Closed, and Zero-Trust:**
   - **For AppSec & DevSecOps Governance:** Vulnerability lifecycle, deduplication, and triage happen natively via **SARIF v2.1.0** in **GitHub Code Scanning** (or downstream ASPM tools such as **Wiz** or DefectDojo), while immutable telemetry and SARIF artifacts are archived with `--no-clobber` to an append-only Google Cloud Storage bucket (`roles/storage.objectCreator`).
   - **For Application Developers:** CodeMender autonomously generates and validates patches (`cm fix`) powered by **Gemini Enterprise** and uses the official GitHub CLI (`gh pr`) to open a **Pull Request with 1 atomic Git commit per remediated vulnerability** for standard human code review.

> [!IMPORTANT]
> **Why Stateless Runners?**  
> CodeMender maintains a local SQLite database (`.cm_project/state.db`) during execution. Synchronizing a binary SQLite file across concurrent ephemeral CI runners via object storage introduces race conditions and state corruption. By treating every runner as **100% stateless** and exporting **SARIF v2.1.0 + Automated PRs + Append-Only GCS Telemetry** inside the same ephemeral job, this architecture scales horizontally across all repositories in an organization with zero locking or state contention.

---

## 1. End-to-End Architecture Overview

### 1.1 High-Level Hub-and-Spoke Topology

```mermaid
flowchart TB
    subgraph GH_ORG["GitHub Organization (Application Repositories)"]
        direction TB
        ORG_VARS["GitHub Organization Variables<br/>- GCP_QUOTA_PROJECT<br/>- GCP_WIF_PROVIDER<br/>- GCP_SA_EMAIL<br/>- GCP_TELEMETRY_BUCKET"]

        subgraph SPOKES["Application Team Repositories (Consumers / Spokes)"]
            TEAM_A["Team A: team-a-payments<br/>- codemender-monthly-async.yml (write)<br/>- codemender-pr-gate.yml (read-only)<br/>- .cmignore"]
            TEAM_B["Team B: team-b-checkout<br/>- codemender-monthly-async.yml (write)<br/>- codemender-pr-gate.yml (read-only)<br/>- .cmignore"]
            TEAM_N["Team N: Additional Microservices<br/>- codemender-monthly-async.yml (write)<br/>- codemender-pr-gate.yml (read-only)<br/>- .cmignore"]
        end

        subgraph HUB["Central DevSecOps Repository (Hub)"]
            REUSABLE["codemender-enterprise-workflows<br/>.github/workflows/codemender-reusable.yml<br/>(workflow_call - SHA-Pinned - Fail-Closed)"]
        end

        subgraph OUTPUTS["Developer & AppSec Native Outputs (Per Repo)"]
            SARIF_OUT["GitHub Code Scanning / Wiz<br/>(SARIF v2.1.0 Alerts & Deduplication)"]
            AUTO_PR["Automated Pull Request (gh CLI)<br/>(1 Atomic Commit per Fixed Vulnerability)"]
        end
    end

    subgraph GCP["Google Cloud Platform (Central Governance Project: codemender-latam)"]
        WIF["Workload Identity Federation<br/>Pool: github-org-pool / Provider: codemender-oidc<br/>Condition: repository_owner AND job_workflow_ref"]
        SA["Service Account<br/>codemender-ci@...<br/>(aiplatform.user + aiplatform.agentsUser + storage.objectCreator)"]
        AR["Artifact Registry<br/>cmoc-prod/codemender-cli-production<br/>(cm-linux-amd64.zip + SHA-256 Check)"]
        GEMINI["Gemini Enterprise<br/>CodeMender Engine<br/>(cm find & cm fix)"]
        GCS["Cloud Storage WORM Telemetry Bucket<br/>gs://...-codemender-telemetry<br/>(objectCreator + 365d Retention + BigQuery External Table)"]
    end

    ORG_VARS -.->|"Inherited by"| SPOKES
    TEAM_A & TEAM_B & TEAM_N ==>|"uses: workflow_call"| REUSABLE
    REUSABLE -->|"1. Keyless OIDC Token"| WIF
    WIF -->|"2. Short-Lived Impersonation"| SA
    REUSABLE -->|"3. HTTPS Download + SHA-256 Check"| AR
    SA -->|"4. AI Deep / Diff Scan & Patch"| GEMINI
    REUSABLE -->|"5a. Upload Normalized SARIF"| SARIF_OUT
    REUSABLE -->|"5b. Push Atomic Commits & Open PR"| AUTO_PR
    SA -->|"5c. Append-Only Upload (--no-clobber)"| GCS
```

---

### 1.2 Stateless Execution Sequence (Inside a Single Ephemeral Run)

```mermaid
sequenceDiagram
    autonumber
    actor Trigger as Schedule / PR / Dispatch
    participant Spoke as Consumer Repo
    participant Hub as Central Reusable Workflow
    participant GCP as GCP (WIF + Gemini Enterprise + GCS)
    participant GH as GitHub (Code Scanning & PRs)

    Trigger->>Spoke: Trigger workflow (monthly cron, PR, or manual dispatch)
    Spoke->>Hub: Invoke workflow_call with Org Variables and least-privilege permissions
    Hub->>Hub: Validate inputs (zero script injection) and apply deterministic cron jitter
    Hub->>GCP: Exchange GitHub OIDC JWT via WIF (enforcing assertion.job_workflow_ref)
    GCP-->>Hub: Return short-lived token (relocated to RUNNER_TEMP/gcp-creds.json)
    Hub->>GCP: Download cm CLI binary and verify SHA-256 digest
    Hub->>Hub: Purge untrusted .cm_project/.codemender, update .git/info/exclude and run cm init + cm health
    Hub->>GCP: Execute cm find (--deep-workers or --diff-workers) and capture exit status
    GCP-->>Hub: Populate ephemeral .cm_project/state.db with findings and token stats
    Hub->>Hub: Export SARIF v2.1.0, OPEN findings JSON, stats.json and normalize SARIF URIs
    Hub->>GH: Upload SARIF v2.1.0 to GitHub Code Scanning
    alt When enable_autofix is true and target findings exist
        loop For each target finding up to fix_limit
            Hub->>GCP: Execute cm fix FINDING_ID --sandbox=false --yes
            GCP-->>Hub: Generate and validate security patch via Gemini Enterprise
            Hub->>Hub: Create atomic git commit (--no-verify) for remediated finding
        end
        Hub->>GH: Push branch and create or update PR via gh CLI (codemender/remediate-main)
    end
    opt When gcp_telemetry_bucket is configured
        Hub->>GCP: Archive SARIF, findings-open.json, stats.json and telemetry.jsonl to GCS (--no-clobber)
    end
    opt When enforce_gate is true (PR Security Gate - Fail-Closed)
        Hub->>Hub: Fail job (exit 1) if scan failed or open CRITICAL/HIGH findings remain
    end
    Hub->>Hub: Always shred temporary WIF credentials (RUNNER_TEMP/gcp-creds.json)
```

---

## 2. Step-by-Step Implementation Guide

### Step 1: Provision Google Cloud Infrastructure (One-Time Setup)

The Platform / Cloud Security team provisions **one** central Google Cloud project (in our working implementation, `codemender-latam`, Project Number `353807816023`) that acts as the billing, quota, and telemetry hub for all repositories in the GitHub Organization.

#### 1.1 Required Operator Permissions (Pre-Flight Checked Automatically)
Before running [`scripts/setup-enterprise-wif-and-gcs.sh`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/scripts/setup-enterprise-wif-and-gcs.sh), ensure the administrator executing the script holds the following IAM roles on `$PROJECT_ID` (verified by the script's `[0/6]` pre-flight check):
- `roles/serviceusage.serviceUsageAdmin` — Enable Google Cloud APIs.
- `roles/iam.serviceAccountAdmin` — Create the `codemender-ci` Service Account and bind WIF impersonation policy.
- `roles/iam.workloadIdentityPoolAdmin` — Create and configure the Workload Identity Pool and OIDC Provider.
- `roles/resourcemanager.projectIamAdmin` — Grant project-level IAM roles to the Service Account.
- `roles/storage.admin` — Create the WORM GCS telemetry bucket and bind bucket-level `roles/storage.objectCreator`.

#### 1.2 Automated Bootstrap Script
Run [`scripts/setup-enterprise-wif-and-gcs.sh`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/scripts/setup-enterprise-wif-and-gcs.sh) to automate all 6 provisioning steps:

```bash
export PROJECT_ID="codemender-latam"
export GITHUB_ORG="Cotomacio"
export HUB_REPO="codemender-enterprise-workflows"
export RETENTION_PERIOD="365d"   # 1-year WORM audit retention
./scripts/setup-enterprise-wif-and-gcs.sh
```

#### 1.3 What the Bootstrap Configures Under the Hood

1. **Google Cloud APIs Enabled:**
   - `aiplatform.googleapis.com` (**Gemini Enterprise** models powering CodeMender; the underlying GCP API retains the legacy `aiplatform` identifier for SDK backward compatibility)
   - `iam.googleapis.com`, `iamcredentials.googleapis.com`, `sts.googleapis.com` (Keyless OIDC token exchange)
   - `cloudresourcemanager.googleapis.com`, `storage.googleapis.com` (Project metadata & FinOps telemetry)

2. **Dedicated Least-Privilege Service Account:**
   - **Email:** `codemender-ci@codemender-latam.iam.gserviceaccount.com`
   - **Project IAM Roles:**
     - `roles/aiplatform.user` — Required to invoke CodeMender **Gemini Enterprise** models (uses the `aiplatform` IAM role identifier for backward compatibility). *(Note: The Dec 7, 2026 Agent Platform IAM update removing 10 Memory Bank and 7 Sessions permissions from `roles/aiplatform.user` does **not** impact CodeMender CLI, which uses Interactions API `aiplatform.interactions.create/get` and Task API `roles/aiplatform.agentsUser`.)*
     - `roles/aiplatform.agentsUser` — Required by CodeMender `v0.18.0+` when CI/CD Service Accounts create and execute tasks on CodeMender agents (`$CM_TASK_AGENT_ID`).
     - `roles/serviceusage.serviceUsageConsumer` — Required to consume project quota.
   - **Bucket IAM Role (Append-Only Audit Trail):**
     - `roles/storage.objectCreator` on `gs://codemender-latam-codemender-telemetry` — Permits **only** `storage.objects.create`. Runners **cannot** read other repositories' SARIF reports, list bucket contents, or overwrite/delete historical audit records (`storage.objects.delete` is denied). *(Note: `--retention-period=365d` creates an unlocked retention policy; for irreversible compliance WORM, lock manually after validation via `gcloud storage buckets update gs://<bucket> --lock-retention-period`.)*

3. **Zero-Trust Workload Identity Federation (WIF) Bound to the Central Workflow:**
   - **Workload Identity Pool:** `github-org-pool`
   - **OIDC Provider:** `codemender-oidc`
   - **Issuer URI:** `https://token.actions.githubusercontent.com`
   - **Attribute Mapping:**
     ```text
     google.subject=assertion.sub
     attribute.repository=assertion.repository
     attribute.repository_owner=assertion.repository_owner
     attribute.job_workflow_ref=assertion.job_workflow_ref
     ```
   - **Zero-Trust Attribute Condition (`repository_owner` + `job_workflow_ref` restricted to release tags / `main`):**
     ```cel
     assertion.repository_owner == 'Cotomacio' && (assertion.job_workflow_ref == 'Cotomacio/codemender-enterprise-workflows/.github/workflows/codemender-reusable.yml@refs/heads/main' || assertion.job_workflow_ref.startsWith('Cotomacio/codemender-enterprise-workflows/.github/workflows/codemender-reusable.yml@refs/tags/v'))
     ```
     *(Keep `github-org-pool` dedicated exclusively to CodeMender's OIDC provider, and set `ALLOWED_WORKFLOW_REF_MODE=tags-only` for strict immutable-tag-only production enforcement.)*
     > [!CAUTION]
     > **Why `assertion.job_workflow_ref` Binding Is Essential:**  
     > If a WIF provider only checks `assertion.repository_owner == 'ORG'`, any developer with branch write access in any repository could create a custom `.github/workflows/custom.yml` that calls `google-github-actions/auth` directly and impersonates `codemender-ci` outside the governance of the central pipeline. By enforcing `assertion.job_workflow_ref.startsWith(...)` inside Google Cloud STS, **only jobs executing the central reusable workflow** can obtain a GCP access token.

   > [!NOTE]
   > **Enterprise GCP Organization Policy Tip (`constraints/iam.workloadIdentityPoolProviders`):**  
   > In GCP Organizations where `constraints/iam.workloadIdentityPoolProviders` restricts allowed OIDC issuers, ensure the policy allow-lists `is:https://token.actions.githubusercontent.com` (including the `is:` prefix required by GCP Org Policy syntax).

4. **Hardened WORM FinOps & Security Telemetry Bucket:**
   - **Bucket URI:** `gs://codemender-latam-codemender-telemetry`
   - **Controls Enforced:**
     - `--uniform-bucket-level-access` (disables legacy per-object ACLs)
     - `--public-access-prevention` (blocks accidental public exposure at the bucket level)
     - `--retention-period=365d` (WORM retention policy preventing deletion or modification of archived SARIF and token telemetry prior to retention expiry)
     - Optional `--default-encryption-key=${KMS_KEY_NAME}` for Customer-Managed Encryption Keys (**Cloud KMS CMEK**)

---

### Step 2: Create the Central DevSecOps Repository (`codemender-enterprise-workflows`)

The Platform / AppSec team hosts the reusable workflow and onboarding templates in a single central repository:  
🔗 **[`https://github.com/Cotomacio/codemender-enterprise-workflows`](https://github.com/Cotomacio/codemender-enterprise-workflows)**

#### 2.1 Repository File Layout

```text
codemender-enterprise-workflows/
├── .github/
│   └── workflows/
│       └── codemender-reusable.yml              # Central workflow_call engine (0 external scripts)
├── docs/
│   └── ENTERPRISE_ARCHITECTURE_GUIDE.md         # This customer-shareable architecture & onboarding guide
├── examples/
│   └── caller-repo/
│       ├── .cmignore                            # Token & scope optimization template
│       └── .github/
│           └── workflows/
│               ├── codemender-monthly-async.yml # Template 1: Monthly Deep Audit + Auto-PR (write)
│               └── codemender-pr-gate.yml       # Template 2: Fast PR Diff Security Gate (read-only)
├── scripts/
│   ├── setup-enterprise-wif-and-gcs.sh          # Zero-Trust GCP WIF + WORM GCS bootstrap script
│   └── setup-finops-bigquery.sh                 # BigQuery External Table & FinOps Views bootstrap script
└── README.md
```

#### 2.2 Required GitHub Repository Permission for Cross-Repo Sharing
In the central repository (`codemender-enterprise-workflows`), navigate to:
- **Settings → Actions → General → Access**
- Select **"Accessible from repositories in the '<ORG>' organization"** (or make the central workflow repository public/internal as appropriate for your GitHub Enterprise plan).

---

### Step 3: Configure GitHub Organization Variables

Instead of configuring credentials in individual application repositories, set **4 non-sensitive variables once** at the **GitHub Organization** level (**Organization Settings → Secrets and variables → Actions → Variables → New organization variable**):

| Variable Name | Value in Reference Implementation | Purpose |
| :--- | :--- | :--- |
| `GCP_QUOTA_PROJECT` | `codemender-latam` | GCP Project ID where Gemini Enterprise & CodeMender APIs are enabled |
| `GCP_WIF_PROVIDER` | `projects/353807816023/locations/global/workloadIdentityPools/github-org-pool/providers/codemender-oidc` | Full Workload Identity Provider resource path |
| `GCP_SA_EMAIL` | `codemender-ci@codemender-latam.iam.gserviceaccount.com` | Service Account impersonated via short-lived OIDC token |
| `GCP_TELEMETRY_BUCKET` | `codemender-latam-codemender-telemetry` | Append-only WORM GCS bucket for SARIF & FinOps token archiving |

*(Note: For personal GitHub accounts or pilot testing on individual repositories such as [`Cotomacio/team-a-payments`](https://github.com/Cotomacio/team-a-payments) and [`Cotomacio/team-b-checkout`](https://github.com/Cotomacio/team-b-checkout), these exact 4 variables can also be set at the **Repository Variables** level.)*

---

### Step 4: Deep Dive Into the Central Reusable Workflow ([`codemender-reusable.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml))

The central workflow [`.github/workflows/codemender-reusable.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml) is **100% self-contained** (`bash` + `jq` + `gh` CLI) and pinned to immutable 40-character commit SHAs for all official actions.

#### 4.1 Configurable Inputs & Secrets (`workflow_call` Interface)

| Input / Secret | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `gcp_project_id` | `string` (required) | — | GCP Project ID (`vars.GCP_QUOTA_PROJECT`) |
| `gcp_wif_provider` | `string` (required) | — | WIF Provider resource name (`vars.GCP_WIF_PROVIDER`) |
| `gcp_sa_email` | `string` (required) | — | Service Account email (`vars.GCP_SA_EMAIL`) |
| `gcp_telemetry_bucket` | `string` | `''` | Optional WORM GCS bucket name (`vars.GCP_TELEMETRY_BUCKET`) |
| `scan_path` | `string` | `'.'` | Subdirectory to scan (useful for monorepos) |
| `scan_mode` | `string` | `'deep'` | `'deep'` (full audit), `'diff'` (PR delta + 1-hop callers), or `'quick'` |
| `cm_location` | `string` | `'global'` | Gemini Enterprise / CodeMender API location (`global`, `us-central1`, `europe-west1`, etc.) |
| `cm_model` | `string` | `'gemini-4-hydrogen'` | Gemini model override (`gemini-4-hydrogen` default from empirical benchmarks; supports `gemini-4-neon`, `gemini-4-carbon`, `gemini-3.8-flash`) |
| `cm_duration` | `string` | `'40m'` | Max wall-clock budget for `cm find` (`$CM_DURATION`, e.g., `20m` for PRs, `40m` for deep scans) |
| `fix_duration` | `string` | `'15m'` | Max wall-clock budget per `cm fix` invocation (prevents `90m` job timeout cliffs) |
| `cm_context` | `string` | `''` | Architectural or threat-model context passed via `-c` to `cm find` |
| `cm_team_id` | `string` | `''` | Customer team identifier (`$CM_TEAM_ID`) for FinOps attribution (defaults to short repo name) |
| `cm_task_agent_id` | `string` | `''` | Optional CodeMender Agent ID (`$CM_TASK_AGENT_ID`) for Task API execution & `cm health` probes |
| `build_command` | `string` | `''` | Optional polyglot build/test verification command for `cm fix` (e.g., `go test ./...`, `npm test`) |
| `enable_autofix` | `boolean` | `true` | Run `cm fix` and open an automated remediation Pull Request (default branch only) |
| `fix_severities` | `string` | `'CRITICAL,HIGH'` | Severities targeted for gating and default-branch auto-remediation (reinforced by deterministic CWE floors) |
| `fix_limit` | `string` | `'5'` | Max vulnerabilities to auto-fix per default-branch execution (bounds run time & PR size) |
| `pr_autofix_stacked_pr` | `boolean` | `false` | Opt-in: on failing same-repo PRs, run `cm fix` on `pr_autofix_severities` and open a stacked PR targeting the developer's PR branch (forks & `codemender/*` branches skipped) |
| `pr_autofix_severities` | `string` | `'CRITICAL'` | Severities eligible for stacked PR autofix on `pull_request` runs (`CRITICAL` default keeps PR latency low) |
| `pr_autofix_limit` | `string` | `'3'` | Max findings to patch in a single stacked PR autofix run |
| `deep_workers` | `string` | `'8'` | Concurrent worker threads during `deep` scan (`--deep-workers`) |
| `diff_workers` | `string` | `'8'` | Concurrent worker threads during `diff` scan (`--diff-workers`) |
| `diff_max_neighbors` | `string` | `'auto'` | 1-hop neighbor cap in `--diff` mode (`auto` scales `10`/`3`/`0` by PR size, or integer `0`–`100`) |
| `fail_on_truncation` | `boolean` | `true` | Fail closed (`--fail-on-truncation`) if `--diff` 1-hop expansion hits the cluster cap (`v0.27.0+`) |
| `schedule_jitter_max_seconds` | `string` | `'300'` | Deterministic per-repo cron jitter window in seconds (`0` to disable) |
| `enforce_gate` | `boolean` | `false` | Fail the CI job (`exit 1`, **fail-closed**) if scan errors or open target findings remain |
| `upload_sarif` | `boolean` | `true` | Upload normalized SARIF v2.1.0 report to GitHub Code Scanning (only on clean exit `0` scans) |
| `upload_artifacts` | `boolean` | `true` | Upload SARIF, findings JSON, telemetry, `cm-find.log`, and support bundles as workflow artifacts |
| `post_pr_comment` | `boolean` | `false` | Opt-in: post/update a single pinned PR summary comment (requires `pull-requests: write`) |
| `dry_run` | `boolean` | `false` | Run `cm find --dry-run` (`0` tokens) to verify `.cmignore` and scan scope |
| `cm_sandbox` | `boolean` | `true` | Enable CodeMender `v0.27.0` OS-level sandbox (`exebox`) with automatic binary-scoped AppArmor `userns` profile on Ubuntu 24.04+ |
| `enable_bash` | `boolean` | `false` | Opt-in `--enable-bash` inside `--deep` workers (88–95% lower RAM on large/monorepo repositories) |
| `trust_repo_instructions` | `boolean` | `false` | Opt-in `--trust-repo-instructions` (`AGENTS.md`) on trusted first-party default-branch `cm fix` only |
| `cm_version` | `string` | `'0.27.0'` | CodeMender CLI version pinned in Artifact Registry (default `0.27.0` security release) |
| `cm_sha256` | `string` | `''` | Expected 64-hex SHA-256 of `cm-linux-amd64.zip` (auto-enforced for default `0.27.0`) |
| `secrets.wif_audience` | `secret` | — | Optional custom OIDC audience string if required by the WIF provider |
| `secrets.pr_token` | `secret` | — | Optional GitHub App token or PAT to push remediation branches and trigger downstream required CI checks |

#### 4.2 Critical Engineering Mechanisms Inside [`codemender-reusable.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml)

1. **Supply-Chain Pinning & Zero Script Injection ([Lines 293–390](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L293-L390)):**
   - Every official action (`actions/checkout`, `google-github-actions/auth`, `github/codeql-action/upload-sarif`, `actions/upload-artifact`) is pinned to its **immutable 40-character Git commit SHA**.
   - Zero `${{ ... }}` expressions appear inside `run:` shell blocks. All inputs pass through `env:` and strict regex/path validation (including rejecting leading `-` or `..` in `scan_path` and passing `-- "$SCAN_PATH"`), eliminating CWE-78 script and CLI flag injection.

2. **Deterministic Cron Jitter for Multi-Repository Schedules ([Lines 392–401](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L392-L401)):**
   - When multiple repositories share a monthly cron schedule (`0 6 1 * *`), triggering simultaneously can cause Gemini Enterprise API quota spikes (`429 Resource Exhausted`).
   - On `schedule` events, the workflow computes a deterministic hash of `$GITHUB_REPOSITORY` (`cksum`) modulo `schedule_jitter_max_seconds` (default `300s`), staggering starts smoothly without delaying PR gates.

3. **WIF Credential Relocation, Subprocess Env Allowlist & Post-Run Shredding ([Lines 411–425](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L411-L425), [Lines 495–521](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L495-L521), [Lines 1361–1369](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1361-L1369)):**
   - Relocates `google-github-actions/auth` credentials atomically via `install -m 600` into `$RUNNER_TEMP/gcp-creds.json` so `git clean -fd` can never delete them mid-run.
   - Executes all `cm` invocations through `$RUNNER_TEMP/run-cm.sh` (`env -i` allowlist), stripping `ACTIONS_ID_TOKEN_REQUEST_TOKEN`, `ACTIONS_RUNTIME_TOKEN`, and unrelated runner secrets from `cm` child processes.
   - Shreds temporary WIF files and `~/.config/gcloud/{access_tokens.db,credentials.db}` in an `if: ${{ always() }}` final step.

4. **Pinned `v0.27.0` CLI Download, Automatic SHA-256 Enforcement, Scoped AppArmor & `chmod 555` Lockdown ([Lines 427–483](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L427-L483)):**
   - Downloads `cm-linux-amd64.zip` over TLS 1.2+ (`--proto '=https' --tlsv1.2 --connect-timeout 15 --max-time 120`, passing fallback OAuth headers via `curl -K -` stdin instead of argv).
   - Enforces `sha256sum --check --strict` automatically for the default `v0.27.0` release, locks down `$RUNNER_TEMP/cmbin` (`chmod 555`) to prevent cross-step `PATH` hijacking, and loads a binary-scoped AppArmor `userns` profile for `exebox` sandboxing on Ubuntu 24.04+.

5. **Alert-Wipeout-Safe SARIF, CWE Severity Floors & Dismissed-Alert Honoring ([Lines 678–889](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L678-L889)):**
   - Normalizes SARIF `artifactLocation.uri` and `region.startLine >= 1`, and **only uploads SARIF when `scan_exit_code == '0'`** so crashes or timeouts never auto-close existing GitHub Code Scanning alerts.
   - Enforces deterministic CWE-to-severity floors (e.g., CWE-78/89/94/95/502 → `CRITICAL`; CWE-22/77/79/287/306/611/798/918 → `HIGH`), honors native GitHub Code Scanning dismissed alerts (within `±15` lines) to prevent false-positive PR deadlocks, and emits zero-permission inline `::error file=...,line=...::` annotations on PR diffs.

6. **Protected Atomic Commits, Stacked PR Remediation & Credential-Safe `gh pr` Delivery ([Lines 890–1049](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L890-L1049), [Lines 1185–1313](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1185-L1313)):**
   - Runs in two strictly isolated modes: (a) default-branch async audits (`enable_autofix: true`, opening `codemender/remediate-<default_branch>-<path_slug>` → `main`), and (b) opt-in same-repo PR stacked fixes (`pr_autofix_stacked_pr: true`, checking out exact `PR_HEAD_SHA` so no stray `main` merge commits leak, opening `codemender/fix-pr-<N>-<path_slug>` → developer's feature branch, and posting a single pinned cross-link comment on PR `#<N>` while keeping the original PR gate fail-closed). External forks and `codemender/*` branches are strictly excluded.
   - Passes `-c core.hooksPath=/dev/null` on every Git command, blocks patches touching sensitive files (`.github/`, `.cmignore`, `CODEOWNERS`), preserves human review commits on open remediation PRs, stages safe new regression test files via `git add -A`, and pushes via `gh auth git-credential` + `--force-with-lease` (zero tokens in CLI URLs; GHES-compatible).

7. **Fail-Closed Gate & Unconditional FinOps Accounting ([Lines 1050–1168](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1050-L1168), [Lines 1315–1359](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1315-L1359)):**
   - Fails closed on **any** non-zero scan exit code (including OOM `137`, prompt-injection/general `2`, setup/IAM `10`–`40`), allowing exit `50` (duration cap) to warn only on async runs (`enforce_gate: false`) while skipping SARIF upload.
   - Always collects `cm stats --json` in the `always()` archive step so interrupted remediation runs still report full FinOps token spend.

---

### Step 5: Onboarding an Application Team Repository (`team-a-payments`)

To onboard any application repository—demonstrated live in [`Cotomacio/team-a-payments`](https://github.com/Cotomacio/team-a-payments) and [`Cotomacio/team-b-checkout`](https://github.com/Cotomacio/team-b-checkout)—the application squad adds **3 declarative configuration files** to their repository.

#### 5.1 File 1: `.cmignore` (Scope & Token Optimization)
Placed at the root of the application repository ([`examples/caller-repo/.cmignore`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.cmignore)) to exclude unit tests, lockfiles, generated stubs, and binary media while preserving SQL migrations, OpenAPI specs, and client-side JS attack surfaces:

```gitignore
# Dependency, VCS, Cache & Local Tooling Directories
.git/
.cm_project/
.codemender/
.exploit/
node_modules/
vendor/
target/
build/
dist/
out/
.next/
.nuxt/
coverage/
.terraform/
.gradle/
.mvn/
.venv/
venv/
__pycache__/
*.sarif

# Package Lockfiles (scanned by SCA / Wiz, not source SAST)
package-lock.json
yarn.lock
pnpm-lock.yaml
go.sum
Cargo.lock
poetry.lock

# Unit / Integration Test Suites & Mock Data
**/test/**
**/tests/**
**/__tests__/**
**/__mocks__/**
**/*Test.java
**/*Tests.java
**/*IT.java
**/*_test.go
**/*_test.py
**/*.spec.ts
**/*.test.ts
**/*.spec.tsx
**/*.test.tsx
**/*.spec.js
**/*.test.js
**/*.spec.jsx
**/*.test.jsx
testdata/
fixtures/

# Generated Protobuf / Client Stubs
**/generated/**
**/*.pb.go
**/*_pb2.py
**/*_pb2_grpc.py

# Minified Bundles, Sourcemaps, Documentation & Binary Media Assets
docs/
*.min.js
*.min.css
*.bundle.js
*.map
*.png
*.jpg
*.svg
*.woff2
*.pdf
*.md
```

#### 5.2 File 2: `.github/workflows/codemender-monthly-async.yml` (Deep Audit + Auto-PR)
Placed in [`.github/workflows/codemender-monthly-async.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.github/workflows/codemender-monthly-async.yml). Runs asynchronously on the 1st of each month (`cron: '0 6 1 * *'`, with automatic cron jitter) or via manual trigger (`workflow_dispatch`, including `dry_run: true`), performing a full `--deep` scan and opening an automated remediation PR:

```yaml
name: CodeMender — Monthly Deep Audit & Autonomous Remediation

on:
  schedule:
    - cron: '0 6 1 * *'     # 06:00 UTC on the 1st of every month (deterministic jitter applied automatically)
  workflow_dispatch:
    inputs:
      scan_mode:
        description: 'Scan mode override (deep or quick)'
        required: false
        default: 'deep'
        type: choice
        options:
          - deep
          - quick
      enable_autofix:
        description: 'Generate automated remediation PR (cm fix)'
        required: false
        default: true
        type: boolean
      dry_run:
        description: 'Preview scan scope & .cmignore without consuming tokens (0 tokens)'
        required: false
        default: false
        type: boolean

jobs:
  security-audit:
    permissions:
      contents: write          # Push remediation branch when enable_autofix is true
      pull-requests: write     # Open/update remediation Pull Request
      id-token: write          # Mint GCP Workload Identity Federation OIDC token
      security-events: write   # Upload SARIF v2.1.0 to GitHub Code Scanning
      actions: read            # Required by github/codeql-action/upload-sarif in private repos
    uses: Cotomacio/codemender-enterprise-workflows/.github/workflows/codemender-reusable.yml@v1.0.0
    with:
      gcp_project_id: ${{ vars.GCP_QUOTA_PROJECT }}
      gcp_wif_provider: ${{ vars.GCP_WIF_PROVIDER }}
      gcp_sa_email: ${{ vars.GCP_SA_EMAIL }}
      gcp_telemetry_bucket: ${{ vars.GCP_TELEMETRY_BUCKET }}
      scan_mode: ${{ inputs.scan_mode || 'deep' }}
      enable_autofix: ${{ inputs.enable_autofix != false }}
      dry_run: ${{ inputs.dry_run == true }}
      fix_severities: 'CRITICAL,HIGH'
      fix_limit: '5'
      cm_duration: '40m'
      fix_duration: '15m'
      schedule_jitter_max_seconds: '300'
      enforce_gate: false
      upload_sarif: true
```

#### 5.3 File 3: `.github/workflows/codemender-pr-gate.yml` (Fast PR Diff Gate + Optional Stacked Fix PR)
Placed in [`.github/workflows/codemender-pr-gate.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.github/workflows/codemender-pr-gate.yml). Runs on every non-draft Pull Request targeting `main` or `master` (skipping docs-only PRs), using `--diff` mode with adaptive `--diff-max-neighbors` and `--fail-on-truncation` (`enforce_gate: true`, fail-closed). With `pr_autofix_stacked_pr: true`, failing same-repo PRs with `CRITICAL` findings automatically generate a **stacked remediation PR** (`codemender/fix-pr-<N>-<path_slug>`) targeting the developer's feature branch—never mutating their branch directly, skipping forks, and leaving the original PR gate fail-closed until the developer reviews and merges the stacked fix PR (which automatically re-triggers the gate). Strict read-only repos can set `pr_autofix_stacked_pr: false` and keep `contents: read` / `pull-requests: read`:

```yaml
name: CodeMender — Pull Request Security Gate (Diff Mode)

on:
  pull_request:
    branches:
      - main
      - master
    paths-ignore:
      - '**.md'
      - 'docs/**'
      - 'LICENSE'
      - '.gitignore'

jobs:
  pr-security-gate:
    if: ${{ !github.event.pull_request.draft }}
    permissions:
      contents: write          # Push stacked fix branch (`codemender/fix-pr-<N>`) on same-repo CRITICAL findings (set `read` if pr_autofix_stacked_pr: false)
      pull-requests: write     # Open stacked fix PR & post pinned link comment (set `read` if pr_autofix_stacked_pr: false)
      id-token: write          # Mint GCP Workload Identity Federation OIDC token
      security-events: write   # Upload SARIF v2.1.0 annotations & query dismissed alerts
      actions: read            # Required by github/codeql-action/upload-sarif in private repos
    uses: Cotomacio/codemender-enterprise-workflows/.github/workflows/codemender-reusable.yml@v1.0.0
    with:
      gcp_project_id: ${{ vars.GCP_QUOTA_PROJECT }}
      gcp_wif_provider: ${{ vars.GCP_WIF_PROVIDER }}
      gcp_sa_email: ${{ vars.GCP_SA_EMAIL }}
      gcp_telemetry_bucket: ${{ vars.GCP_TELEMETRY_BUCKET }}
      scan_mode: 'diff'
      enable_autofix: false
      pr_autofix_stacked_pr: true
      pr_autofix_severities: 'CRITICAL'
      pr_autofix_limit: '3'
      fix_severities: 'CRITICAL,HIGH'
      cm_duration: '20m'
      fix_duration: '15m'
      diff_workers: '8'
      diff_max_neighbors: 'auto'
      fail_on_truncation: true
      enforce_gate: true
      upload_sarif: true
```

---

### Step 6: End-to-End Execution & Multi-Repo FinOps BigQuery Walkthrough (`team-a-payments` & `team-b-checkout`)

To validate the entire architecture end-to-end across multiple application teams, we onboarded two live consumer repositories:
1. **[`Cotomacio/team-a-payments`](https://github.com/Cotomacio/team-a-payments)** ([`app.py`](https://github.com/Cotomacio/team-a-payments/blob/main/app.py)) — Payment Gateway microservice with **2 intentional vulnerabilities**:
   - **SQL Injection (`CWE-89`, High)** in `/payments/lookup`
   - **OS Command Injection (`CWE-78`, High)** in `/payments/export-receipt`
2. **[`Cotomacio/team-b-checkout`](https://github.com/Cotomacio/team-b-checkout)** ([`app.py`](https://github.com/Cotomacio/team-b-checkout/blob/main/app.py)) — E-Commerce Checkout & Fulfilment service with **3 intentional vulnerabilities**:
   - **OS Command Injection (`CWE-78`, Critical)** in `/checkout/shipping-label`
   - **SQL Injection (`CWE-89`, High)** in `/checkout/apply-promo`
   - **Path Traversal (`CWE-22`, High)** in `/checkout/invoice-template`

#### 6.1 Multi-Repo Pipeline Execution Summary
- 🔗 **Team A Live Run (`#40699576701`):** [`https://github.com/Cotomacio/team-a-payments/actions/runs/40699576701`](https://github.com/Cotomacio/team-a-payments/actions/runs/40699576701)
- 🔗 **Team B Live Run (`#40699571878`):** [`https://github.com/Cotomacio/team-b-checkout/actions/runs/40699571878`](https://github.com/Cotomacio/team-b-checkout/actions/runs/40699571878)

| Pipeline Step | Team A (`team-a-payments`) | Team B (`team-b-checkout`) |
| :--- | :---: | :---: |
| `Authenticate to Google Cloud (WIF)` | ✅ Keyless OIDC (`codemender-ci@...`) | ✅ Keyless OIDC (`codemender-ci@...`) |
| `Protect WIF Credentials Outside Git Workspace` | ✅ Isolated in `$RUNNER_TEMP/gcp-creds.json` | ✅ Isolated in `$RUNNER_TEMP/gcp-creds.json` |
| `Download & Install CodeMender CLI` | ✅ Installed `cm` + verified SHA-256 | ✅ Installed `cm` + verified SHA-256 |
| `Execute CodeMender Scan (cm find)` | ✅ Found **2 HIGH** vulnerabilities (`37s`) | ✅ Found **1 CRITICAL, 2 HIGH** (`2m 12s`) |
| `Upload SARIF v2.1.0 to GitHub Code Scanning` | ✅ Uploaded (`category: codemender-deep`) | ✅ Uploaded (`category: codemender-deep`) |
| `Autonomous Remediation (cm fix -> Atomic Commits)` | ✅ Fixed **2/2** findings (`15m 09s`) | ✅ Fixed **3/3** findings (`27m 07s`) |
| `Export FinOps Telemetry & Archive SARIF to GCS` | ✅ Exported `telemetry.jsonl` & `sarif` (`--no-clobber`) | ✅ Exported `telemetry.jsonl` & `sarif` (`--no-clobber`) |
| `Open Autonomous Remediation Pull Request` | ✅ Opened [PR #2](https://github.com/Cotomacio/team-a-payments/pull/2) | ✅ Opened [PR #1](https://github.com/Cotomacio/team-b-checkout/pull/1) |

#### 6.2 Output 1: Native GitHub Code Scanning Alerts (SARIF v2.1.0)
Both repositories display their vulnerabilities natively in **Security → Code scanning**:
- **Team A (`team-a-payments`):** [Alert #1 (`CWE-78`)](https://github.com/Cotomacio/team-a-payments/security/code-scanning/1) & [Alert #2 (`CWE-89`)](https://github.com/Cotomacio/team-a-payments/security/code-scanning/2)
- **Team B (`team-b-checkout`):** [Code Scanning Alerts (`CWE-78`, `CWE-89`, `CWE-22`)](https://github.com/Cotomacio/team-b-checkout/security/code-scanning)

#### 6.3 Output 2: Automated Remediation Pull Requests with Atomic Commits
- **Team A ([PR #2](https://github.com/Cotomacio/team-a-payments/pull/2) / [PR #1](https://github.com/Cotomacio/team-a-payments/pull/1)):** Remediated SQL Injection (`CWE-89`) with parameterized SQL queries and OS Command Injection (`CWE-78`) by eliminating `shell=True` and enforcing strict regex validation.
- **Team B ([PR #1](https://github.com/Cotomacio/team-b-checkout/pull/1)):** Remediated all 3 vulnerabilities in 3 isolated atomic commits (`21d180bb` for OS Command Injection, `ec4994fd` for SQL Injection, and `5f12c6a6` for Path Traversal).

#### 6.4 Output 3: Centralized FinOps Telemetry in GCS & BigQuery External Table Analytics
After `cm fix` completes, the reusable workflow refreshes `cm stats --json` so both `find` and `fix` token buckets are captured, enriches the payload with GitHub repository/run metadata, and writes a single-line **Newline-Delimited JSON (`codemender-telemetry.jsonl`)** record to two immutable GCS paths using `--no-clobber`:

```text
gs://codemender-latam-codemender-telemetry/
├── codemender-telemetry/                                       # 1. Partitioned Audit Archive (SARIF + Findings + Stats)
│   └── Cotomacio/
│       ├── team-a-payments/2026/10/28/20261028T140308Z-40699576701/
│       │   ├── codemender.sarif
│       │   ├── findings-open.json
│       │   ├── stats.json
│       │   └── telemetry.jsonl
│       └── team-b-checkout/2026/10/28/20261028T141632Z-40699571878/
│           ├── codemender.sarif
│           ├── findings-open.json
│           ├── stats.json
│           └── telemetry.jsonl
└── codemender-finops-jsonl/                                    # 2. Flat NDJSON Prefix for BigQuery External Table
    ├── 20261028T140308Z-40699576701-Cotomacio_team-a-payments.jsonl
    └── 20261028T141632Z-40699571878-Cotomacio_team-b-checkout.jsonl
```

##### Required Operator Permissions & Provisioning (`scripts/setup-finops-bigquery.sh`)
Before running [`scripts/setup-finops-bigquery.sh`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/scripts/setup-finops-bigquery.sh), ensure the operator holds the following IAM roles (verified by the script's `[0/4]` pre-flight check):
- `roles/serviceusage.serviceUsageAdmin` (if `bigquery.googleapis.com` is not yet enabled)
- `roles/bigquery.dataEditor` (or `roles/bigquery.admin`) + `roles/bigquery.jobUser` on `$PROJECT_ID`
- `roles/storage.objectViewer` on `gs://codemender-latam-codemender-telemetry`

Run the provisioning script once to create the `codemender_finops` dataset, the `scan_telemetry` External Table over `gs://codemender-latam-codemender-telemetry/codemender-finops-jsonl/*.jsonl`, and two executive FinOps views:

```bash
./scripts/setup-finops-bigquery.sh codemender-latam codemender-latam-codemender-telemetry codemender_finops
```

##### Live BigQuery Query 1: Executive Multi-Repository FinOps Summary (`v_repository_finops_summary`)
```sql
SELECT
  repository, scan_mode, total_scans,
  total_findings_detected AS detected,
  total_findings_remediated AS remediated,
  total_input_tokens, total_cached_tokens,
  total_output_tokens, total_thought_tokens, total_tokens,
  avg_cache_hit_pct, total_duration_sec, estimated_cost_usd
FROM `codemender-latam.codemender_finops.v_repository_finops_summary`;
```

**Live BigQuery Output (`codemender-latam`):**

| `repository` | `scan_mode` | `total_scans` | `detected` | `remediated` | `total_input_tokens` | `total_cached_tokens` | `total_output_tokens` | `total_thought_tokens` | `total_tokens` | `avg_cache_hit_pct` | `total_duration_sec` | `estimated_cost_usd` |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Cotomacio/team-b-checkout` | `deep` | `1` | `3` | `3` | `1,680,613` | `1,237,576` | `5,419` | `50,676` | `1,736,708` | `73.64%` | `1,759.5s` | **`$1.5015`** |
| `Cotomacio/team-a-payments` | `deep` | `1` | `2` | `2` | `907,225` | `653,921` | `4,415` | `16,120` | `927,760` | `72.08%` | `945.9s` | **`$0.7263`** |

##### Live BigQuery Query 2: Command Bucket Breakdown — `find` vs. `fix` (`v_command_bucket_breakdown`)
```sql
SELECT
  repository, command_bucket, requests,
  input_tokens, cached_tokens, output_tokens, thought_tokens,
  total_tokens, cache_hit_pct, duration_formatted
FROM `codemender-latam.codemender_finops.v_command_bucket_breakdown`;
```

**Live BigQuery Output (`codemender-latam`):**

| `repository` | `command_bucket` | `requests` | `input_tokens` | `cached_tokens` | `output_tokens` | `thought_tokens` | `total_tokens` | `cache_hit_pct` | `duration_formatted` |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `Cotomacio/team-b-checkout` | `fix` | `3` | `1,603,111` | `1,197,237` | `3,847` | `32,076` | `1,639,034` | `74.68%` | `27m 07s` |
| `Cotomacio/team-b-checkout` | `find --deep` | `1` | `77,502` | `40,339` | `1,572` | `18,600` | `97,674` | `52.05%` | `02m 12s` |
| `Cotomacio/team-a-payments` | `fix` | `2` | `887,626` | `650,000` | `3,329` | `13,697` | `904,652` | `73.23%` | `15m 09s` |
| `Cotomacio/team-a-payments` | `find --deep` | `1` | `19,599` | `3,921` | `1,086` | `2,423` | `23,108` | `20.01%` | `00m 37s` |

> [!TIP]
> **FinOps Insight — Over 72% Context Cache Efficiency & Sub-Dollar Remediation:**  
> Across both repositories (`2.66M` total tokens), **Gemini Enterprise** Context Caching served **72.1% to 73.6%** of all input tokens from cache. Full deep-scan detection plus autonomous patch generation and verification cost **`$0.73` total for Team A (`$0.36` per fixed vulnerability)** and **`$1.50` total for Team B (`$0.50` per fixed vulnerability)**. Platform teams can connect **Looker Studio** or a **BigQuery Data Agent** directly to `codemender-latam.codemender_finops.v_repository_finops_summary` for real-time FinOps chargeback by `team_id`, `repository`, and `cm_model`. *(Note: CodeMender `v0.27.0` supports `gemini-4-hydrogen`, `gemini-4-neon`, and `gemini-4-carbon`; starting January 12, 2027, `gemini-4-hydrogen` and `gemini-4-neon` sessions also bill cache writes at `1.25x` standard input pricing. Reconcile authoritative invoices against Google Cloud Billing Export.)*

---

## 3. Enterprise Governance & Security Hardening Reference

This section documents the engineering and security hardening controls built into the reference architecture.

### 3.1 Supply-Chain Hardening: Immutable Workflow Versioning (`@v1.0.0` vs `@main`) & Pinned CLI (`v0.27.0`)

In the demo repositories (`team-a-payments` and `team-b-checkout`), caller workflows can reference `@main` during testing, while **production repositories** should pin to a signed Git release tag (e.g., `@v1.0.0`) or a 40-character commit SHA and enforce PR gates via **GitHub Organization Required Workflows / Rulesets**:

```yaml
# Recommended for Production Repositories:
uses: Cotomacio/codemender-enterprise-workflows/.github/workflows/codemender-reusable.yml@v1.0.0
```
`codemender-reusable.yml` pins **`cm_version: '0.27.0'`** (the December 7, 2026 security release) with automatic SHA-256 verification (`374793633e1bfe56435d8f99dbdcf697b613b901d61d11d6bb621c8f1343524d`) and locks the binary directory read-only (`chmod 555`).

---

### 3.2 Data Privacy, Gemini Enterprise Zero Data Retention, Regional Residency & VPC Service Controls

Enterprise organizations frequently require strict guarantees regarding source code confidentiality when invoking cloud AI models:

1. **Google Cloud Data Governance Guarantee:** Under Google Cloud's Enterprise Data Governance terms for **Gemini Enterprise**, customer source code, prompts, and generated patches sent to Gemini models **are never used to train Google foundation models**.
2. **Zero Data Retention & Abuse Monitoring Exemption:** Customers can enable **Zero Data Retention (ZDR)** and opt out of human abuse review caching on their Google Cloud project (`codemender-latam`) so prompts and code context are processed strictly in memory.
3. **Regional Data Residency (`cm_location`):** If organizational data residency policies require regional API endpoints rather than `global`, pass `cm_location: 'us-central1'` or `cm_location: 'europe-west1'` to the reusable workflow and set `BUCKET_LOCATION` to the matching region when running `setup-enterprise-wif-and-gcs.sh`.
4. **VPC Service Controls (VPC-SC) & Self-Hosted Runners:**
   - For organizations enforcing **VPC Service Controls** perimeters around `aiplatform.googleapis.com` (the backward-compatible Gemini Enterprise endpoint) and `storage.googleapis.com`, deploy **GitHub Actions Runner Controller (ARC)** on internal Google Kubernetes Engine (GKE) clusters inside the authorized VPC network.
   - Configure an ingress/egress policy or Private Google Access (`private.googleapis.com`) so all CodeMender traffic remains entirely on Google's private backbone.

---

### 3.3 Untrusted Code Execution Isolation, Ephemeral Runner Hardening & CodeMender `v0.27.0` Controls

During `cm find` and `cm fix`, CodeMender may inspect source files and optionally execute build/test verification commands. To isolate untrusted Pull Requests and leverage **CodeMender `v0.25.0`–`v0.27.0`** capabilities:
1. **Ephemeral VM Isolation & `on: pull_request`:** PR gates run strictly on `on: pull_request` (never `pull_request_target`) inside single-use `ubuntu-24.04` VMs (or ephemeral GKE ARC pods). Strict read-only PR gates use `contents: read`; opt-in stacked fix PRs (`pr_autofix_stacked_pr: true`) are hard-restricted to same-repo PRs (forks and `codemender/*` branches are excluded) and never expose `GITHUB_TOKEN` to `cm`.
2. **Allowlisted Subprocess Env (`env -i`) & Default-On OS Sandbox (`cm_sandbox: true`, `v0.27.0`):** Every `cm` command executes via `$RUNNER_TEMP/run-cm.sh` ([Lines 495–521](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L495-L521)), stripping `ACTIONS_ID_TOKEN_REQUEST_TOKEN` and unrelated runner tokens, while locking `$RUNNER_TEMP/cmbin` (`chmod 555`). On Ubuntu 24.04+ runners enforcing `kernel.apparmor_restrict_unprivileged_userns=1`, the workflow automatically installs a binary-scoped AppArmor profile granting `userns` **strictly to the SHA-256-verified `cm` binary** ([Lines 466–478](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L466-L478)), enabling full `v0.25.0`/`v0.27.0` `exebox` OS sandboxing (read-only VCS metadata, runtime dependency envs, auto-executing build configs, and credential-env stripping) without weakening host-wide AppArmor protections.
3. **Untrusted Config & `.cmignore` Isolation (`v0.23.0+`):** Enforces `CM_IGNORE_PROJECT_CONFIG: 'true'` ([Line 257](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L257)), purges `.cm_project`/`.codemender`/`.exploit` ([Line 489](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L489)), and swaps in the reviewed base-branch `.cmignore` on `pull_request` gates ([Lines 564–581](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L564-L581)).
4. **Full Git Hook Suppression & Protected-Path Patch Guard:** Every Git invocation passes `-c core.hooksPath=/dev/null` (blocking `pre-commit`, `post-commit`, `post-checkout`, and `pre-push` hooks), and `cm fix` rejects any patch touching `.github/`, `.cmignore`, or `CODEOWNERS` ([Lines 991–1000](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L991-L1000)). `cm fix --trust-repo-instructions` (`AGENTS.md`) remains **OFF** by default and permanently forbidden on PRs.
5. **Split Duration Budgets (`40m` / `15m`), Truncation Fail-Closed & Exit Code `2`/`10`–`50`/`137` Handling:** Uses `CM_STALL_DETECTION: 'on'`, `--fail-on-truncation`, adaptive `--diff-max-neighbors`, a 65-minute autofix wall-clock guard, redacted `cm support-bundle --skip-health` archiving, and alert-wipeout-safe SARIF upload (`scan_exit_code == '0'`).
6. **Agent IAM Authorization (`roles/aiplatform.agentsUser`) & Dec 7, 2026 IAM Clarification:** `setup-enterprise-wif-and-gcs.sh` binds `roles/aiplatform.agentsUser` alongside `roles/aiplatform.user`; removal of Memory Bank and Sessions permissions from `roles/aiplatform.user` does not affect CodeMender.
7. **Post-Run Credential Shredding:** The final step ([Lines 1361–1369](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1361-L1369)) deletes `$RUNNER_TEMP/gcp-creds.json`, `application_default_credentials.json`, and gcloud SQLite token caches (`access_tokens.db`, `credentials.db`).

#### Empirical A/B Benchmark Results (`Cotomacio/team-a-payments`, `cm v0.27.0`, `ubuntu-24.04`)

| Experiment | Run | Configuration | Scan Time | Total Tokens (Cached) | Total Job Time | Outcome |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Baseline (No Sandbox)** | [`#48437204149`](https://github.com/Cotomacio/team-a-payments/actions/runs/48437204149) | `gemini-3.8-flash`, `cm_sandbox: false` | `30s` | `24.0k` (`3.9k`) | `1m 43s` | 2 findings (`1 CRIT, 1 HIGH`) |
| **Scoped AppArmor Sandbox** | [`#48438219380`](https://github.com/Cotomacio/team-a-payments/actions/runs/48438219380) | `gemini-3.8-flash`, `cm_sandbox: true` | `28s` | `25.4k` (`0`) | `1m 31s` | Full `exebox` OS sandbox active; zero latency penalty |
| **Sandbox + `--enable-bash`** | [`#48438554821`](https://github.com/Cotomacio/team-a-payments/actions/runs/48438554821) | `gemini-3.8-flash`, `cm_sandbox: true`, `enable_bash: true` | `43s` | `30.1k` (`7.9k`) | `1m 38s` | Works cleanly inside sandbox (best reserved for large/monorepo repos) |
| **`gemini-4-hydrogen` *(Default)*** | [`#48439013569`](https://github.com/Cotomacio/team-a-payments/actions/runs/48439013569) | **`gemini-4-hydrogen`, `cm_sandbox: true`** | **`27s`** | **`9.0k` (`3.2k`, `54.2%`)** | `1m 42s` | **64.6% fewer tokens** than `3.8-flash`, **5.6× faster** than `4-neon` |
| **`gemini-4-neon`** | [`#48439314113`](https://github.com/Cotomacio/team-a-payments/actions/runs/48439314113) | `gemini-4-neon`, `cm_sandbox: true` | `2m 31s` | `19.4k` (`8.1k`, `53.3%`) | `3m 48s` | 2 findings (`100%` conf); higher frontier reasoning latency |
| **Synchronous `cm verify` *(Excluded)*** | [`#48440893252`](https://github.com/Cotomacio/team-a-payments/actions/runs/48440893252) | `gemini-4-hydrogen`, `cm_sandbox: true`, `cm verify` | `29s` | — | `>18m` *(cancelled)* | Stalled building/running exploit PoCs on bare runner without app deps; intentionally excluded |
| **Full End-to-End Auto-Fix + Tests** | [`#48443974325`](https://github.com/Cotomacio/team-a-payments/actions/runs/48443974325) | **`gemini-4-hydrogen`, `cm_sandbox: true`, `enable_autofix: true`** | `32s` | `17.1k` (`find`) | **`3m 41s`** | **4.3× faster** than `3.8-flash` (`15m 46s`); opened [PR `#3`](https://github.com/Cotomacio/team-a-payments/pull/3) with 2 atomic fixes + 173-line `test_app.py` |

#### Architectural Decision: Why `cm verify` Is Intentionally Omitted from Bare CI Runners

`cm verify` is intentionally **not included** in this stateless GitHub Actions reusable workflow:
- **Runtime & Toolchain Mismatch:** The Hub-and-Spoke reusable workflow is designed for zero-configuration onboarding on stock `ubuntu-24.04` runners without per-repo build steps. Even when `--skip-toolchain-check` and `--skip-exploit-verification` are passed, the `cm verify` agent still attempts to build/run an exploit PoC during the session (the latter flag only skips post-session standalone replay of `.exploit/exploit.sh`). On bare runners lacking pre-installed application dependencies (and inside an `exebox` sandbox), `cm verify` stalled for `>18m` on 2 findings ([Run `#48440893252`](https://github.com/Cotomacio/team-a-payments/actions/runs/48440893252)).
- **Model Safety-Filter Fallback:** Running exploit PoC generation on `gemini-4-hydrogen` triggers safety filter `code=13` and automatically falls back to `gemini-3.8-flash-cyber`, introducing unpredictable latency and model-switching behavior in automated CI pipelines.
- **False-Positive Handling Without `cm verify`:** False positives are handled deterministically and with zero CI stall risk via native GitHub Code Scanning dismissed-alert honoring (`±15` lines), deterministic CWE severity floors, and `cm fix` remediation PRs paired with generated regression unit tests.
- **Where `cm verify` Belongs Instead:** Run `cm verify <id>` locally on developer/AppSec workstations with a working application environment, inside a repo-specific custom build-container pipeline where dependencies are pre-installed, or via the GCP Cloud Run GitOps Control Plane (`codemender-gitops-starter-kit`) using interactive `/verify` ChatOps.

---

### 3.4 Architecture Selection Guide: Stateless GitHub Actions vs. Cloud Run GitOps Control Plane

| Criteria | Stateless Hub-and-Spoke GHA (`codemender-enterprise-workflows`) | GCP-Hosted Control Plane (`codemender-gitops-starter-kit`) |
| :--- | :--- | :--- |
| **Operational Footprint** | **Zero always-on GCP compute** (WIF + GCS + optional BigQuery External Table). | 3 Cloud Run services + Cloud Run Job + Firestore + Secret Manager + custom polyglot Docker image. |
| **Org-Wide Rollout** | **Native multi-repo** via 1 central `workflow_call` + Organization Variables + zero static GitHub PATs. | Single-repo per deployment (`--repo`) using a repo-scoped fine-grained GitHub PAT in Secret Manager. |
| **Developer Workflow & `cm verify`** | Fail-closed PR gate + inline diff annotations + native GitHub Code Scanning dismissals + opt-in **Stacked Fix PR** on `CRITICAL` PR findings + monthly atomic Auto-PRs (`cm verify` intentionally omitted on bare runners). | Interactive PR ChatOps (`/verify`, `/fix`, `/approve`, `/dismiss [CATEGORY]`, `/cancel`) inside a pre-built polyglot container via `pull_request_target` relay. |
| **100k+ File Monorepos** | Supports subdirectory matrix via `scan_path` slug isolation; bounded by runner RAM/timeout. | Purpose-built 3-stage parallel Cloud Run Job sharding (`8 vCPU / 32 GiB`), sparse checkout & GCS profile cache. |
| **Best Fit** | Standard microservices, rapid org-wide DevSecOps rollout, minimal infra toil, WORM FinOps/ASPM (**Wiz**). | Mega-monorepos (10k–140k+ files), interactive `/verify` ChatOps in build containers, or private on-prem Git over Interconnect without GHA ARC. |

---

### 3.5 GitHub Rulesets, Required Status Checks & Signed Commits (`secrets.pr_token`)

In enterprises where `main` is protected by **GitHub Repository Rulesets** requiring status checks (unit tests, SAST) to pass before merging:
- **Known GitHub Actions Platform Behavior:** By default, branches pushed and Pull Requests opened using the built-in `secrets.GITHUB_TOKEN` **do not trigger downstream `on: pull_request` workflows** (a GitHub anti-recursion safeguard).
- **Enterprise Solution Built Into `codemender-reusable.yml`:** The reusable workflow supports an optional `secrets.pr_token` secret ([Lines 237–239](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L237-L239), [Line 1198](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/.github/workflows/codemender-reusable.yml#L1198)). Organizations can pass a **GitHub App Installation Token** via `secrets: pr_token: ${{ secrets.CODEMENDER_APP_TOKEN }}`. Pull Requests opened with a GitHub App token automatically trigger all required CI status checks and push via `gh auth git-credential` (never exposing the token in `git push` CLI arguments). *(Note: for Stacked Fix PRs on failing PRs, merging the stacked PR into the feature branch is performed by a human developer, which naturally re-triggers the original PR's security gate even with the default `GITHUB_TOKEN`.)*

---

## 4. Enterprise Rollout Checklist for Customers

- [ ] **1. GCP Project & APIs:** Select or create a dedicated GCP project for CodeMender quota, verify operator IAM permissions, and run [`scripts/setup-enterprise-wif-and-gcs.sh`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/scripts/setup-enterprise-wif-and-gcs.sh) with `ENFORCE_JOB_WORKFLOW_REF=true` and `RETENTION_PERIOD=365d`.
- [ ] **2. Optional BigQuery FinOps Setup:** Run [`scripts/setup-finops-bigquery.sh`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/scripts/setup-finops-bigquery.sh) to provision the `codemender_finops` BigQuery dataset, External Table, and executive FinOps views.
- [ ] **3. Central Workflow Repo:** Fork or copy [`Cotomacio/codemender-enterprise-workflows`](https://github.com/Cotomacio/codemender-enterprise-workflows) into your GitHub Organization, tag an immutable release (`v1.0.0`), and enable **Actions → Access → Accessible from repositories in the organization**.
- [ ] **4. Organization Variables:** Configure `GCP_QUOTA_PROJECT`, `GCP_WIF_PROVIDER`, `GCP_SA_EMAIL`, and `GCP_TELEMETRY_BUCKET` in GitHub Organization Variables.
- [ ] **5. Pilot Onboarding:** Copy [`.cmignore`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.cmignore), [`codemender-monthly-async.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.github/workflows/codemender-monthly-async.yml), and [`codemender-pr-gate.yml`](https://github.com/Cotomacio/codemender-enterprise-workflows/blob/main/examples/caller-repo/.github/workflows/codemender-pr-gate.yml) into pilot repositories (such as [`Cotomacio/team-a-payments`](https://github.com/Cotomacio/team-a-payments) and [`Cotomacio/team-b-checkout`](https://github.com/Cotomacio/team-b-checkout)) and trigger a `workflow_dispatch` run.
- [ ] **6. Organization-Wide Rollout:** Roll out the 3 template files across your organization's application repositories via an automated onboarding PR or GitHub repository template.
