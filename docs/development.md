# Development and releases

## Development

```bash
# Install dev dependencies
uv sync

# Run CLI
uv run git-repo-agent --help

# Lint + test
just check

# Test with dry run
uv run git-repo-agent onboard /tmp/test-repo --dry-run

# Quick health check (no API calls)
uv run git-repo-agent health .
```

### Keeping the compiled prompts in sync

The pre-compiled subagent prompts under `src/git_repo_agent/prompts/generated/`
are derived from the plugin skills in
[`laurigates/claude-plugins`](https://github.com/laurigates/claude-plugins).
That repo runs a workflow that regenerates these artifacts and opens a PR here
whenever an upstream `SKILL.md` changes, so they stay current without a manual
step. To regenerate locally from a sibling `claude-plugins` checkout:

```bash
uv run python scripts/compile_prompts.py        # regenerate
uv run python scripts/compile_prompts.py --check # verify up to date (just check)
```

## Releasing

Releases publish to [PyPI](https://pypi.org/project/git-repo-agent/) via
[Trusted Publishing](https://docs.pypi.org/trusted-publishers/) (OIDC — no API
token stored). `.github/workflows/publish.yml` runs on a published GitHub
Release and builds + uploads the sdist and wheel.

**One-time PyPI setup** (owner action, before the first release): add a
*pending publisher* at
<https://pypi.org/manage/account/publishing/> with
project `git-repo-agent`, owner `laurigates`, repository `git-repo-agent`,
workflow `publish.yml`, and environment `pypi`.

To cut a release: bump `version` in `pyproject.toml`, tag, and create a GitHub
Release for the tag. (Automating this with release-please is a planned
follow-up once the release App credentials are provisioned for this repo.)

## Implementation Phases

| Phase   | Status  | Features                                                                                  |
| ------- | ------- | ----------------------------------------------------------------------------------------- |
| Phase 1 | Done    | CLI, orchestrator, repo_analyze, blueprint driver (ADR-006), onboard command              |
| Phase 2 | Done    | Configure/docs subagents, health_score, safety hooks, maintain command, skill compilation |
| Phase 3 | Done    | Quality/security/test-runner subagents, report_generate, health command                   |
| Phase 4 | In progress | Non-interactive / scheduled execution (ADR-005); watch mode and trend tracking planned |
| Phase 5 | Done    | Pipeline diagnostics (kubectl, ArgoCD, GitHub Actions, Sentry, Chrome DevTools)           |
| Phase 6 | Done    | `new` command: intent parsing, local genesis, plugin enrollment, `blueprint-init` (ADR-007) |
