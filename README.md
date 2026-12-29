# git-repo-agent

Claude Agent SDK application for repository creation, onboarding, and maintenance.

## Overview

git-repo-agent covers the full repository lifecycle:

- **Create** — `git-repo-agent new "<idea>"` parses the idea via Claude, scaffolds the repo, enrols the `laurigates/claude-plugins` marketplace, runs `blueprint-init`, and pushes to GitHub — all in one command. See [ADR-007](docs/adr/007-new-command-orchestrator.md).
- **Onboard** — `git-repo-agent onboard <existing-repo>` analyses an existing repository's technology stack, initialises blueprint methodology structure, and configures project standards.
- **Maintain** — `git-repo-agent maintain` runs quality, security, and documentation audits and optionally applies auto-fixes on a PR branch.
- **Diagnose** — `git-repo-agent diagnose` correlates pipeline failures from CI, Kubernetes, and ArgoCD into a single GitHub issue.

## Installation

```bash
# Run without installing
uvx --from git+https://github.com/laurigates/git-repo-agent git-repo-agent --help

# Install as a global tool
uv tool install git+https://github.com/laurigates/git-repo-agent

# Or with pipx
pipx install git+https://github.com/laurigates/git-repo-agent
```

From a source checkout:

```bash
uv tool install .
```

> This package was extracted from
> [`laurigates/claude-plugins`](https://github.com/laurigates/claude-plugins)
> (issue #1017). The subagent domain-knowledge prompts under
> `src/git_repo_agent/prompts/generated/` are pre-compiled from that
> marketplace's plugin skills and shipped in the wheel, so a standalone
> install needs no `claude-plugins` checkout — see
> [ADR-009](docs/adr/009-standalone-install-prompt-fallback.md).

## Usage

### Create a New Repository

Go from idea to interactive-ready repo in one shell command:

```bash
git-repo-agent new "Telegram chat bot that replies to user messages"
```

This performs, in order:

1. **Intent parsing** — a single Claude SDK call reads the idea and infers
   the project name, language, and stack indicators.
2. **Local genesis** — `git init -b main`, seed README / `.gitignore` /
   initial PRD, plus `.claude/settings.json` that already enrols the
   `laurigates/claude-plugins` marketplace and enables stack-appropriate
   plugins.
3. **`blueprint-init`** — runs the blueprint initialisation phase so the
   repo has a blueprint layout on day one. Skip with `--skip-blueprint`.
4. **`gh repo create --push`** — publishes the repo. Skip with
   `--no-remote`.

By the time the command returns, `cd <repo> && claude` gives you a Claude
Code session with the right plugins already enabled. See
[ADR-007](docs/adr/007-new-command-orchestrator.md) for the design
rationale.

**Overrides for offline / scripted use:**

```bash
# Skip intent parsing entirely — provide everything explicitly
git-repo-agent new "..." --name "Telegram Bot" --language python \
  --stack-indicators github-actions

# Preview without touching disk or the network
git-repo-agent new "..." --dry-run

# Local-only (no GitHub repo)
git-repo-agent new "..." --no-remote
```

See `git-repo-agent new --help` for the full flag list. Use `onboard`
(below) on existing repositories — `new` is only for bringing a project
into existence.

### Onboard a Repository

```bash
# Full onboarding
git-repo-agent onboard /path/to/repo

# Preview only (no changes)
git-repo-agent onboard /path/to/repo --dry-run

# Skip specific steps
git-repo-agent onboard /path/to/repo --skip-ci --skip-blueprint

# Custom branch name
git-repo-agent onboard /path/to/repo --branch setup/init
```

### Maintain a Repository

```bash
# Report-only mode (no changes)
git-repo-agent maintain /path/to/repo --report-only

# Auto-fix safe issues
git-repo-agent maintain /path/to/repo --fix

# Focus on specific categories
git-repo-agent maintain /path/to/repo --focus docs,security
```

### Diagnose Pipeline Failures

Collect diagnostics from multiple GitOps sources, correlate errors, and optionally create a GitHub issue.

```bash
# Auto-detect available sources, display diagnostics
git-repo-agent diagnose /path/to/repo --dry-run

# Specify sources and Kubernetes namespace
git-repo-agent diagnose /path/to/repo --sources kubectl,argocd,actions --namespace production

# Create a GitHub issue with findings
git-repo-agent diagnose /path/to/repo --create-issue

# Target a specific ArgoCD application
git-repo-agent diagnose /path/to/repo --sources argocd --app my-app --namespace prod
```

**Diagnostic sources:**

| Source | CLI Required | Data Collected |
|--------|-------------|----------------|
| kubectl | `kubectl` | Pod status, restart counts, warning/error events |
| argocd | `argocd` | Sync status, health, conditions, deployment history |
| actions | `gh` | Workflow run failures, failed job/step details |
| packages | `gh` | Package versions, tagging consistency |
| sentry | Sentry MCP | Error events, stack traces (if MCP server configured) |
| chrome | Chrome DevTools MCP | Console errors, network failures (if MCP server configured) |

kubectl and argocd operations are **strictly read-only** — safety hooks block any mutating commands.

### Quick Health Check

Runs locally without LLM calls — direct Python scoring.

```bash
git-repo-agent health /path/to/repo
```

## Documentation

| Page | Covers |
|---|---|
| [Scheduled / Non-Interactive Runs](docs/scheduled-runs.md) | Flags, exit codes and a GitHub Actions example |
| [Architecture](docs/architecture.md) | Source layout, subagents, blueprint driver, MCP tools, safety hooks, prompt compilation |
| [Development and releases](docs/development.md) | Local setup, compiled prompts, releasing, implementation phases |

## Technology Stack Detection

The `repo_analyze` tool detects:

- Language (Python, TypeScript, JavaScript, Rust, Go, Java)
- Framework (React, Next.js, Django, FastAPI, Axum, etc.)
- Package manager (uv, npm, bun, cargo, etc.)
- Test framework (pytest, vitest, jest, cargo-test)
- Linter and formatter
- CI/CD system
- Blueprint and documentation status
