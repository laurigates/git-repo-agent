# /blueprint:derive-rules

Extract project decisions from git commit history and codify them as Claude rules. Newer commits override older decisions when conflicts exist.

**Use case**: Derive implicit project patterns from git history to establish consistent AI-assisted development guidelines.

**Usage**: `/blueprint:derive-rules [--since DATE] [--scope SCOPE]`


## Execution

Execute the complete git-to-rules derivation workflow:


### Step 0: Resolve the output path

Read `structure.generated_rules_path` from `docs/blueprint/manifest.json` (default `.claude/rules/`):

```bash
RULES_DIR=$(jq -r '.structure.generated_rules_path // ".claude/rules/"' docs/blueprint/manifest.json)
mkdir -p "$RULES_DIR"
```

Use `$RULES_DIR` for all subsequent reads/writes and conflict checks. Hand-written files in the parent `.claude/rules/` are intentionally invisible to this skill (issue #1043).


### Step 1: Verify prerequisites

1. If not a git repository → Error: "This directory is not a git repository"
2. If Blueprint not initialized → Suggest `/blueprint:init` first
3. If few commits (< 20) → Warn: "Limited commit history; derived rules may be incomplete"


### Step 2: Analyze git history quality

1. Turn the flags into `git log` arguments: `--since DATE` → `--since=DATE`; `--scope SCOPE` → keep subjects with `(SCOPE)` and commits touching a directory of that name
2. Count the commits in range, and the conventional ones among them:

   ```bash
   git rev-list --count HEAD
   git rev-list --count -E --grep='^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([^)]*\))?!?: ' HEAD
   ```

3. Report the percentage: a higher one means higher confidence in extracted rules


### Step 3: Extract decision-bearing commits

Use parallel agents to analyze git history efficiently (see [REFERENCE.md](REFERENCE.md#git-analysis-patterns)):

- **Agent 1**: Analyze `refactor:` commits for code style patterns
- **Agent 2**: Analyze `fix:` commits for repeated issue types
- **Agent 3**: Analyze `feat!:` and `BREAKING CHANGE:` commits for architecture decisions
- **Agent 4**: Analyze `chore:` and `build:` commits for tooling decisions

Consolidate findings by domain (code-style, testing, api-design, etc.), chronologically (newest first), and by frequency (most common wins).


### Step 4: Resolve conflicts

When multiple commits address the same topic:

1. Detect conflicts using pattern matching: `git log -i --grep="{topic}" --format="%h %cs %s"` (newest first)
2. Apply resolution strategy:
   - **Newer overrides older**: Latest decision wins
   - **Higher frequency wins**: If 5 commits say X and 1 says Y, X wins
   - **Breaking changes override**: `feat!:` trumps regular commits
3. Mark overridden decisions as "superseded" with reference to newer decision
4. Confirm significant decisions with user via report to orchestrator


### Step 5: Generate rules in `$RULES_DIR`

For each decision, generate rule file using template from [REFERENCE.md](REFERENCE.md#rule-template). Write each file to `$RULES_DIR/<filename>.md` (the configured `structure.generated_rules_path`):

1. Extract source commit, date, type
2. Determine confidence level (High/Medium/Low based on commit frequency and clarity)
3. Generate actionable rule statement
4. Include code examples from commit diffs (`git show {sha}`)
5. Reference any superseded earlier decisions
6. **REQUIRED: scope every generated rule via `paths:` frontmatter unless the rule genuinely applies everywhere.** Rules without `paths:` load on every session and pollute context for unrelated work. Pick `paths:` from the source signal:

   | Signal | Source | `paths:` value |
   |---|---|---|
   | Rule body cites a specific file via "patterns extracted from `<path>`" | Step 3 / 4 conflict resolution | Glob over that file's directory: `<dir>/**/*.<ext>` |
   | Rule was derived from `chore(deps)` / `build:` commits | Tooling-decision agent | Lockfiles + manifests: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `*.lock`, `biome.json`, etc. |
   | Rule references a language (`refactor:` + JS-only code blocks) | Code-style agent | Language Glob: `**/*.{js,jsx,ts,tsx}`, `**/*.py`, `**/*.rs` |
   | Rule is about tests | Test-strategy agent | `**/*.{test,spec}.*`, `tests/**/*`, `test/**/*` |
   | Rule is about API endpoints | API-design agent | `src/{api,routes}/**/*`, `**/*controller*`, `**/*handler*` |
   | Rule is about documentation | Docs agent | `docs/**`, `**/*.md` |
   | Rule restates global project context (already in CLAUDE.md) | _any_ | **Do not emit** — that's CLAUDE.md's job; abort the rule |
   | Rule genuinely applies to every file (e.g. universal error-handling philosophy, security mindset) | Rare | Omit `paths:` deliberately and note "global rule" in the rule body |

   Default to scoping. The auto-derived starting point: take every code block in the rule body, collect the file extensions / directory roots they reference, and emit those as `paths:`. Verify the resulting glob set actually matches files in the working tree before writing — an empty match list means the inferred scope is wrong; re-derive.

Generate separate rule files by category (see [REFERENCE.md](REFERENCE.md#rule-categories) for canonical filenames and default `paths:` per category):
- `code-style.md`, `testing-standards.md`, `api-conventions.md`, `error-handling.md`, `dependencies.md`, `security-practices.md`


### Step 6: Handle conflicts with existing rules

Check for conflicts with existing rules **only under `$RULES_DIR`** (never the parent `.claude/rules/`, which may contain hand-authored content unrelated to blueprint):

1. If conflicts found → Ask user: Git-derived overrides existing rule, or keep existing?
2. Apply user choice: Update, merge, or keep separate
3. Document conflict resolution in rule file


### Step 7: Register the rules and update the task registry

Register the files written in this run, so `/blueprint:sync` can detect edits to them. `git-history` marks them as not derived from PRDs:

```bash
bash "${CLAUDE_SKILL_DIR}/../../scripts/register-generated-rules.sh" --source git-history \
  code-style.md testing-standards.md
```

Then update the task registry entry in `docs/blueprint/manifest.json`, replacing the two `0`s with the commits analyzed and the rules derived:

```bash
jq --arg now "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --arg sha "$(git rev-parse HEAD 2>/dev/null)" \
  --argjson processed 0 \
  --argjson created 0 \
  '.task_registry["derive-rules"].last_completed_at = $now |
   .task_registry["derive-rules"].last_result = "success" |
   .task_registry["derive-rules"].context.commits_analyzed_up_to = $sha |
   .task_registry["derive-rules"].stats.items_processed = $processed |
   .task_registry["derive-rules"].stats.items_created = $created' \
  docs/blueprint/manifest.json > docs/blueprint/manifest.json.tmp && mv docs/blueprint/manifest.json.tmp docs/blueprint/manifest.json
```


### Step 8: Update timestamp and report

1. Set `updated_at` in `docs/blueprint/manifest.json`. Counts are already in the task registry (Step 7); add no other key ([why](REFERENCE.md#manifest-format))
2. Generate completion report showing:
   - Commits analyzed (count and date range)
   - Conventional commits percentage
   - Rules generated by category
   - Confidence scores per rule
   - Any conflicts resolved
3. Prompt user for next action: Review rules, execute derived development workflow, or done


# blueprint-derive-rules REFERENCE

Reference material for git analysis patterns, rule templates, and conflict resolution procedures.


## Git Analysis Patterns


### Decision Indicators

| Pattern | Rule Category | Examples |
|---------|---|---|
| `refactor:` + consistent pattern | Code style | File organization, naming conventions, imports |
| `fix:` repeated for same issue | Prevention | Common bugs, security issues, performance problems |
| `feat!:` / `BREAKING CHANGE:` | Architecture | API changes, dependency migrations, pattern switches |
| `chore:` + tooling changes | Tooling | Linter configs, formatter settings, CI changes |
| `style:` + formatting | Formatting | Indentation, spacing, code formatting |
| `test:` + testing approach | Testing | Test patterns, coverage, fixtures |
| `docs:` + documentation | Documentation | Documentation patterns, comment style |


### Extraction Commands

Add the range arguments from the skill's Step 2 (for example `--since=2024-01-01`) to
each command. `--grep` searches the whole message, body included.

**Extract decision-bearing commits:**
```bash
git log -E -i --grep='\b(always|never|must|should|prefer|avoid|instead of|replaced|switched|adopted|dropped)\b' --format="%h %cs %s"
```

**Group by domain:**
```bash
git log --format="%s" | sed -nE 's/^[a-z]+\(([^)]*)\).*/\1/p' | sort | uniq -c | sort -rn
```


## Rule Template

Every generated rule **MUST** include `paths:` frontmatter unless it genuinely applies to every file in the project. Rules without `paths:` load on every session — costing context budget for sessions that never touch the relevant files. Default to scoping; opt out only when the rule is truly universal (and document the choice in the rule body).

**Path-scoped rule** (the default — always start here):
```markdown
---
paths:
  - "{glob-pattern}"
  - "{glob-pattern}"
---


# {Rule Title}

{Rule description — applies only to matched paths}


## Source

- **Commit**: {sha} ({date})
- **Type**: {feat|fix|refactor|chore}
- **Confidence**: {High|Medium|Low}


## Rule

{Clear, actionable rule statement}


## Examples


### Do
\`\`\`{language}
{Good example from commit diff or codebase}
\`\`\`


### Don't
\`\`\`{language}
{Counter-example if available}
\`\`\`


## Supersedes

{List any earlier decisions this overrides, or "None"}

---

*Derived from git history via /blueprint:derive-rules*
```

**Global rule** (no `paths:` — use only when the rule legitimately applies everywhere; document why):
```markdown

# {Rule Title}

*Global rule — applies to every file. Rationale: {one-line justification, e.g. "security mindset every contributor must follow regardless of language"}.*


## Source
...
```


## Rule Categories

Generate separate rule files by category. Every category has a default `paths:` derived from the detected stack — never omit `paths:` just because a category "feels global":

| File | Content | Source Commits | Default `paths:` |
|------|---------|---|---|
| `code-style.md` | Naming, formatting, structure rules | `refactor:`, `style:` | Detected language Globs (`["**/*.{js,jsx,ts,tsx}"]`, `["**/*.py"]`, `["**/*.rs"]`, etc.) |
| `testing-standards.md` | Testing approach, coverage, fixtures | `test:` | `["**/*.{test,spec}.*", "tests/**/*", "test/**/*"]` |
| `api-conventions.md` | Endpoint patterns, error handling | `feat:` (api scope), `fix:` (api scope) | `["src/{api,routes}/**/*", "**/*controller*", "**/*handler*"]` |
| `error-handling.md` | Exception patterns, fallbacks | `fix:` (error-related) | Detected language Globs (matches the languages the rule body cites) |
| `dependencies.md` | Package management, version policies | `chore:` (deps), `build:` | `["package.json", "go.mod", "Cargo.toml", "pyproject.toml", "*.lock", "biome.json", ".python-version"]` |
| `security-practices.md` | Auth, validation, secrets handling | `fix:` (security), `feat:` (security) | Auth/handler Globs (`["**/auth/**", "**/security/**", "**/*token*", "**/*credential*"]`) or detected-language Globs when the rule is language-specific |
| `development.md` (or similar) | Restatement of project context already in CLAUDE.md | _any_ | **Do not emit.** CLAUDE.md owns project context. |

**Detecting "language Globs"**: Inspect the rule's code blocks (\`\`\`js, \`\`\`ts, \`\`\`py, etc.) and the file paths cited in the rule body. The set of language fences and the directory roots in those paths is the rule's natural scope. Use brace expansion for concise patterns: `*.{ts,tsx}`, `src/{api,routes}/**/*`.

**When to omit `paths:` entirely**: Only when the rule explicitly says "applies to every file regardless of language" — universal philosophy statements about, e.g., security mindset that genuinely transcends language. Document the omission in the rule body with a one-line rationale.


## Conflict Resolution Strategy


### Detection
Find commits addressing same topic:
```bash
git log -i --grep="{topic}" --format="%h %cs %s"
```


### Resolution Rules
1. **Newer overrides older**: Latest decision wins
2. **Higher frequency wins**: If 5 commits say X and 1 says Y, X wins
3. **Breaking changes override**: `feat!:` trumps regular commits


### Handling Existing Rules
When conflict with existing rules under the configured `structure.generated_rules_path` (default `.claude/rules/`). Hand-written files outside that directory are never inspected:

| Option | Action |
|--------|--------|
| Git-derived overrides | Update existing rule with git-derived content |
| Keep existing | Use existing rule, document git decision as alternative |
| Merge both | Combine into comprehensive rule with both perspectives |
| Create separate | Add git-derived as additional rule |


### Superseding Pattern
Document overridden decisions:
```markdown

## Supersedes

- **Previous rule**: `code-style.md` - Naming convention v1 (commit abc1234)
- **Reason**: Updated to match newer pattern in commit def5678 (more common, 7 commits)
```


## Confidence Scoring

Rate confidence based on:

| Score | Criteria |
|-------|----------|
| **High** | Pattern appears 5+ times, explicit commit message, breaking change |
| **Medium** | Pattern appears 2-4 times, clear intent but not explicit |
| **Low** | Pattern appears 1 time, inferred from code change only |


## Manifest Format

Commit and rule counts go to `task_registry["derive-rules"]`, written by Step 7 of
the skill, and source commits to each rule file. The manifest schema is closed: a
`derived_rules` block, or statistics keys inside `generated.rules` (a map keyed by
rule filename), make the manifest invalid.


## Tips

- **High commit quality**: More conventional commits = more reliable rules
- **Frequency matters**: Patterns that appear multiple times are more trustworthy
- **Recency wins**: Newer decisions override older ones
- **Breaking changes signal**: `feat!:` or `BREAKING CHANGE` indicates important architectural decision
- **User confirmation**: Always ask about significant decisions before making them rules