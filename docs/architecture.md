# Architecture

```
git-repo-agent/
├── src/git_repo_agent/
│   ├── main.py                # CLI entry point (Typer)
│   ├── orchestrator.py        # Core agent orchestration (onboard / maintain / diagnose)
│   ├── blueprint_driver.py    # Blueprint state machine (ADR-006)
│   ├── intent.py              # `new`: idea → NewProjectSpec via Claude SDK (ADR-007)
│   ├── creator.py             # `new`: local genesis (git init, templates, initial commit)
│   ├── plugin_enroller.py     # `new`: marketplace + enabledPlugins in .claude/settings.json
│   ├── templates/             # Per-language seed files (README, .gitignore, PRD)
│   ├── agents/
│   │   ├── configure.py       # Project standards (haiku)
│   │   ├── diagnose.py        # Pipeline diagnostics (sonnet)
│   │   ├── docs.py            # Documentation health (haiku)
│   │   ├── quality.py         # Code quality analysis (opus)
│   │   ├── security.py        # Security audit (opus)
│   │   └── test_runner.py     # Test execution (haiku)
│   ├── tools/
│   │   ├── repo_analyzer.py   # repo_analyze MCP tool
│   │   ├── health_check.py    # health_score MCP tool
│   │   ├── pipeline_collector.py # Pipeline diagnostics collector
│   │   └── report.py          # report_generate MCP tool
│   ├── hooks/
│   │   └── safety.py          # Destructive command prevention
│   └── prompts/
│       ├── orchestrator.md    # Orchestrator system prompt
│       ├── onboard.md         # Onboard workflow
│       ├── maintain.md        # Maintain workflow
│       ├── diagnose.md        # Diagnose subagent prompt
│       ├── diagnose_workflow.md # Diagnose workflow
│       ├── health.md          # Health command reference
│       ├── configure.md       # Configure subagent prompt
│       ├── docs.md            # Docs subagent prompt
│       ├── quality.md         # Quality subagent prompt
│       ├── security.md        # Security subagent prompt
│       ├── test_runner.md     # Test runner subagent prompt
│       └── compiler.py        # Runtime skill compilation
├── scripts/
│   └── compile_prompts.py     # Debug/inspection CLI for compiled prompts
└── pyproject.toml
```

## Subagents

| Agent           | Model  | Skills | Purpose                                                                    |
| --------------- | ------ | ------ | -------------------------------------------------------------------------- |
| **configure**   | haiku  | 9      | Set up linting, formatting, testing, pre-commit, CI/CD, coverage, release-please, containers, Sentry |
| **diagnose**    | sonnet | 3      | Correlate pipeline failures using kubectl debugging, GitHub Actions inspection, systematic diagnostics |
| **docs**        | haiku  | 5      | Check and improve README, CLAUDE.md, blueprint docs, doc quality analysis  |
| **quality**     | opus   | 6      | Review code for complexity, duplication, anti-patterns, silent degradation, lint compliance |
| **security**    | opus   | 3      | Scan for exposed secrets, dependency CVEs, insecure configurations, GitHub Actions auth |
| **test_runner** | haiku  | 5      | Detect test framework, execute tests, analyze failures, assess test quality |

## Blueprint Driver

The blueprint lifecycle runs as a deterministic Python state machine
(`blueprint_driver.py`), not a subagent. Each phase loads exactly one
compiled skill into its own `ClaudeSDKClient` session. See ADR-006 for
rationale.

CLI surface (`git-repo-agent blueprint <subcommand>`):

| Subcommand | Phases | Purpose |
|---|---|---|
| `status` | `blueprint-status` → `feature-tracker-status` | Report version, docs, tracker stats |
| `upgrade` | `blueprint-upgrade` → `sync-ids` → `adr-validate` | Migrate to latest format |
| `sync` | `blueprint-sync` | Detect stale generated content |
| `scan` | `workspace-scan` → `feature-tracker-sync` → `feature-tracker-status` | Refresh monorepo rollups |
| `adr-list` | `blueprint-adr-list` | List ADRs as markdown table |
| `derive-plans` | `blueprint-derive-plans` | Derive PRDs/ADRs/PRPs from git (disabled for the claude-plugins repo itself — see [claude-plugins `CLAUDE.md`](https://github.com/laurigates/claude-plugins/blob/main/CLAUDE.md) "Blueprint constrained dogfooding") |
| `generate-rules` | `blueprint-generate-rules` | Auto-generate project rules |
| `promote <target>` | `blueprint-promote` | Preserve custom edits |
| `prp-create <feature>` | `blueprint-prp-create` | Create a PRP for a feature |
| `prp-execute <prp-name>` | `blueprint-prp-execute` | Execute PRP with TDD gates |
| `work-order [--from-issue N]` | `blueprint-work-order` | Create isolated work order |

The `onboard` command also runs a 9-phase onboarding sequence before the
LLM orchestrator takes over.

## MCP Tools

| Tool                | Description                                                                    |
| ------------------- | ------------------------------------------------------------------------------ |
| **repo_analyze**    | Detect language, framework, package manager, test/lint/format tools, CI system |
| **health_score**    | Score 5 categories (docs, tests, security, quality, ci) each 0–20, total 0–100 |
| **report_generate** | Format health findings as markdown, JSON, or terminal output                   |

## Safety Hooks

The safety module prevents destructive commands during agent execution:

- Blocks `git push --force`, `git reset --hard`, `rm -rf`
- Prevents modification of `.env` files and credentials
- Enforces read-only `kubectl` and `argocd` operations (allowlist approach)
- Logs blocked commands for review

## Skill Compilation Pipeline

Subagents receive domain knowledge compiled from plugin skills:

```bash
# Generate compiled skill prompts
python scripts/compile_prompts.py

# Verify output is up-to-date
python scripts/compile_prompts.py --check
```

The compiler strips Claude Code metadata (frontmatter, `allowed-tools`, `AskUserQuestion` references) and keeps domain knowledge sections, producing self-contained prompt fragments for each subagent.

The compiler operates in two modes (see [ADR-009](adr/009-standalone-install-prompt-fallback.md)):

- **Monorepo (dev) mode**: live-compiles from sibling `*-plugin/skills/*/SKILL.md` sources.
- **Standalone (installed) mode**: when sibling plugin sources are absent (e.g. after `uv tool install`), reads pre-compiled artifacts from `src/git_repo_agent/prompts/generated/`. Run `scripts/compile_prompts.py` after editing any upstream skill to keep the standalone artifacts in sync.
