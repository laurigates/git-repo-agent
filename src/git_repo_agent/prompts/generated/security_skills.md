## git-security-checks

# Git Security Checks


## Core Expertise

- **gitleaks**: Scan for hardcoded secrets and credentials using regex + entropy analysis
- **Pre-commit Hooks**: Automated security validation before commits
- **Declarative Allowlisting**: Manage false positives via `.gitleaks.toml` configuration
- **Security-First Workflow**: Prevent credential leaks before they happen


## Quick Security Scan (Recommended)

Run the comprehensive security scan pipeline in one command:

```bash

# Full scan: git history, plus the names of all tracked files
bash "${CLAUDE_PLUGIN_ROOT}/skills/git-security-checks/scripts/security-scan.sh"


# Staged-only: check only files about to be committed
bash "${CLAUDE_PLUGIN_ROOT}/skills/git-security-checks/scripts/security-scan.sh" --staged-only
```

The script checks: gitleaks scan (`STATUS=inert_config` when `.gitleaks.toml` loads zero rules), sensitive file patterns, .gitignore coverage, high-entropy strings in diffs, and pre-commit hook status. See [scripts/security-scan.sh](scripts/security-scan.sh) for details.


## Gitleaks Workflow


### Initial Setup

```bash

# Install gitleaks (macOS)
brew install gitleaks


# Install gitleaks (Go)
go install github.com/zricethezav/gitleaks/v8@latest


# Install gitleaks (binary download)

# See https://github.com/gitleaks/gitleaks/releases


# What each command reads (gitleaks 8.19 and later)
gitleaks git .              # commits only: uncommitted changes are not scanned
gitleaks git --staged .     # the index: what the next commit adds
gitleaks dir .              # files on disk, also untracked and ignored ones
echo "$TEXT" | gitleaks stdin


# Show the findings without printing the secrets
gitleaks git --staged --redact --verbose .
```

`detect` and `protect` are the old names of these: `detect --source .` is `gitleaks git .`, and
`protect --staged` is `gitleaks git --staged .`. They still run, but are hidden from `--help`.
The exit code is 1 when something is found.


### Configuration

Create `.gitleaks.toml` for project-specific allowlists. Keep the `[extend]` block: gitleaks loads rules only from `[extend]` and `[[rules]]`, so a file with just an `[[allowlists]]` table loads zero rules and every scan reports clean. `scripts/security-scan.sh` reports that as `CONFIG=inert`.

```toml
title = "Gitleaks Configuration"

[extend]
useDefault = true

[[allowlists]]
description = "Project-wide allowlist for false positives"
paths = [
    '''test/fixtures/.*''',
    '''.*\.test\.(ts|js)$''',
]

regexes = [
    '''fake-key-for-testing''',
]
```

`regexes` are matched against the found secret, unless `regexTarget` is `"match"` or
`"line"`. Before 8.25 the table was the single `[allowlist]`, which still works.


### Pre-commit Scan Workflow

Run gitleaks before every commit:

```bash
git add src/file.ts
gitleaks git --staged .


# With a config in another place than .gitleaks.toml
gitleaks git --staged --config path/to/gitleaks.toml .
```


### Managing False Positives

Gitleaks provides declarative methods for handling false positives. Every `.gitleaks.toml` snippet in this section starts with the `[extend]` block from [Configuration](#configuration), because the file replaces the built-in ruleset rather than adding to it.

**1. Inline comments** — mark specific lines:

```bash

# This line is safe
API_KEY = "fake-key-for-testing-only"  # gitleaks:allow


# Works in any language
password = "test-fixture"  # gitleaks:allow
```

**2. Path-based exclusions** — in `.gitleaks.toml`:

```toml
[extend]
useDefault = true

[[allowlists]]
paths = [
    '''test/fixtures/.*''',
    '''.*\.example$''',
    '''package-lock\.json$''',
]
```

**3. Regex-based allowlists** — for specific patterns:

```toml
[extend]
useDefault = true

[[allowlists]]
regexes = ['''PLACEHOLDER''']
```

**4. Per-rule allowlists** — target specific detection rules:

```toml
[extend]
useDefault = true

[[allowlists]]
targetRules = ["generic-api-key"]
regexes = ['''test-api-key-.*''']
paths = ['''test/.*''']
```

**5. One finding** — put its fingerprint in `.gitleaksignore`. This is the narrowest
form, and the one for a revoked secret that stays in history:

```bash
gitleaks git --report-format json --report-path - --redact . | jq -r '.[].Fingerprint'
```


### Complete Pre-commit Security Flow

```bash

# 1. Stage first: the scan reads the index, so before `git add` it passes on zero bytes
git add src/file.ts


# 2. Scan what is staged
gitleaks git --staged --redact --verbose .


# 3. Run the pre-commit hooks on the staged files
pre-commit run --show-diff-on-failure


# 4. Show what's staged
git status
git diff --cached --stat


# 5. Commit if everything passes
git commit -m "feat(auth): add authentication module"
```


## Pre-commit Hook Integration


### .pre-commit-config.yaml

Example configuration with gitleaks:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.0
    hooks:
      - id: gitleaks
```


### Running Pre-commit Hooks

```bash

# Run all hooks on all files
pre-commit run --all-files


# Run all hooks on staged files only
pre-commit run


# Run specific hook
pre-commit run gitleaks


# Show diff on failure for debugging
pre-commit run --all-files --show-diff-on-failure


# Install hooks to run automatically on commit
pre-commit install
```


### `--files` does not scope the gitleaks hook — stage first

`pre-commit run gitleaks --files <path>` looks like a scoped scan and is not
one. Upstream declares the hook `pass_filenames: false`, so the paths never
reach it, and its entry scans `--staged`:

```yaml

# gitleaks/.pre-commit-hooks.yaml, v8.30.0
- id: gitleaks
  entry: gitleaks git --pre-commit --redact --staged --verbose
  pass_filenames: false
```

In a clean worktree nothing is staged, so the command scans **zero bytes** and
prints `Passed`. Measured on one file containing a real JWT, same command both
times:

| State of the file | Result |
|---|---|
| worktree only (`??`) | `Detect hardcoded secrets … Passed` — `0 commits scanned` |
| `git add`-ed | `RuleID: jwt … leaks found: 1` |

The failure direction is what makes this worth knowing: a `--files` invocation
quoted as proof of a clean scan is a **false all-clear**, and it looks exactly
like a real one. Always:

```bash
git add <paths>
pre-commit run gitleaks
```

Two habits that generalise past gitleaks:

- **Before trusting a hook's green, read its `pass_filenames` in the upstream
  `.pre-commit-hooks.yaml` at the pinned `rev`.** A hook that ignores filenames
  ignores your scoping flag too.
- **Control-test the hook.** Put a known-bad value in a scratch file, stage it,
  and confirm the hook goes red before believing that it went green. Choose the
  bad value carefully — gitleaks does not flag AWS's own documented example key
  (`wJalrXUtnFEMI…EXAMPLEKEY`), so a probe built from one passes and proves
  nothing. A JWT or another high-entropy token works.

For detection rule coverage, false-positive management, leak remediation, CI/CD integration, troubleshooting, and the complete gitleaks/pre-commit command reference, see .


# Git Security Checks - Reference

Detailed gitleaks patterns, false-positive management, leak remediation, CI/CD integration, troubleshooting, and the complete command reference.


## Common Secret Patterns

Gitleaks ships with over 200 built-in rules covering:

- **API Keys**: AWS, GitHub, Stripe, Google, Azure, etc.
- **Authentication Tokens**: JWT, OAuth tokens, session tokens
- **Passwords**: Hardcoded passwords in config files
- **Private Keys**: RSA, SSH, PGP private keys
- **Database Credentials**: Connection strings with passwords
- **Generic Secrets**: High-entropy strings that look like secrets


### Examples of What Gets Detected

```bash

# Detected: Hardcoded API key
API_KEY = "sk_live_abc123def456ghi789"  # gitleaks:allow


# Detected: AWS credentials
aws_access_key_id = AKIAIOSFODNN7EXAMPLE  # gitleaks:allow


# Detected: Database password
DB_URL = "postgresql://user:Pa$$w0rd@localhost/db"  # gitleaks:allow


# Detected: Private key  # gitleaks:allow
-----BEGIN RSA PRIVATE KEY-----  # gitleaks:allow
MIIEpAIBAAKCAQEA...  # gitleaks:allow
```


## Managing False Positives


### Excluding Files

In `.gitleaks.toml`, under the `[extend]` block that loads the default rules (an
`[[allowlists]]` table on its own loads zero rules):

```toml
[extend]
useDefault = true

[[allowlists]]
paths = [
    '''package-lock\.json$''',
    '''.*\.lock$''',
]
```


### Inline Ignore Comments

```python

# In code, mark false positives
api_key = "test-key-1234"  # gitleaks:allow


# Works in any language comment style
password = "fake-password"  # gitleaks:allow
```


## Security Best Practices


### Never Commit Secrets

- **Use environment variables**: Store secrets in .env files (gitignored)
- **Use secret managers**: AWS Secrets Manager, HashiCorp Vault, etc.
- **Use CI/CD secrets**: GitHub Secrets, GitLab CI/CD variables
- **Rotate leaked secrets**: If accidentally committed, rotate immediately


### Secrets File Management

```bash

# Example .gitignore for secrets
.env
.env.local
.env.*.local
*.pem
*.key
credentials.json
config/secrets.yml
.api_tokens
```


### Handling Legitimate Secrets in Repo

For test fixtures or examples:

```bash

# 1. Use obviously fake values
API_KEY = "fake-key-for-testing-only"  # gitleaks:allow


# 2. Use placeholders
API_KEY = "<your-api-key-here>"  # gitleaks:allow


# 3. Add path exclusion in .gitleaks.toml for test fixtures
```


## Emergency: Secret Leaked to Git History

If a secret is committed and pushed:


### Immediate Actions

```bash

# 1. ROTATE THE SECRET IMMEDIATELY

# - Change passwords, revoke API keys, regenerate tokens

# - Do this BEFORE cleaning git history


# 2. If the commit is NOT pushed yet: take the secret out of it

# (edit the file first)
git add path/to/file
git commit --amend --no-edit
```

A pushed secret is public from that moment, and rotation is the fix. Rewriting history
is optional cleanup: GitHub keeps the old commits reachable by SHA, in forks and in
pull requests, until its support removes them.


### Full History Cleanup

```bash

# Rewrites every commit hash: agree with everyone who has a clone first.

# Run it in a fresh clone; it removes the origin remote on purpose.

# It is a separate tool: uv tool install git-filter-repo
git filter-repo --path path/to/secret/file --invert-paths


# Or replace the string in all files. Keep the file with the secret outside the repo.
git filter-repo --replace-text ../replacements.txt   # line: <secret>==>REDACTED
```


### Prevention

```bash

# Scans the staged files, so stage first
pre-commit run gitleaks


# Check what's being committed
git diff --cached


# Use .gitignore for sensitive files
echo ".env" >> .gitignore
echo ".api_tokens" >> .gitignore
```


## Workflow Integration


### Daily Development Flow

```bash
git add src/feature.ts
git diff --cached  # Review changes
gitleaks git --staged --redact --verbose .
git commit -m "feat(feature): add new capability"  # the hook scans again
```


### CI/CD Integration

```yaml

# Example GitHub Actions workflow
name: Security Checks

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          fetch-depth: 0
      - name: Gitleaks
        uses: gitleaks/gitleaks-action@v3.0.0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }} # organizations only
```

Add `permissions: contents: read`, and pin both actions to a commit SHA. In an
organization the action needs a licence key; the gitleaks binary does not.


## Troubleshooting


### Too Many False Positives

```bash

# Check what rules are triggering
gitleaks git --report-format json --report-path - --redact . | jq -r '.[].RuleID' | sort | uniq -c


# Add targeted allowlists in .gitleaks.toml

# Use path exclusions for test fixtures

# Use regex exclusions for known safe patterns

# Use inline gitleaks:allow for individual lines
```


### Pre-commit Hook Failing

```bash

# Run pre-commit in verbose mode
pre-commit run gitleaks --verbose


# Check gitleaks config validity
gitleaks git --verbose --log-level debug .


# Update pre-commit hooks
pre-commit autoupdate
```


### Scanning Git History

```bash

# Scan entire git history for leaked secrets
gitleaks git --log-opts="--all" .


# Scan specific commit range
gitleaks git --log-opts="HEAD~10..HEAD" .


# Report only what is new since a first scan (the report holds the secrets: do not commit it)
gitleaks git --report-path baseline.json .
gitleaks git --baseline-path baseline.json .
```


## Tools Reference


### Gitleaks Commands

```bash
gitleaks git .                                    # history of the current branch
gitleaks git --log-opts="--all" .                 # every branch
gitleaks git --log-opts="main..HEAD" .            # one range
gitleaks git --staged .                           # the index
gitleaks dir .                                    # files on disk
gitleaks git --config path/to/config.toml .
gitleaks git --redact --verbose .
gitleaks git --report-format json --report-path report.json .   # also csv, junit, sarif
```


### pre-commit Commands

```bash

# Install hooks
pre-commit install


# Run all hooks
pre-commit run --all-files


# Run specific hook
pre-commit run gitleaks


# Update hook versions
pre-commit autoupdate


# Uninstall hooks
pre-commit uninstall
```

---

## configure-security

# /configure:security

Check and configure security scanning tools for dependency audits, SAST, and secret detection.


## Execution

Execute this security scanning configuration check:


### Step 1: Fetch latest tool versions

Verify latest versions of Trivy, Grype, gitleaks, pip-audit, cargo-audit, and CodeQL with WebSearch or WebFetch before configuring. The release source for each tool is in [references/tool-versions.md](references/tool-versions.md).


### Step 2: Detect project languages and security posture

Run the detection script to scan the project for language signals and the
three security layers (dependency auditing / SAST / secret detection) plus a
SECURITY.md policy:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/configure-security.sh" --home-dir "$HOME"
```

Parse `STATUS=` and the `ISSUES:` block from the output. The `KEY=VALUE` lines
report language detection (`LANG_*`) and the per-layer presence matrix.

`DEPENDENCY_AUTOMATION` is the layer verdict — true when **either** `RENOVATE` or
`DEPENDABOT` is true. Read that key, not `DEPENDABOT` alone, when deciding
whether the dependency layer needs work; the `missing_dependency_automation`
warning is raised only when neither tool is configured.

`CODEQL_AVAILABLE` (`yes`/`no`/`unknown`) says whether CodeQL can run here at all
and gates the severity of a missing SAST layer: `yes` → WARN `missing_sast`,
`no` → INFO `sast_unavailable`, `unknown` → provisional WARN. The full key list,
the availability table with every `CODEQL_AVAILABILITY_REASON` value, and the
probe's opt-out/timeout env vars are in
[references/detection-output.md](references/detection-output.md) — read it when
interpreting an unexpected key or reason.

`GITLEAKS_RULES` is the secret-detection verdict, not `GITLEAKS_CONFIG`: `none`
means `.gitleaks.toml` exists but loads zero rules (`inert_secret_detection`), so
every gitleaks scan reading it reports no leaks.


### Step 3: Generate compliance report

Print a formatted compliance report showing status for each security component across dependency auditing, SAST scanning, secret detection, and security policies.

If `--check-only` is set, stop here.

For the compliance report format, see .


### Step 4: Configure dependency automation (if --fix or user confirms)

**First, check the incumbent.** If `DEPENDENCY_AUTOMATION=true`, a dependency
bot already runs here — leave it alone and skip to the audit-script and
dependency-review items below. Renovate and Dependabot both open update PRs and
both rewrite lockfiles, so adding the second one makes them race each other on
every update; never configure Dependabot on a repo where `RENOVATE=true` (or the
reverse). Only when `DEPENDENCY_AUTOMATION=false` do you pick one and install it.

Based on detected language:

**JavaScript/TypeScript (npm/bun):**
1. Add audit scripts to `package.json`
2. If no bot is configured yet, create one — Dependabot config `.github/dependabot.yml`, or a Renovate config (`renovate.json`)
3. Create dependency review workflow `.github/workflows/dependency-review.yml`

**Python (pip-audit):**
1. Install pip-audit: `uv add --group dev pip-audit`
2. Create audit script

**Rust (cargo-audit):**
1. Install cargo-audit: `cargo install cargo-audit --locked`
2. Configure in `.cargo/audit.toml`

For complete configuration templates, see .


### Step 5: Configure SAST scanning (if --fix or user confirms)

**First, check that CodeQL can run here.** If `CODEQL_AVAILABLE=no`, do not write
a CodeQL workflow and do not offer to — with code security off, every
`github/codeql-action/*` step fails with HTTP 403, so its only fix is deletion.
Report the layer as unavailable (quoting `CODEQL_AVAILABILITY_REASON`) and give
both routes: enabling code scanning in the repository's security settings, which
works only where the plan covers it, or SARIF-free coverage — a standalone Trivy
or Semgrep scan writing to the job log or a PR comment rather than the security
tab, plus Bandit below.

Otherwise:

1. Create CodeQL workflow `.github/workflows/codeql.yml` with detected languages
2. For Python projects, install and configure Bandit
3. Run Bandit: `uv run bandit -c pyproject.toml -r src/ -f json -o bandit-report.json` (exit 1 means it found issues)

For CodeQL workflow and Bandit configuration templates, see .


### Step 6: Configure secret detection (if --fix or user confirms)

1. Install gitleaks: `brew install gitleaks` (or `go install github.com/zricethezav/gitleaks/v8@latest`: the module kept its old path, and the `gitleaks/gitleaks` one fails)
2. Create `.gitleaks.toml` that starts with `[extend] useDefault = true`, then add project-specific allowlists. On `GITLEAKS_RULES=none`, add that block to the existing file
3. Run initial scan: `gitleaks git .`
4. Add pre-commit hook to `.pre-commit-config.yaml`
5. Optionally configure TruffleHog workflow for CI

For gitleaks, TruffleHog, and CI workflow configuration templates, see .


### Step 7: Create security policy

Create `SECURITY.md` from the template (supported-versions table, vulnerability
reporting process, report contents, best practices, automated-tools list) in
.


### Step 8: Configure CI/CD integration

Create the security workflow `.github/workflows/security.yml` with a job for each scan that has no workflow of its own from Steps 5 and 6:
- Dependency audit
- Secret scanning (TruffleHog)
- SAST scan (CodeQL)

Schedule weekly scans in addition to push/PR triggers.

For the CI security workflow template, see .


### Step 9: Update standards tracking

Update `.project-standards.yaml` with the `security` component keys. For the
exact block, see .


### Step 10: Report configuration results

Print a summary of all changes made across dependency automation, SAST scanning, secret detection, security policy, and CI/CD integration. Include next steps for reviewing dependency-update PRs (Renovate or Dependabot, whichever this repo runs), CodeQL findings, and enabling private vulnerability reporting.

For the results report format, see .


## Error Handling

- **No package manager detected**: Skip dependency auditing
- **GitHub Actions not available**: Warn about CI limitations
- **Secrets found in history**: Provide remediation guide
- **CodeQL unsupported language**: Skip SAST for that language
- **`CODEQL_AVAILABLE=no`**: Code security is off for this repo — report SAST as unavailable and offer both the settings toggle and a SARIF-free scanner; never write a CodeQL workflow that would 403


# configure-security Reference


## Standards Tracking (`.project-standards.yaml`)

Record the configured security components so `/configure:status` and
`/configure:all` can track coverage:

```yaml
components:
  security: "2025.1"
  security_dependency_audit: true
  security_sast: true
  security_secret_detection: true
  security_policy: true
  # Record whichever dependency-update bot the repo actually runs. Renovate and
  # Dependabot are alternatives, never both (#2495) — set one, not the pair.
  security_dependabot: true    # or: security_renovate: true
```


## Compliance Report Format

```
Security Scanning Compliance Report
====================================
Project: [name]
Languages: [TypeScript, Python]

Dependency Automation:
  Update bot              Renovate                   [RENOVATE | DEPENDABOT | NONE]
  npm audit               configured                 [CONFIGURED | MISSING]
  Dependency review       .github/workflows/         [CONFIGURED | MISSING]
  Audit scripts           package.json               [CONFIGURED | MISSING]
  Auto-merge              configured                 [OPTIONAL | MISSING]

SAST Scanning:
  CodeQL workflow         .github/workflows/         [CONFIGURED | MISSING]
  CodeQL languages        javascript, python         [CONFIGURED | INCOMPLETE]
  Semgrep                 configured                 [OPTIONAL | MISSING]
  Bandit (Python)         configured                 [CONFIGURED | MISSING]

Secret Detection:
  Gitleaks                .gitleaks.toml             [CONFIGURED | INERT | MISSING]
  Pre-commit hook         .pre-commit-config.yaml    [CONFIGURED | MISSING]
  TruffleHog              .github/workflows/         [OPTIONAL | MISSING]
  Git history scanned     clean                      [CLEAN | SECRETS FOUND]

Security Policies:
  SECURITY.md             exists                     [EXISTS | MISSING]
  Security advisories     enabled                    [ENABLED | DISABLED]
  Private vulnerability   enabled                    [ENABLED | DISABLED]

Overall: [X issues found]

Recommendations:
  - Enable a dependency-update bot (Renovate or Dependabot) — omit this line when one already runs
  - Add CodeQL workflow for SAST scanning
  - Scan git history for leaked secrets
  - Create SECURITY.md for responsible disclosure
```


## Dependency Automation Templates

> **Apply the update-bot template only when the repo has neither bot** — i.e.
> when the detection script reports `DEPENDENCY_AUTOMATION=false`. Renovate and
> Dependabot both open update PRs and both rewrite lockfiles, so installing the
> second one on top of an incumbent makes them race each other (#2495). When
> `RENOVATE=true`, configure the audit scripts and dependency-review workflow
> below and leave the update bot as it is.


### npm Audit Scripts (package.json)

```json
{
  "scripts": {
    "audit": "npm audit --audit-level=moderate",
    "audit:fix": "npm audit fix",
    "audit:production": "npm audit --omit=dev --audit-level=moderate"
  }
}
```

In a bun project use `bun audit --audit-level=moderate` and `bun audit --prod`:
`npm audit` needs a `package-lock.json`.


### Dependabot Config (`.github/dependabot.yml`)

Use this **only** when the repo runs no update bot yet. A repo already on
Renovate needs no change here.

```yaml
version: 2
updates:
  - package-ecosystem: "npm"  # "bun" for bun.lock, "uv" for uv.lock, "cargo", "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    labels:
      - "dependencies"
      - "automated"
    ignore:
      # Ignore major version updates for now
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]
    groups:
      # Group patch updates together
      patch:
        patterns:
          - "*"
        update-types:
          - "patch"
      # Group minor updates together
      minor:
        patterns:
          - "*"
        update-types:
          - "minor"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    labels:
      - "dependencies"
      - "github-actions"
```


### Dependency Review Workflow (`.github/workflows/dependency-review.yml`)

```yaml
name: Dependency Review
on: [pull_request]

permissions:
  contents: read

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7.0.1

      - name: Dependency Review
        uses: actions/dependency-review-action@v5
        with:
          fail-on-severity: moderate
          allow-licenses: MIT, Apache-2.0, BSD-3-Clause, ISC
```

The action needs the dependency graph, and on a private repository GitHub code
security; without them the job fails. `allow-licenses` fails a pull request that
adds a dependency under any other license, so fill it from the licenses the
project already uses, or drop the line.


### Python pip-audit

Install: `uv add --group dev pip-audit`

Audit script (`scripts/audit-dependencies.sh`):
```bash
#!/bin/bash
set -euo pipefail
uv run pip-audit --desc
```

Leave out `--fix`: it upgrades packages in the virtual environment, not in
`uv.lock`, so the next sync brings the vulnerable version back. Upgrade with
`uv lock --upgrade-package <name>`.


### Rust cargo-audit

Install: `cargo install cargo-audit --locked`

Configuration (`.cargo/audit.toml`):
```toml
[advisories]
ignore = []  # advisory IDs, each with a comment saying why
informational_warnings = ["unmaintained", "unsound"]

[output]
deny = ["warnings"]
```

Every key is optional, and cargo-audit refuses a file with a key it does not
know. The advisory database location is `path` / `url` under `[database]`.


## SAST Templates


### CodeQL Workflow (`.github/workflows/codeql.yml`)

```yaml
name: CodeQL

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday

permissions:
  security-events: write
  contents: read
  actions: read

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript', 'python' ]  # Adjust for your languages
        # CodeQL supports: actions, c-cpp, csharp, go, java-kotlin, javascript-typescript, python, ruby, rust, swift

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7.0.1

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4.39.7
        with:
          languages: ${{ matrix.language }}
          queries: +security-extended,security-and-quality

      - name: Autobuild
        uses: github/codeql-action/autobuild@v4.39.7

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v4.39.7
        with:
          category: "/language:${{ matrix.language }}"
```


### Python Bandit Configuration

Install: `uv add --group dev bandit`

Configuration (`pyproject.toml`):
```toml
[tool.bandit]
exclude_dirs = ["tests", ".venv", "migrations"]
skips = ["B101"]  # assert_used
```

Run: `uv run bandit -c pyproject.toml -r src/ -f json -o bandit-report.json`

Bandit reads no config file unless `-c` names it (the `[tool.bandit]` table in
`pyproject.toml` included), and it exits 1 when it finds an issue. Every built-in
test runs by default, so list only `skips`; a `tests` list would have to be
extended for each new check. In a pre-commit hook, pass the same
`-c pyproject.toml` in `args`.


## Secret Detection Templates


### Gitleaks Pre-commit Hook

Add to `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```


### TruffleHog Workflow (`.github/workflows/trufflehog.yml`)

```yaml
name: TruffleHog

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7.0.1
        with:
          fetch-depth: 0  # Full history for scanning

      # No base/head: the action picks the range from the event. With base set to
      # the default branch, a push to that branch fails with "BASE and HEAD
      # commits are the same".
      - name: TruffleHog OSS
        uses: trufflesecurity/trufflehog@v3.101.0
        with:
          extra_args: --results=verified
```


### Gitleaks Configuration (`.gitleaks.toml`)

Keep the `[extend]` block. Without it, or a `[[rules]]` table, gitleaks loads zero
rules and reports no leaks on every scan; the detection script reports that as
`GITLEAKS_RULES=none` (INERT in the compliance report).

```toml
title = "Gitleaks Configuration"

[extend]
useDefault = true

[allowlist]
description = "Allowlist for false positives"
paths = [
    '''test/fixtures/.*''',
    '''.*\.test\.(ts|js)$'''
]

regexes = [
    '''example\.com''',
    '''localhost''',
]
```


### Gitleaks Workflow (`.github/workflows/gitleaks.yml`)

```yaml
name: Gitleaks

on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          fetch-depth: 0

      - name: Gitleaks
        uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}  # required for organization repos
```


## SECURITY.md Template

```markdown

# Security Policy


## Supported Versions

We actively support the following versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | :white_check_mark: |
| < 1.0   | :x:                |


## Reporting a Vulnerability

We take the security of our project seriously. If you believe you've found a security vulnerability, please report it to us as described below.

**Please do not report security vulnerabilities through public GitHub issues.**


### Reporting Process

1. **Email**: Send details to security@example.com
2. **Expected Response**: Within 48 hours
3. **Disclosure**: Coordinated disclosure after fix


### Information to Include

- Type of vulnerability
- Full paths of source file(s) affected
- Location of affected source code (tag/branch/commit)
- Step-by-step instructions to reproduce
- Proof-of-concept or exploit code (if possible)
- Impact of the vulnerability


### What to Expect

- Confirmation of receipt within 48 hours
- Regular updates on progress
- Credit in security advisory (if desired)
- Coordinated disclosure timeline


## Security Best Practices


### For Users

- Keep dependencies up to date
- Use secrets management (never commit secrets)
- Enable 2FA on accounts
- Review security advisories


### For Contributors

- Run `npm audit` before submitting PRs
- Never commit secrets or credentials
- Use environment variables for configuration
- Follow secure coding guidelines


## Automated Security

This project uses:

- **Renovate** *or* **Dependabot**: Automated dependency updates (name the one this repo runs)
- **CodeQL**: Static application security testing
- **Gitleaks**: Pre-commit secret scanning
- **TruffleHog**: Git history secret scanning


## Security Advisories

Security advisories are published through:
- GitHub Security Advisories
- Project release notes
- Security mailing list (if applicable)


## Contact

- **Security Email**: security@example.com
- **Encryption Key**: [Link to PGP key if applicable]
```


## CI Security Workflow (`.github/workflows/security.yml`)

One workflow in place of the separate `codeql.yml` and `trufflehog.yml`. Leave out
each job whose standalone workflow exists, or the same scan runs twice.

```yaml
name: Security Scan

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday

permissions:
  contents: read
  security-events: write

jobs:
  dependency-audit:
    name: Dependency Audit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1

      - name: Setup Node
        uses: actions/setup-node@v7.2.0
        with:
          node-version: '26'

      - name: npm audit
        run: npm audit --audit-level=moderate
        continue-on-error: true

  secret-scan:
    name: Secret Scanning
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          fetch-depth: 0

      - name: TruffleHog
        uses: trufflesecurity/trufflehog@v3.101.0
        with:
          extra_args: --results=verified

  sast-scan:
    name: SAST Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4.39.7
        with:
          languages: javascript, python

      - name: Autobuild
        uses: github/codeql-action/autobuild@v4.39.7

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v4.39.7
```


## Results Report Format

```
Security Scanning Configuration Complete
=========================================

Dependency Automation:
  npm audit scripts configured
  Update bot: Renovate (already configured — left unchanged)
  Dependency review workflow added
  Auto-grouping configured

SAST Scanning:
  CodeQL workflow added
  Languages: JavaScript, Python
  Queries: security-extended, security-and-quality
  Scheduled weekly scans

Secret Detection:
  Gitleaks configured with .gitleaks.toml
  Pre-commit hook configured
  TruffleHog workflow added
  Git history scanned: CLEAN

Security Policy:
  SECURITY.md created
  Reporting process documented
  Supported versions defined

CI/CD Integration:
  Security workflow configured
  All scans integrated

Next Steps:
  1. Review and approve dependency-update PRs (Renovate or Dependabot):
     GitHub > Pull Requests > Filter by "dependencies"

  2. Review CodeQL findings:
     GitHub > Security > Code scanning alerts

  3. Enable private vulnerability reporting:
     GitHub > Settings > Security > Private vulnerability reporting

  4. Set up security notifications:
     GitHub > Watch > Custom > Security alerts

  5. Run initial scans:
     git push  # Triggers workflows

Documentation: SECURITY.md
```

---

## github-actions-auth-security

# GitHub Actions Authentication and Security


## Authentication Methods


### Anthropic Direct API
```yaml
- uses: anthropics/claude-code-action@v1.0.298
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

**Setup**:
1. Generate API key from Anthropic Console
2. Add to repository: Settings → Secrets → New repository secret
3. Name: `ANTHROPIC_API_KEY`
4. Value: `sk-ant-api03-...`

A Claude subscription token goes into `claude_code_oauth_token`, not
`anthropic_api_key`. To hold no static key at all, use the action's workload
identity inputs (`anthropic_federation_rule_id`, `anthropic_organization_id`)
with `id-token: write`, and leave `anthropic_api_key` unset.

For every method, the job also needs `id-token: write` unless it passes its own
`github_token`: the action exchanges an OIDC token for its GitHub App token.


### AWS Bedrock
```yaml
permissions:
  contents: write
  pull-requests: write
  id-token: write          # OIDC to AWS

steps:
  - uses: actions/checkout@v5.1.0
  - uses: aws-actions/configure-aws-credentials@v4.3.1
    with:
      role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
      aws-region: us-west-2          # exported as AWS_REGION for later steps

  - uses: anthropics/claude-code-action@v1.0.298
    with:
      use_bedrock: "true"
      claude_args: --model us.anthropic.claude-sonnet-4-6
```

The provider is chosen by the `use_bedrock` input; there is no region flag in
`claude_args`. The model is an inference-profile id with its region prefix.

**Setup**:
1. Add GitHub's OIDC provider (`token.actions.githubusercontent.com`) to AWS IAM
2. Create an IAM role that trusts it, limited to your repository in the `sub` condition
3. Attach the policy under **Required IAM Permissions** and add the role ARN as `AWS_ROLE_TO_ASSUME`
4. Submit the Anthropic use-case form once per account if Bedrock asks for it

**Required IAM Permissions**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowModelAndInferenceProfileAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:ListInferenceProfiles",
        "bedrock:GetInferenceProfile"
      ],
      "Resource": [
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*",
        "arn:aws:bedrock:*:*:foundation-model/*"
      ]
    },
    {
      "Sid": "AllowMarketplaceSubscription",
      "Effect": "Allow",
      "Action": ["aws-marketplace:ViewSubscriptions", "aws-marketplace:Subscribe"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {"aws:CalledViaLast": "bedrock.amazonaws.com"}
      }
    }
  ]
}
```


### Google Vertex AI
```yaml
permissions:
  contents: write
  pull-requests: write
  id-token: write          # OIDC to Google Cloud

steps:
  - uses: actions/checkout@v5.1.0    # before auth, which writes its credential file here
  - id: auth
    uses: google-github-actions/auth@v2.1.13
    with:
      workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
      service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

  - uses: anthropics/claude-code-action@v1.0.298
    with:
      use_vertex: "true"
      claude_args: --model claude-sonnet-5
    env:
      ANTHROPIC_VERTEX_PROJECT_ID: ${{ steps.auth.outputs.project_id }}
      CLOUD_ML_REGION: us-east5
```

Project and region are environment variables; there are no `--vertex-*` flags.

**Setup**:
1. Create a Workload Identity Pool and a GitHub provider limited to your repository
2. Create a service account with `roles/aiplatform.user` (the action itself needs
   only `aiplatform.endpoints.predict`) and let the pool impersonate it
3. Enable the Claude models in Model Garden
4. Add `GCP_WORKLOAD_IDENTITY_PROVIDER` and `GCP_SERVICE_ACCOUNT` as secrets

A downloaded JSON key (`credentials_json`) also works with the auth step, but it
is a long-lived secret that this setup avoids.


### Microsoft Foundry

Same shape: sign in with `azure/login`, then set `use_foundry: "true"` and the
`ANTHROPIC_FOUNDRY_RESOURCE` environment variable.


## Security Best Practices


### Critical Security Rules

**Security Requirements:**
- Use `${{ secrets.SECRET_NAME }}` for all credentials (keep credentials out of code)
- Implement minimal required permissions (scope to actual needs)
- Validate and sanitize all external inputs
- Enable commit signing where it is required: Claude's commits are unsigned unless `use_commit_signing: true` or `ssh_signing_key` is set
- Isolate secrets to their intended repositories

**Additional Best Practices:**
- Review generated code before merging
- Use OIDC for cloud provider authentication when possible
- Rotate secrets periodically


### Secrets Management

**Secure Configuration**:
```yaml

# WRONG - Never hardcode!
- uses: anthropics/claude-code-action@v1.0.298
  with:
    anthropic_api_key: "sk-ant-api03-..."  # gitleaks:allow


# CORRECT - Always use secrets
- uses: anthropics/claude-code-action@v1.0.298
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

**Secret Rotation**:
```bash

# 1. Generate a new key in the Anthropic Console

# 2. Update the repository secret (prompts for the value)
gh secret set ANTHROPIC_API_KEY


# 3. Test workflow with new key

# 4. Revoke old key
```

**Secret Scope**:
- Use repository secrets for single-repo access
- Use environment secrets for deployment-specific keys
- Use organization secrets for shared resources
- Mask secrets in logs: `echo "::add-mask::$SECRET"`


### Permission Scoping

**Always include an explicit `permissions:` block.** Without one, the
`GITHUB_TOKEN` inherits the repository's default scope. With one, anything
unlisted is `none`. Set a read-only default at the top level and escalate only
in the jobs that need write:

```yaml
permissions:
  contents: read           # Top-level read-only default

jobs:
  fix:
    permissions:
      contents: write       # Escalate only where the job needs it
      pull-requests: write
```

Also set the repository default `GITHUB_TOKEN` permission to read-only
(Settings → Actions → General → Workflow permissions) so a workflow that forgets
its block still starts from least privilege.

**Permission Requirements by Task**:

| Task | Required Permissions |
|------|---------------------|
| Code changes | `contents: write` |
| PR comments | `pull-requests: write` |
| Issue comments | `issues: write` |
| Claude App token exchange, cloud OIDC | `id-token: write` |
| Reading CI runs and logs | `actions: read`, plus `additional_permissions: \|` with `actions: read` when the session itself reads runs with gh |
| Read-only review | `contents: read` |


### Script Injection (Untrusted Workflow Input)

Distinct from *prompt* injection below. Any run-context value an external user
controls — issue/PR titles and bodies, comment bodies, branch and base ref
names, author and label names — is attacker-controlled. Interpolating it
directly into a `run:` script via `${{ … }}` hands shell execution to anyone who
can open a PR or comment.

```yaml

# WRONG — `a"; rm -rf / #` in the PR title runs as shell
- run: echo "Reviewing: ${{ github.event.pull_request.title }}"


# CORRECT — bind to an env var, reference the quoted shell variable (data, not code)
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: echo "Reviewing: $PR_TITLE"
```

For anything beyond a trivial echo, prefer a JavaScript action that receives the
context value as an argument over building a shell string.


### Prompt Injection Prevention

Asking the model to sanitize its own input, or filtering a comment for
`<script>` in `if:`, stops nothing. What limits an injected instruction is what
the session is able to do:

- **Narrow the tools.** `--permission-mode acceptEdits` with a short
  `--allowedTools` list. The default auto mode is a safety review, not a
  boundary, and an allow rule skips the review.
- **Narrow the token.** The fewer `permissions:` the job has, the less an
  injected instruction can use. Keep other secrets out of the job.
- **Narrow the text.** On a public repository, `include_comments_by_actor` lists
  whose comments reach Claude, and `exclude_comments_by_actor` drops noisy bots.
- **Tell it which text is data.** Say in the prompt that the issue, PR or diff is
  untrusted. This helps and is not a control.

The action already strips HTML comments and invisible characters from the issue
and PR text it adds to the prompt; text that Claude fetches itself is not
filtered.


### Access Control

**Repository Access**: the action checks that the account behind an issue, PR or
comment event has write access, and refuses bots that are not in `allowed_bots`,
so no `if:` is needed for safety. An `author_association` filter only saves the
runner minutes of a run that would be refused:

```yaml
if: |
  contains(github.event.comment.body, '@claude') &&
  contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'), github.event.comment.author_association)
```

`allowed_non_write_users` turns the check off for the users it names (and needs
the `github_token` input). Use it only in jobs with minimal permissions, such as
issue labelling.

**Branch Protection**:
- Require PR reviews before merging Claude changes
- Require status checks to pass
- Require signed commits (then set one of the action's signing inputs)
- Restrict push to protected branches
- Enable security scanning

**External Contributors**:

`pull_request_target` runs in the **base** repository context — it has access to
secrets and a write-capable token even for a PR from a fork. The hazard: if the
same job checks out and then **builds or executes** untrusted PR head code, that
code can exfiltrate the secrets. Keep secrets away from any step that touches PR
content, and never run untrusted build/test steps in a `pull_request_target` job.

The action skips fork PRs unless `allow_fork_prs: "true"`, and on PRs from
authors without write access it denies common commands that run repository code
(`restrict_untrusted_prs`, on by default). Neither covers a step you add
yourself. A complete template that reads the change through the API and never
checks out the head is in the claude-code-github-workflows skill, under
External Contributor Handling.


### Authentication Setup Commands

```bash

# Anthropic API
gh secret set ANTHROPIC_API_KEY


# AWS Bedrock
gh secret set AWS_ROLE_TO_ASSUME


# Google Vertex AI
gh secret set GCP_WORKLOAD_IDENTITY_PROVIDER
gh secret set GCP_SERVICE_ACCOUNT
```


### Security Validation

```bash

# Validate workflow syntax
actionlint .github/workflows/claude.yml


# Check for hardcoded secrets
gitleaks dir .


# Audit permissions (top level, then per job)
yq '.permissions, .jobs.*.permissions' .github/workflows/claude.yml


# Is a commit verified on GitHub? (a local git verify-commit needs the signer's key)
gh api "repos/{owner}/{repo}/commits/<sha>" --jq .commit.verification
```


### Required Secrets

| Authentication | Secrets | Other settings |
|----------------|---------|----------------|
| Anthropic API | `ANTHROPIC_API_KEY` | - |
| AWS Bedrock | `AWS_ROLE_TO_ASSUME` | `aws-region` on the credentials step |
| Vertex AI | `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT` | `CLOUD_ML_REGION`, `ANTHROPIC_VERTEX_PROJECT_ID` env |

For commit-signature verification, the full security checklist (including CODEOWNERS guidance), and per-provider troubleshooting, see .

For workflow design patterns, see the claude-code-github-workflows skill. For MCP server configuration, see the github-actions-mcp-config skill.


# GitHub Actions Authentication and Security - Reference

Commit-security verification, the full pre-deployment/monitoring/incident-response checklist, and per-provider troubleshooting for Claude Code GitHub Actions workflows.


## Commit Security

Commits Claude makes are unsigned by default, whatever `contents:` permission
the job has. Two inputs change that:

| Input | How it signs | Limit |
|-------|--------------|-------|
| `use_commit_signing: true` | Commits through the GitHub API, verified as the GitHub App | No rebase, cherry-pick or other git CLI history work |
| `ssh_signing_key: ${{ secrets.SSH_SIGNING_KEY }}` (with `bot_id`, `bot_name`) | `git` signs with an SSH key registered as a *signing* key on the account | You hold the key |

**Commit Verification**:
```bash

# What GitHub shows as "Verified"
gh api "repos/{owner}/{repo}/commits/<commit-sha>" --jq .commit.verification


# Signature status and author of recent commits (G good, N none, E cannot check: key missing)
git log -5 --format='%h %G? %an <%ae>'
```


## Security Checklist


### Pre-Deployment
- [ ] All credentials use GitHub secrets
- [ ] Explicit `permissions:` block, read-only default + per-job escalation
- [ ] Repo default `GITHUB_TOKEN` permission set to read-only
- [ ] Untrusted run-context values pass through an `env:` var (no `${{ … }}` in `run:`)
- [ ] Third-party actions SHA-pinned (and kept current by Renovate or Dependabot)
- [ ] `/.github/workflows/` listed in `.github/CODEOWNERS` (ownership + auto-requested review; see [§ CODEOWNERS: ownership vs. enforcement](#codeowners-ownership-vs-enforcement) before making it a merge gate)
- [ ] Actions blocked from creating/approving PRs unless a workflow needs it
- [ ] Input validation implemented
- [ ] Branch protection rules enabled
- [ ] Security scanning enabled

#### CODEOWNERS: ownership vs. enforcement

`.github/CODEOWNERS` alone names an owner per path and makes GitHub
auto-request their review — pure upside, enable it anywhere. Turning it into a
merge **gate** is a separate branch-protection setting, "Require review from
Code Owners", and that one needs a look at who the owners are first.

**GitHub does not count a PR author's own approval toward the code-owner
requirement.** So on a repo where the listed owner is also the author of nearly
every PR touching those paths — a solo maintainer, or a path only one
team member ever edits — enabling it means each of those PRs needs a second
reviewer who does not exist, or an admin bypass on every merge. The setting
stops being a review aid and becomes a merge block.

Enable it when the owner list contains someone other than the usual author (a
second maintainer, or a bot account that can approve); leave it off when it does
not, and record that as a decision rather than an oversight. Either way the
CODEOWNERS file keeps earning its place.


### Monitoring
- [ ] Workflow logs reviewed regularly
- [ ] Unusual activity monitored
- [ ] API usage tracked
- [ ] Failed authentication attempts logged
- [ ] Commit signatures verified


### Incident Response
- [ ] Secret rotation procedure documented
- [ ] Access revocation process defined
- [ ] Audit trail maintained
- [ ] Security contact established
- [ ] Recovery plan documented


## Troubleshooting


### Authentication Failures
```bash

# Verify secret exists (names only)
gh secret list


# Test API key locally

# Any current model ID works here; a retired ID returns not_found_error and

# looks like a bad key, which returns authentication_error
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-5-5","max_tokens":10,"messages":[{"role":"user","content":"test"}]}'
```


### Permission Denied Errors
```yaml

# Ensure proper permissions
permissions:
  contents: write       # For code changes
  pull-requests: write  # For PR operations
  issues: write         # For issue operations
  actions: read         # For CI/CD access


# Check branch protection rules

# Settings → Branches → Branch protection rules


# Verify GitHub App installation

# Settings → GitHub Apps → Claude
```


### AWS Bedrock Issues
```bash

# Verify IAM role
aws sts get-caller-identity


# Which inference-profile ids exist in the region
aws bedrock list-inference-profiles --region us-west-2 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'anthropic')].inferenceProfileId"
```

"Not authorized to perform sts:AssumeRoleWithWebIdentity" means the role's trust
policy does not match the token: compare its `sub` condition with the
repository, branch or environment the job runs in, and check `id-token: write`.


### Vertex AI Issues
```bash

# Which account is active
gcloud auth list


# Roles granted to the service account
gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten='bindings[].members' \
  --filter="bindings.members:serviceAccount:$SERVICE_ACCOUNT" \
  --format='value(bindings.role)'
```

A 404 for a model usually means it is not enabled in Model Garden, or not
offered in `CLOUD_ML_REGION`.
