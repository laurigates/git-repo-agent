# /blueprint:derive-plans

Retroactively generate Blueprint documentation (PRDs, ADRs, PRPs) from an existing established project by analyzing git history, codebase structure, and existing documentation.

**Use case**: Onboarding established projects into the Blueprint Development system when PRD/ADR/PRP documents don't exist but the project has implementation history.


## Execution

Execute this retroactive documentation generation workflow:


### Step 1: Verify prerequisites

Check the values in [Context](#context):

1. If "Git repository" is empty → Error: "This directory is not a git repository. Run from project root."
2. If "Total commits" is empty or 0 → Error: "Repository has no commit history"
3. If "Blueprint initialized" is empty → Ask user: "Blueprint not initialized. Initialize now (Recommended) or minimal import only?"
   - If "Initialize now" → Run `/blueprint:init` with the Skill tool, then continue with this step 1
   - If "Minimal import only" → Create minimal directory structure: `mkdir -p docs/prds docs/adrs docs/prps`


### Step 2: Determine analysis scope

Parse `$ARGUMENTS` for `--quick` or `--since`:

1. If `--quick` flag present → scope = last 50 commits (`-n 50`)
2. If `--since DATE` present → scope = commits from DATE to now (`--since=DATE`)
3. Otherwise → Present options to user:
   - Quick scan (last 50 commits)
   - Standard analysis (last 200 commits)
   - Full history analysis (all commits)
   - Custom date range

Use the selected scope for all subsequent git analysis: `{scope}` in a command stands for its `git log` arguments (`-n 50`, `-n 200`, `--since=DATE`), and is left out for the full history.


### Step 3: Analyze git history quality

For commits in scope, calculate:

1. Count total commits: `git log --oneline {scope} | wc -l`
2. Count conventional commits: `git log --format="%s" {scope} | grep -cE "^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([^)]*\))?!?:"` (prints `0` when none match)
3. Calculate percentage and assign quality score (see [REFERENCE.md](REFERENCE.md#git-quality-scoring))

Report: "Git history quality: {score}/10 ({percentage}% conventional commits)"


### Step 4: Extract features and architecture decisions

Using methods from [REFERENCE.md](REFERENCE.md#git-analysis-patterns):

1. Extract feature boundaries from conventional commit scopes
2. Identify architecture decisions (migrations, major dependencies, breaking changes)
3. Find issue references and future work items (TODOs, skipped tests)
4. Identify release boundaries from git tags

Collect findings in structured format for user confirmation.


### Step 5: Analyze codebase and existing documentation

1. Use Explore agent to analyze architecture: directory structure, components, frameworks, patterns, entry points, data layer, API layer, testing structure
2. Extract dependencies from manifest files (package.json, pyproject.toml, Cargo.toml, go.mod, etc.)
3. Read and extract from existing documentation: README.md, docs/, ARCHITECTURE.md, DESIGN.md, CONTRIBUTING.md
4. Detect future work: TODOs in code, open GitHub issues, skipped tests


### Step 6: Clarify project context with user

Ask for clarifications via `report to orchestrator`. For the full question templates
(problem statement, target users, project phase, stakeholder scale), see
[REFERENCE.md](REFERENCE.md#clarifying-questions).

1. **Project purpose** (if not clear from README): present the inferred description for confirmation, or report to the orchestrator to provide one
2. **Target users**: developers, end users, or both — steers the PRD's framing
3. **Project phase**: MVP / active development / maintenance / planning major changes — sets feature-vs-stability emphasis
4. **Stakeholders**: scale (solo / small team / larger org / OSS community) → drives the depth of the PRD's stakeholder matrix (see [REFERENCE.md](REFERENCE.md#prd-template))
5. **Feature confirmation**: present {N} features extracted from git for review/prioritization
6. **Architecture rationale**: for each identified decision, ask the main driver
7. **Generation confirmation**: show the summary below and ask if ready to generate

For the confirmation step, present:
- Git history quality: {score}/10
- Features identified: {N}
- Architecture decisions: {N}
- Future work items: {N}
- Proposed documents: PRD (with stakeholder matrix), {N} ADRs, {N} PRPs


### Step 7: Generate documents

Create directory structure: `mkdir -p docs/prds docs/adrs docs/prps`

For each document type, use templates and patterns from :

Every document starts with YAML frontmatter on line 1, as its template shows: a
file without it fails the schema check. Take PRD and PRP ids from
`bash "${CLAUDE_SKILL_DIR}/../../scripts/blueprint-next-id.sh" --kind PRD` (or
`PRP`), one call per document, after the previous one is written. An ADR takes
the next free `NNNN` in `docs/adrs/`.

1. **Generate PRD** as `docs/prds/project-overview.md`
   - Use sections and structure from REFERENCE.md
   - Include extracted features with priorities and sources
   - Mark sections with confidence scores

2. **Generate ADRs** as `docs/adrs/{NNNN}-{title}.md` (one per decision)
   - Start from the five-section template
     [templates/adr-template.md](../../templates/adr-template.md) (Context, Decision,
     Consequences, Options Considered, Related ADRs), filled as described in
     REFERENCE.md § ADR Template
   - Include git evidence (commit SHA, date, files changed)
   - Mark with confidence score
   - **Conflict & supersede check**: after writing the ADRs, load the
     `adr-relationships` skill (not a slash command) to detect same-domain conflicts and
     `/blueprint:adr-validate` to enforce bidirectional supersede consistency.
     Do not re-implement conflict scoring here — those skills own it.

3. **Create ADR index** at `docs/adrs/README.md`
   - `cp "${CLAUDE_SKILL_DIR}/../../templates/adr-readme.md" docs/adrs/README.md`
     when there is none; the index table comes from `/blueprint:adr-validate` Step 2c, which adds it between markers
   - Point new ADRs at blueprint-plugin's `templates/adr-template.md`
     (the five-section template), not MADR

4. **Generate PRPs** as `docs/prps/{feature}.md` (one per future work item)
   - Use PRP template from REFERENCE.md
   - Include source reference and confidence score
   - Suggest implementation based on codebase patterns


### Step 8: Update manifest

Update `docs/blueprint/manifest.json` as in [REFERENCE.md](REFERENCE.md#manifest-update-format): `updated_at` and the `structure` flags only. Counts go to the task registry in Step 9. Skip Steps 8 and 9's manifest writes for a minimal import, which has no manifest.


### Step 8.5: Offer GitHub issues for generated docs (optional)

For the generated PRD (and optionally each PRP), prompt with `report to orchestrator`
whether to open a tracking GitHub issue. See
[REFERENCE.md](REFERENCE.md#github-issue-tracking) for the prompt template and
the `gh issue create` command. When the user accepts:

1. Create the issue with title `[{PRD-NNN}] {Project Name}`.
2. Add the issue number to the doc's `github-issues` frontmatter.
3. Register it: `bash "${CLAUDE_SKILL_DIR}/../../scripts/blueprint-autorun.sh" --registry-reconcile` derives the manifest `id_registry` from frontmatter, so never edit it by hand.

Skip silently when no `gh` remote is configured or the user declines.


### Step 9: Update task registry and report

1. Run the `jq` update in [REFERENCE.md](REFERENCE.md#task-registry-update) on `docs/blueprint/manifest.json`.

2. Create summary report: [REFERENCE.md](REFERENCE.md#summary-report-format).

3. Prompt user for next action: [REFERENCE.md](REFERENCE.md#next-action-prompt).


# blueprint-derive-plans REFERENCE

Reference material for git analysis patterns, document templates, and detailed implementation guidance.


## Git Analysis Patterns


### Git Quality Scoring

Determine quality score based on conventional commit percentage:

| Conventional % | Score | Quality |
|---|---|---|
| 80%+ | 9-10 | Excellent |
| 50-79% | 6-8 | Good |
| 20-49% | 4-5 | Fair |
| <20% | 1-3 | Poor (graceful degradation) |


### Commit Scope Extraction

```bash

# Extract feature boundaries from conventional commit scopes
git log --format="%s" {scope} | sed -nE 's/^[a-z]+\(([^)]+)\)!?:.*/\1/p' | \
  sort | uniq -c | sort -rn | head -20
```

For each scope with 3+ commits, record:
- Feature name (scope value)
- Commit count
- Date range (first to last commit)
- Commit types distribution (feat/fix/refactor)


### Architecture Decision Detection

```bash

# Technology migrations
git log --oneline --format="%s" {scope} | \
  grep -iE "(migrate|switch|replace|upgrade|adopt|move from|move to)" | head -20


# Major dependency changes
git log --oneline --format="%s" {scope} | \
  grep -iE "(add|install|introduce|integrate|remove|drop) .*(library|framework|package|dependency|database|orm)" | head -20


# Breaking changes
git log --oneline --format="%s" {scope} | grep -E "^[a-z]+(\([^)]+\))?!:" | head -20
git log --format="%B" {scope} | grep -iB5 "BREAKING CHANGE:" | head -30
```

For each identified decision, record:
- What changed (from commit message)
- When (commit date)
- Commit SHA (for reference)
- Confidence: High if explicit, Medium if inferred


### Issue References

```bash

# Find issue references
git log --oneline --format="%s %b" {scope} | \
  grep -oE "(Fixes|Closes|Resolves|Refs|Related to) #[0-9]+" | \
  sort | uniq -c | sort -rn | head -30
```

Map issues to features where possible.


### Release Boundary Detection

```bash

# Find release tags and commits between them
git tag -l | grep -E "^v?[0-9]+\.[0-9]+" | head -20


# Get commits between two releases
git log --oneline {tag1}..{tag2} | head -10
```


## Document Templates


### PRD Template

The frontmatter passes `schemas/prd.schema.json`, whose status enum is `Draft`,
`Proposed`, `Active`, `Completed`, `Deprecated`. `Active` suits a PRD for
features that already ship.

```markdown
---
id: PRD-{NNN}
title: "{Project Name}"
status: Active
created: {YYYY-MM-DD}
modified: {YYYY-MM-DD}
relates-to: []
github-issues: []
---


# {Project Name} - Product Requirements Document

Retroactive: generated from history.

**Version**: {latest_tag or "1.0"}
**Import Confidence**: {overall_score}/10


## Executive Summary


### Problem Statement
{Extracted from README or user input}
<!-- confidence: {score}/10 - {source} -->


### Proposed Solution
{Project description from README/analysis}
<!-- confidence: {score}/10 - {source} -->


### Business Impact
{Inferred or from user input}
<!-- confidence: {score}/10 - {source} -->


## Stakeholders & Personas

{From user input or marked as "Needs clarification"}


### Stakeholder Matrix

Depth scales with the stakeholder answer from Step 6 (solo → simplified;
larger org / OSS → full matrix):

| Role | Name / Team | Responsibility | Contact |
|------|-------------|----------------|---------|
| {Owner} | {name/team} | {what they decide} | {channel} |
| {Maintainer} | {name/team} | {what they own} | {channel} |
| {Consumer} | {name/team} | {how they use it} | {channel} |


### User Personas

#### Primary: {Persona from user input}
- **Description**: {description}
- **Needs**: {needs}
- **Goals**: {goals}


## Functional Requirements


### Core Features

| ID | Feature | Description | Priority | Source |
|----|---------|-------------|----------|--------|
| FR-001 | {feature} | {from commits/code} | {P0/P1/P2} | git: {scope}, {commit_count} commits |
| FR-002 | {feature} | {description} | {priority} | git: {scope} |


### Feature Details

#### FR-001: {Feature Name}
- **Commits**: {first_sha}..{last_sha} ({date_range})
- **Related issues**: {issue_refs}
- **Key files**: {main_files}


## Non-Functional Requirements


### Performance
{Inferred from dependencies or marked as "Needs input"}


### Security
{Inferred from auth-related code or marked as "Needs input"}


### Compatibility
{From package.json engines, tsconfig target, etc.}


## Technical Considerations


### Architecture
{From Explore agent analysis}


### Tech Stack
{From dependency analysis}
- Language: {language}
- Framework: {framework}
- Testing: {test_framework}
- Database: {database if detected}


### Dependencies
{Key dependencies from manifest}


## Success Metrics

| Metric | Baseline | Target | Measurement |
|--------|----------|--------|-------------|
| {metric} | {current} | {target} | {how} |

<!-- Most metrics need user input for established projects -->


## Scope


### In Scope
{Inferred from implemented features}


### Out of Scope
{Marked as "Needs user input"}


## Timeline & Phases


### Current Phase: {Inferred from git activity}


### History
| Phase | Focus | Dates | Status |
|-------|-------|-------|--------|
| Initial Development | Core features | {first_commit} - {tag_v1} | Complete |
| {Phase 2} | {inferred} | {dates} | {status} |

---


## Import Metadata

**Generated by**: /blueprint:derive-plans
**Analysis date**: {date}
**Commits analyzed**: {count}
**Date range**: {first_commit_date} to {last_commit_date}
**Git quality score**: {score}/10


### Confidence Summary
| Section | Confidence | Notes |
|---------|------------|-------|
| Executive Summary | {score}/10 | {notes} |
| Features | {score}/10 | {notes} |
| Technical | {score}/10 | {notes} |
| Non-Functional | {score}/10 | {notes} |


### Sections Needing Review
- {list sections with low confidence}
```


### ADR Template

Start every generated ADR from blueprint-plugin's five-section template,
[templates/adr-template.md](../../templates/adr-template.md): Context, Decision,
Consequences, Options Considered, Related ADRs. Its frontmatter passes
`schemas/adr.schema.json`, which requires the first three sections and leaves
the last two optional (ADR-0023). The template is what gives a new ADR the
optional pair; no validator checks for them. A retroactive ADR fills it like
this (`status: Accepted`, because the schema's status enum has no
"Retroactive" value):

```markdown
---
id: ADR-{number}
status: Accepted
created: {commit_date}
modified: {today}
domain: {domain}
---


# ADR-{number}: {Decision Title}

Retroactive: identified from git history. **Confidence**: {score}/10


## Decision

"{Current choice}" because {user-provided rationale or "rationale needs documentation"}.


## Consequences


### Positive

- {inferred benefit from implementation}


### Negative

- {known tradeoff or limitation, if any}


## Options Considered

1. **{Current choice}** - The implemented solution
2. **{Alternative 1}** - Common alternative for this type of decision (inferred)
3. **{Alternative 2}** - Another common alternative (inferred)


## Related ADRs

- {ADRs in the same domain, or "None"}


## Evidence

- **Commit**: {sha} - "{commit_message}"
- **Date**: {date}
- **Files changed**: {key files}

---

*Retroactively generated from git history via /blueprint:derive-plans*
*Original commit: {sha} on {date}*
```


### ADR Index

`docs/adrs/README.md` starts from blueprint-plugin's `templates/adr-readme.md`
(lifecycle, listing command, "Proposed ADRs" backlog). `/blueprint:adr-validate`
then adds the index table in a marked block and keeps it current.


### PRP Template

The frontmatter passes `schemas/prp.schema.json`, and the six `## ` headings are
the ones `/blueprint:prp-execute` requires. `confidence` is a whole number; a
suggested PRP usually scores under 7, which keeps it from being executed before
`/blueprint:prp-create` fills it in.

```markdown
---
id: PRP-{NNN}
status: draft
created: {YYYY-MM-DD}
modified: {YYYY-MM-DD}
reviewed: {YYYY-MM-DD}
confidence: {score}/10
domain: {domain}
implements:
  - PRD-{NNN}
relates-to: []
github-issues: []
---


# PRP: {Feature/Task Name}

**Source**: {TODO|Issue|Analysis}


## Context Framing


### Goal

{Extracted from TODO comment, issue title, or analysis}


### Why

{Inferred from context or marked as "Needs clarification"}


### Source Reference

**Origin**: {source_type}
- Location: `{file}:{line}` or Issue #{number}
- Text: "{original_text}"


## AI Documentation


### Codebase Intelligence

{From Explore agent - related code, patterns to follow}


### Known Gotchas

| Gotcha | Impact | Mitigation |
|--------|--------|------------|
| {identified concern} | {impact} | {suggested approach} |


## Implementation Blueprint

{Basic outline based on similar features in codebase}


## Test Strategy

{Template based on project testing patterns}

- Unit tests: {what to test}
- Integration tests: {if applicable}


## Validation Gates

{Lint, type-check and test commands detected in the project}


## Success Criteria

- [ ] {Testable condition, or "Needs clarification"}

---

*Suggested future work identified via /blueprint:derive-plans*
*Requires prioritization and detailed planning before execution*
```


## Manifest Update Format

```json
{
  "updated_at": "{ISO timestamp}",
  "structure": {
    "has_prds": true,
    "has_adrs": true,
    "has_prps": true
  }
}
```

Set only these keys and leave `format_version` as it is. The import's commit
counts go to the task registry ([Task Registry Update](#task-registry-update)) and each document's metadata to its own
frontmatter, from which `id_registry` is reconciled. The manifest schema is
closed: an extra top-level key such as `import_metadata` or
`generated_artifacts` makes the manifest invalid.


## Task Registry Update

Step 9 updates the task registry entry in `docs/blueprint/manifest.json`. Replace the two `0`s with the commits analyzed and the documents generated:

```bash
jq --arg now "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --arg sha "$(git rev-parse HEAD 2>/dev/null)" \
  --argjson analyzed 0 \
  --argjson created 0 \
  '.task_registry["derive-plans"].last_completed_at = $now |
   .task_registry["derive-plans"].last_result = "success" |
   .task_registry["derive-plans"].context.commits_analyzed_up_to = $sha |
   .task_registry["derive-plans"].context.commits_analyzed_count = $analyzed |
   .task_registry["derive-plans"].stats.items_processed = $analyzed |
   .task_registry["derive-plans"].stats.items_created = $created' \
  docs/blueprint/manifest.json > docs/blueprint/manifest.json.tmp && mv docs/blueprint/manifest.json.tmp docs/blueprint/manifest.json
```


## Summary Report Format

The Step 9 summary report shows:
   - Commits analyzed with date range
   - Git quality score
   - Documents generated (PRD, ADR count, PRP count)
   - Sections needing review (confidence < 7)
   - Recommended next steps

```
Blueprint Import Complete!

**Analysis Summary**
- Commits analyzed: {N} ({date_range})
- Conventional commits: {percentage}%
- Git quality score: {score}/10

**Documents Generated**

PRD: docs/prds/project-overview.md (confidence: {score}/10)
   - Features documented: {N}
   - User clarifications incorporated: {N}

ADRs: {N} decisions documented
   - 0001-{title}.md (confidence: {score}/10)
   - 0002-{title}.md (confidence: {score}/10)
   ...

PRPs: {N} future work items suggested
   - docs/prps/{name}.md (from TODOs)
   - docs/prps/{name}.md (from issues)
   ...

**Needs Review**
{List sections/documents with confidence < 7}

**Next Steps**
1. Review documents marked "needs clarification"
2. Run `/blueprint:generate-rules` to create implementation patterns
```


## Next Action Prompt

Step 9 next-action options:
   - Review and refine documents
   - Generate project rules from PRD
   - Exit (documents saved)

After completion, prompt the user with:

```
question: "Import complete (average confidence: {score}/10). What would you like to do?"
options:
  - label: "Review and refine documents (Recommended)"
    description: "Go through items marked 'needs clarification'"
  - label: "Generate project rules"
    description: "Run /blueprint:generate-rules from the new PRD"
  - label: "I'm done for now"
    description: "Exit - documents are saved and ready for review"
```

**Based on selection**:
- "Review and refine" - Show list of documents needing attention with file paths
- "Generate project rules" - Run `/blueprint:generate-rules`
- "I'm done" - Exit with quick reference


## Error Handling

| Condition | Action |
|-----------|--------|
| Not a git repository | Error with message, suggest running from project root |
| No commits | Error: "Repository has no commit history" |
| No README and no docs | Warn, ask user for project description |
| Blueprint already has PRDs | Ask: Merge, Replace, or Cancel |
| gh CLI not available | Skip issue-based analysis, warn user |
| Very large repo (>5000 commits) | Suggest --quick or --since flag |
| No conventional commits | Graceful degradation: lower confidence, use file-based analysis |


## Implementation Tips

- **Git history quality matters**: Projects with conventional commits produce better results
- **User input improves accuracy**: Answer clarifying questions to increase confidence scores
- **Review low-confidence sections**: Focus review effort on sections marked < 7/10
- **Iterative refinement**: Run import once, then refine documents manually
- **Combine with existing docs**: If some documentation exists, import will incorporate it


## Clarifying Questions

Step 6 uses `report to orchestrator`. Templates (confirm the inferred option or pick
an explicit one):

**Problem statement**
```
question: "What is the primary problem this project solves?"
options:
  - "[Inferred from docs]: {description}"  → confirm inference
  - "Let me describe it"                    → free-text input
```

**Target users**
```
question: "Who are the target users?"
options:
  - "Developers"                  → technical-documentation focus
  - "End users"                   → user-experience focus
  - "Both developers and end users" → balanced framing
  - "Other"                       → custom description
```

**Project phase**
```
question: "What is the current project phase?"
options:
  - "Early development / MVP"   → focus on core features
  - "Active development"        → feature expansion
  - "Maintenance mode"          → stability and bug fixes
  - "Planning major changes"    → architectural considerations
```

**Stakeholder scale** (drives the depth of the stakeholder matrix)
```
question: "Who are the key stakeholders for this project?"
options:
  - "Solo project (just me)"    → simplified RACI
  - "Small team (2-5 people)"   → team collaboration
  - "Larger organization"       → formal stakeholder matrix
  - "Open source community"     → contributor-focused
```


## GitHub Issue Tracking

Step 8.5 optionally opens a tracking issue per generated PRD (and, if the user
wants, per PRP).

```
question: "Create a GitHub issue to track this PRD?"
options:
  - label: "Yes, create issue (Recommended)"
    description: "Creates issue titled '[PRD-NNN] {Project Name}'"
  - label: "No, skip for now"
    description: "Can link later by editing github-issues in frontmatter"
```

If yes (add `--label` only for a label that `gh label list --json name` shows:
`gh issue create` fails on one that does not exist):

```bash
gh issue create \
  --title "[{PRD-NNN}] {Project Name}" \
  --body "## Product Requirements Document

**Document**: \`docs/prds/{filename}.md\`
**ID**: {PRD-NNN}


### Summary
{Executive summary from PRD}


### Key Features
{List of FR-* features}

*Auto-generated from PRD. See linked document for full requirements.*"
```

Then capture the issue number and update:

1. PRD frontmatter: add the number to `github-issues`.
2. Manifest: run `blueprint-autorun.sh --registry-reconcile` (SKILL.md Step 8.5),
   which fills `documents[PRD-NNN].github_issues` and the `github_issues` map from it.

Skip silently when `gh` has no configured remote.