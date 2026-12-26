## configure-linting

# /configure:linting

Check and configure linting tools against modern best practices.


## Execution

Execute this linting configuration check:


### Step 1: Detect project language and existing linters

Read the values in [Context](#context) and determine:

| Indicator | Language | Detected Linter |
|-----------|----------|-----------------|
| `biome.json` | JavaScript/TypeScript | Biome |
| `pyproject.toml` [tool.ruff] | Python | Ruff |
| `.flake8` | Python | Flake8 (legacy) |
| `.eslintrc*`, `eslint.config.*` | JavaScript/TypeScript | ESLint (legacy here) |
| `Cargo.toml` [lints.clippy] | Rust | Clippy |

If `--linter` flag is set, use that linter regardless of detection.


### Step 2: Verify latest tool versions

Use WebSearch or WebFetch to check current versions:

1. **Biome**: Check [biomejs.dev](https://biomejs.dev/) or [GitHub releases](https://github.com/biomejs/biome/releases)
2. **Ruff**: Check [docs.astral.sh/ruff](https://docs.astral.sh/ruff/) or [GitHub releases](https://github.com/astral-sh/ruff/releases)
3. **Clippy**: Check [Rust releases](https://releases.rs/)


### Step 3: Analyze current linter configuration

For each detected linter, check configuration completeness:

**Biome (for JS/TS):**
- Config file exists with linter rules
- Formatter configured
- File patterns and ignores set
- Recommended rules enabled

**Ruff (for Python):**
- `pyproject.toml` has `[tool.ruff]` section
- Rules selected (E, F, I, N, etc.)
- Line length and target Python version set

**Clippy:**
- `Cargo.toml` has `[lints.clippy]` section
- Pedantic lints enabled
- Every lint *group* has `priority = -1` (otherwise clippy's `lint_groups_priority` fails the run)
- In a workspace, each member has `[lints] workspace = true`


### Step 4: Generate compliance report

Print a compliance report covering:
- Config file status (exists / missing)
- Linter enabled status
- Rules configuration (recommended / minimal / missing)
- Formatter integration
- Ignore patterns
- Lint scripts in package.json / Makefile
- Pre-commit hook integration
- CI/CD check integration

End with overall issue count and recommendations.

If `--check-only` is set, stop here.


### Step 5: Configure linting (if --fix or user confirms)

Apply configuration using templates from .

**For Biome (JS/TS):**
1. Install Biome as dev dependency
2. Create `biome.json` with recommended rules
3. Add npm scripts (`lint`, `lint:fix`, `format`, `check`)

**For Ruff (Python):**
1. Install Ruff via `uv add --group dev ruff`
2. Add `[tool.ruff]` section to `pyproject.toml`
3. Configure rules, line length, target version

**For Clippy (Rust):**
1. Add `[lints.clippy]` section to `Cargo.toml`
2. Enable pedantic lints
3. Configure workspace-level lints if applicable

If legacy linters are detected (ESLint, Flake8, etc.), offer migration. See migration guides in .


### Step 6: Configure pre-commit and CI integration

1. Add linter pre-commit hook to `.pre-commit-config.yaml`
2. Add linter CI check to GitHub Actions workflow
3. Use templates from 


### Step 7: Update standards tracking

Update `.project-standards.yaml`:

```yaml
components:
  linting: "2025.1"
  linting_tool: "[biome|ruff|clippy]"
  linting_pre_commit: true
  linting_ci: true
checked:
  linting: "[YYYY-MM-DD]"
```


### Step 8: Print final compliance report

Print a summary of all changes applied, scripts added, integrations configured, and next steps for the user.

For detailed configuration templates, migration guides, and CI integration patterns, see .


## Examples

```bash

# Check compliance and offer fixes
/configure:linting


# Check only, no modifications
/configure:linting --check-only


# Auto-fix and migrate to Biome
/configure:linting --fix --linter biome
```


## Error Handling

- **Multiple linters detected**: Warn about conflict, suggest migration
- **No package manager found**: Cannot install linter, error
- **Invalid configuration**: Report parse error, offer to replace with template
- **Missing dependencies**: Offer to install required packages


# Linting Configuration Reference

Detailed configuration templates, migration guides, and integration patterns for linting tools.


## Biome Configuration (JavaScript/TypeScript)


### Installation

```bash
npm install --save-dev --save-exact @biomejs/biome

# or
bun add --dev --exact @biomejs/biome
```


### biome.json Template

For Biome 2. A 1.x file (`files.include`/`ignore`, top-level `organizeImports`,
`noConsoleLog`) is rejected; `biome migrate --write` converts it.

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "includes": ["**", "!**/dist", "!**/build", "!**/.next", "!**/coverage"]
  },
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "rules": {
      "preset": "recommended",
      "suspicious": {
        "noExplicitAny": "warn",
        "noConsole": "warn"
      },
      "complexity": {
        "noExcessiveCognitiveComplexity": "warn",
        "noForEach": "off"
      },
      "style": {
        "useConst": "error",
        "useTemplate": "warn"
      },
      "correctness": {
        "noUnusedVariables": "error"
      }
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "always",
      "trailingCommas": "all",
      "arrowParentheses": "always"
    }
  }
}
```

`useIgnoreFile` needs a `.gitignore` to exist. Import sorting and JSON formatting
are on by default. Warnings do not fail
`biome ci`: use `"error"` for rules that must block, or `--error-on-warnings`.


### npm Scripts

```json
{
  "scripts": {
    "lint": "biome check .",
    "lint:fix": "biome check --write .",
    "format": "biome format --write .",
    "check": "biome ci ."
  }
}
```


## Ruff Configuration (Python)


### Installation

```bash
uv add --group dev ruff
```


### pyproject.toml Template

```toml
[tool.ruff]

# Target Python version
target-version = "py312"


# Line length
line-length = 100


# Exclude directories
exclude = [
    ".git",
    ".venv",
    "__pycache__",
    "dist",
    "build",
    "*.egg-info",
]

[tool.ruff.lint]

# Rule selection
select = [
    "E",      # pycodestyle errors
    "F",      # pyflakes
    "I",      # isort
    "N",      # pep8-naming
    "UP",     # pyupgrade
    "B",      # flake8-bugbear
    "C4",     # flake8-comprehensions
    "SIM",    # flake8-simplify
    "TC",     # flake8-type-checking
    "PTH",    # flake8-use-pathlib
    "RUF",    # Ruff-specific rules
]


# Rules to ignore
ignore = [
    "E501",   # Line too long (handled by formatter)
    "B008",   # Function call in default argument
]


# Per-file ignores
[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["F401"]  # Unused imports
"tests/**/*.py" = ["S101"]  # Use of assert; matters only if "S" is selected

[tool.ruff.lint.isort]
known-first-party = ["your_package"]
force-sort-within-sections = true

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.format]

# Formatter options
quote-style = "double"
indent-style = "space"
line-ending = "auto"
```


## Clippy Configuration (Rust)


### Cargo.toml Template

```toml
[lints.clippy]

# Enable pedantic lints
pedantic = { level = "warn", priority = -1 }


# `all` covers correctness, suspicious, complexity, perf and style. Groups need a

# lower priority than single lints: Cargo ignores the order of the table, and

# clippy's lint_groups_priority reports a group left at priority 0
all = { level = "warn", priority = -1 }


# Allow some pedantic lints that are too noisy
module-name-repetitions = "allow"
missing-errors-doc = "allow"
missing-panics-doc = "allow"


# Deny specific dangerous patterns
unwrap-used = "deny"
expect-used = "deny"
panic = "deny"

[lints.rust]
unsafe-code = "deny"
missing-docs = "warn"
```

`unwrap-used` and `expect-used` also fire in tests. Allow them there:

```toml

# clippy.toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true
```


### Workspace Configuration

```toml
[workspace.lints.clippy]
pedantic = { level = "warn", priority = -1 }
all = { level = "warn", priority = -1 }

[workspace.lints.rust]
unsafe-code = "deny"
```

```toml

# Each member crate: without this the workspace lints do not apply to it
[lints]
workspace = true
```


### Run Command

```bash
cargo clippy --all-targets --all-features -- -D warnings
```


## Migration Guides


### Flake8/isort/black to Ruff

1. Install Ruff: `uv add --group dev ruff`
2. Configure in `pyproject.toml` (see [§ pyproject.toml Template](#pyprojecttoml-template))
3. Remove old tools: `uv remove flake8 isort black pyupgrade`
4. Remove old config files: `rm .flake8 .isort.cfg`
5. Update pre-commit hooks (see [§ Pre-commit Integration](#pre-commit-integration))


### ESLint to Biome

1. Install Biome: `bun add --dev --exact @biomejs/biome`
2. Import the rules while ESLint is still installed: `bunx biome init`, then `bunx biome migrate eslint --write` and `bunx biome migrate prettier --write`
3. Check `linter.includes`: one `"**"`, first, then only `!` entries (a second `"**"` re-includes excluded files)
4. Remove ESLint: `bun remove eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin`
5. Remove its config files (`.eslintrc*`, `eslint.config.*`, `.eslintignore`)
6. Update npm scripts and pre-commit hooks

Plugin coverage and the full procedure: `migration-patterns-plugin:eslint-to-biome`.


## Pre-commit Integration


### Biome

```yaml
repos:
  - repo: local
    hooks:
      - id: biome-check
        name: biome check
        entry: npx --no-install @biomejs/biome check --write --files-ignore-unknown=true --no-errors-on-unmatched
        language: system
        types: [text]
        files: "\\.(jsx?|tsx?|[cm][jt]s|jsonc?|css)$"
```

It runs the version pinned in `package.json`. In a repo without one, use the
`biomejs/pre-commit` mirror with `rev` alone: each tag installs the Biome of the
same number.


### Ruff

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.8
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```


### Clippy

```yaml
repos:
  - repo: local
    hooks:
      - id: clippy
        name: clippy
        entry: cargo clippy --all-targets --all-features -- -D warnings
        language: system
        types: [rust]
        pass_filenames: false
```


## CI/CD Integration


### GitHub Actions - Biome

```yaml
- name: Run Biome
  run: npx @biomejs/biome ci .
```


### GitHub Actions - Ruff

```yaml
- name: Run Ruff
  run: |
    uv run ruff check .
    uv run ruff format --check .
```


### GitHub Actions - Clippy

```yaml
- name: Run Clippy
  run: cargo clippy --all-targets --all-features -- -D warnings
```


## Compliance Report Template

```
Linting Configuration Compliance Report
========================================
Project: [name]
Language: [TypeScript | Python | Rust]
Linter: [Biome 2.x | Ruff 0.x | Clippy 1.x]

Configuration:
  Config file             biome.json                 [EXISTS | MISSING]
  Linter enabled          true                       [ENABLED | DISABLED]
  Rules configured        recommended + custom       [CONFIGURED | MINIMAL]
  Formatter integrated    biome format               [CONFIGURED | SEPARATE]
  Ignore patterns         node_modules, dist         [CONFIGURED | INCOMPLETE]

Rules:
  Recommended             enabled                    [ENABLED | DISABLED]
  Suspicious              enabled                    [ENABLED | DISABLED]
  Complexity              enabled                    [ENABLED | DISABLED]
  Performance             enabled                    [ENABLED | N/A]
  Style                   enabled                    [ENABLED | N/A]

Scripts:
  lint command            package.json scripts       [CONFIGURED | MISSING]
  lint:fix                package.json scripts       [CONFIGURED | MISSING]

Integration:
  Pre-commit hook         .pre-commit-config.yaml    [CONFIGURED | MISSING]
  CI/CD check             .github/workflows/         [CONFIGURED | MISSING]

Overall: [X issues found]
```

---

## configure-formatting

# /configure:formatting

Check and configure code formatting tools against modern best practices.


## Version Checking

**CRITICAL**: Before flagging outdated formatters, verify latest releases using WebSearch or WebFetch:

1. **Biome**: Check [biomejs.dev](https://biomejs.dev/) or [GitHub releases](https://github.com/biomejs/biome/releases)
2. **Ruff**: Check [docs.astral.sh/ruff](https://docs.astral.sh/ruff/) or [GitHub releases](https://github.com/astral-sh/ruff/releases)
3. **rustfmt**: Bundled with Rust toolchain - check [Rust releases](https://releases.rs/)


## Execution

Execute this code formatting configuration workflow:


### Step 1: Detect formatters and integration state

Run the detection script to scan the project for formatter config files,
script/hook/CI presence, and a recommendation over the detected booleans:

```bash
bash "${CLAUDE_SKILL_DIR}/scripts/configure-formatting.sh" --home-dir "$HOME"
```

Parse `STATUS=` and the `ISSUES:` block from the output. The `KEY=VALUE` lines
report formatter detection (`BIOME`, `PRETTIER`, `RUFF_FORMAT`, `BLACK`,
`RUSTFMT`, `CLANG_FORMAT`, `EDITORCONFIG`), integration signals (`FORMAT_SCRIPT`,
`PRE_COMMIT_FORMAT`, `CI_FORMAT`), and a `RECOMMENDATION` of `configured`
(a modern formatter is set up), `migrate` (a legacy formatter wants migration to
Biome/Ruff), or `setup` (no formatter detected). `RUFF_FORMAT` is true for a
`[tool.ruff.format]` table, a root `ruff.toml`/`.ruff.toml` with a `[format]`
section, a `ruff-format` pre-commit hook, or a workflow running `ruff format`;
Ruff needs no config to format, and a bare `[tool.ruff]` or a ruff lint hook
alone does not count. `CLANG_FORMAT` is a root `.clang-format`/`_clang-format`.

**How `CI_FORMAT` is decided.** The probe scans `.github/workflows/*.yml|yaml`
for a command that runs the formatter, then resolves **one** level of
package-script indirection:

| Signal | `CI_FORMAT` | Why |
|--------|-------------|-----|
| Workflow runs `biome check` / `biome ci` | `true` | In Biome 2.x `check` is the combined command (formatter + linter + import sorting); `ci` is its CI-oriented variant |
| Workflow runs `biome format`, `ruff format`, `cargo fmt`, `prettier` | `true` | Format-only commands, named directly |
| Workflow runs `biome lint` | `false` | Lint-only — it does not format |
| Workflow runs `bun run <s>` / `npm run <s>` / `pnpm run <s>` / `yarn <s>` and `package.json`'s `scripts.<s>` contains any command above | `true` | The idiomatic setup keeps the real command in `package.json` |
| That script calls *another* script (depth 2+) | `false` | Exactly one level is resolved; deeper chains are out of scope |

Indirection needs `jq` and a readable `package.json`. When `package.json` is
absent, unparseable, or has no `scripts` key — or `jq` is unavailable — the
lookup degrades silently to the direct-command scan (no stderr, exit 0).

**Modern formatting preferences:**
- **JavaScript/TypeScript**: Biome (replaces Prettier; replaces ESLint only when the repo is dropping it). A repo that keeps ESLint gets Biome as a formatter only. On `RECOMMENDATION=migrate` with Prettier present, offer migration to Biome — do not configure Prettier as the target formatter.
- **Python**: Ruff format (replaces Black)
- **Rust**: rustfmt (standard)


### Step 2: Generate compliance report

Print a formatted compliance report:

```
Code Formatting Compliance Report
==================================
Project: [name]
Language: [detected]
Formatter: [detected]

Configuration:  [status per check]
Format Options: [status per check]
Scripts:        [status per check]
Integration:    [status per check]

Overall: [X issues found]
Recommendations: [list specific fixes]
```

If `--check-only`, stop here.


### Step 3: Install and configure formatter (if --fix or user confirms)

Based on detected language and formatter preference, install and configure. Use configuration templates from .

1. Install formatter package
2. Create configuration file (biome.json, pyproject.toml section, rustfmt.toml)
3. Add format scripts to package.json or Makefile/justfile
4. Configure ignore patterns in the formatter config (e.g. `files.includes` in biome.json)

**Scope Biome to the languages you mean to format.** Biome 2.6 formats Markdown and JSON as well, so `"includes": ["**"]` rewrites README and CLAUDE.md tables and `.claude/settings.json` (`.claude/rules/biome-markdown.md` records the same for this marketplace). For a JavaScript repo list the JS globs (`*.js`, `src/**/*.js`), negate `node_modules`, `coverage` and `.claude/worktrees` (agent checkouts hold full copies of every file), and set `linter` and `assist` to `enabled: false` when ESLint stays the linter. `vcs.useIgnoreFile: true` errors when the repo has no `.gitignore`. Land the reformat as its own commit after the config commit, and as the last PR of a run: it rewrites every file other PRs touch.


### Step 4: Create EditorConfig integration

Create or update `.editorconfig` with settings matching the formatter configuration.


### Step 5: Handle migrations (if applicable)

If legacy formatter detected (Prettier -> Biome, Black -> Ruff):
1. Import existing configuration
2. Install new formatter
3. Remove old formatter
4. Update scripts
5. Update pre-commit hooks

Use migration guides from .


### Step 6: Configure pre-commit hooks

Add formatter to `.pre-commit-config.yaml`. For Biome, prefer a local hook that runs the version pinned in `package.json`, so the hook, CI and the editor share one version; the mirror hook takes its version from its own `rev`, a second pin that drifts. Templates: [REFERENCE.md](REFERENCE.md#pre-commit-hooks).


### Step 7: Configure CI/CD integration

Add format check step to GitHub Actions workflow.


### Step 8: Configure editor integration

Create or update `.vscode/settings.json` with format-on-save and `.vscode/extensions.json` with formatter extension.


### Step 9: Update standards tracking

Update `.project-standards.yaml`:

```yaml
components:
  formatting: "2025.1"
  formatting_tool: "[biome|ruff|rustfmt]"
  formatting_pre_commit: true
  formatting_ci: true
checked:
  formatting: "[YYYY-MM-DD]"
```


### Step 10: Print completion report

Print a summary of changes made, scripts added, and next steps (run format, verify CI, enable format-on-save).

For detailed configuration templates, migration guides, and pre-commit configurations, see .


## Examples

```bash

# Check compliance and offer fixes
/configure:formatting


# Check only, no modifications
/configure:formatting --check-only


# Auto-fix and migrate to Biome
/configure:formatting --fix --formatter biome
```


## Error Handling

- **Multiple formatters detected**: Warn about conflict, suggest migration
- **No package manager found**: Cannot install formatter, error
- **Invalid configuration**: Report parse error, offer to replace with template
- **Formatting conflicts**: Report files that would be reformatted
- **Biome rewrites Markdown or JSON you did not mean to format**: `files.includes` reaches them; narrow it to the language globs (Step 3) and restore the files with `git restore -- <paths>`


# configure-formatting Reference

Configuration templates, migration guides, and pre-commit configurations for code formatters.


## Biome Configuration (JS/TS/JSON/CSS — the Prettier + ESLint replacement)


### Install

```bash
npm install --save-dev --save-exact @biomejs/biome

# or
bun add --dev --exact @biomejs/biome
```

Pin the exact version: the pre-commit hook, CI and the editor then run the same Biome.


### `biome.json`

Biome 2.x syntax (`files.includes` with `!` negations; the 1.x keys `include` and `ignore` are an error: ``Found an unknown key `include` ``). Match the style the code already has (quotes, semicolons, trailing commas) so the reformat stays small; these values are a starting point.

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "files": {
    "includes": [
      "*.{js,ts}",
      "src/**/*.{js,jsx,ts,tsx}",
      "!**/node_modules",
      "!**/dist",
      "!**/coverage",
      "!.claude/worktrees"
    ]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100,
    "lineEnding": "lf"
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "always",
      "trailingCommas": "all",
      "arrowParentheses": "always"
    }
  },
  "linter": { "enabled": false },
  "assist": { "enabled": false }
}
```

- **Scope.** `"includes": ["**"]` also formats Markdown and JSON: it rewrote README and CLAUDE.md tables and `.claude/settings.json` in a run on a repo that wanted JavaScript only. List the language globs instead. A fixture with one `.js` file, `README.md` and a file under `.claude/worktrees/` was checked as 2 files with the language globs and 4 with `["**"]`. The `biome.json` itself is always checked.
- **`vcs.useIgnoreFile`** needs a `.gitignore` at the project root; without one Biome can stop with `couldn't find an ignore file`.
- **`linter` and `assist` off** when ESLint stays the linter. Set `linter.enabled` to `true` (and add rules) only when the repo is dropping ESLint.


### package.json Scripts

```json
{
  "scripts": {
    "format": "biome format --write .",
    "format:check": "biome format .",
    "lint:format": "biome check --write ."
  }
}
```


## Ruff Format Configuration (Recommended for Python)


### Install

```bash
uv add --group dev ruff
```


### `pyproject.toml`

```toml
[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "auto"
skip-magic-trailing-comma = false
docstring-code-format = true
docstring-code-line-length = 72
preview = false

[tool.ruff]
line-length = 100
exclude = [
    ".git",
    ".venv",
    "__pycache__",
    "dist",
    "build",
]
```


### Run

```bash
uv run ruff format .
```


## Black Configuration (Alternative for Python)


### Install

```bash
uv add --group dev black
```


### `pyproject.toml`

```toml
[tool.black]
line-length = 100
target-version = ['py312']
include = '\.pyi?$'
extend-exclude = '''
/(
  \.eggs
  | \.git
  | \.venv
  | dist
  | build
)/
'''
```


## rustfmt Configuration (Rust)


### `rustfmt.toml`

```toml
edition = "2021"
max_width = 100
tab_spaces = 4
hard_tabs = false
newline_style = "Unix"
use_small_heuristics = "Default"
reorder_imports = true
reorder_modules = true
remove_nested_parens = true
format_code_in_doc_comments = true
normalize_comments = true
wrap_comments = true
format_strings = true
format_macro_bodies = true
format_macro_matchers = true
imports_granularity = "Crate"
group_imports = "StdExternalCrate"
```


### Run

```bash
cargo fmt --all
```


## EditorConfig Template

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.{js,jsx,ts,tsx,json,jsonc}]
indent_style = space
indent_size = 2
max_line_length = 100

[*.py]
indent_style = space
indent_size = 4
max_line_length = 100

[*.rs]
indent_style = space
indent_size = 4
max_line_length = 100

[*.{yml,yaml}]
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false
max_line_length = off

[Makefile]
indent_style = tab
```


## Migration Guides


### Prettier to Biome

```bash

# Step 1: Install Biome
npm install --save-dev --save-exact @biomejs/biome
npx @biomejs/biome init


# Step 2: Import Prettier config
npx @biomejs/biome migrate prettier --write


# Step 3: Review biome.json. Prettier skips .gitignore'd files; Biome does so only

# with vcs.enabled and vcs.useIgnoreFile set to true


# Step 4: Remove Prettier
npm uninstall prettier
rm .prettierrc.* prettier.config.* .prettierignore


# Step 5: Update scripts in package.json
```


### Black to Ruff Format

```bash

# Step 1: Install Ruff
uv add --group dev ruff


# Step 2: Configure [tool.ruff.format] in pyproject.toml


# Step 3: Format codebase
uv run ruff format .


# Step 4: Remove Black
uv remove black
```


## Pre-commit Hooks


### Biome

A local hook runs the Biome pinned in `package.json`, so nothing else carries a version:

```yaml
repos:
  - repo: local
    hooks:
      - id: biome-format
        name: Biome format
        entry: npx --no-install biome format --write --no-errors-on-unmatched
        language: system
        types: [text]
        files: "\\.(jsx?|tsx?|[cm][jt]s)$"
```

`types: [javascript]` would skip every `.ts`, `.tsx` and `.jsx` file: pre-commit gives those their own tags. The `files` pattern follows the languages listed in `files.includes`.

The mirror hook (`https://github.com/biomejs/pre-commit`) installs the Biome whose version equals its `rev`, a second pin that has to be bumped with `package.json`. Its `biome-check` id also runs the linter and, on 2.6+, the Markdown formatter. Use the mirror only for a repo with no `package.json`, leave `additional_dependencies` out, and pick `biome-format` rather than `biome-check` when ESLint stays the linter.


### Ruff Format

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.15.15
    hooks:
      - id: ruff-format
```


### rustfmt

```yaml
repos:
  - repo: https://github.com/doublify/pre-commit-rust
    rev: v1.0
    hooks:
      - id: fmt
```


## CI/CD Integration


### GitHub Actions - Biome

```yaml
- name: Check formatting
  run: npm run format:check   # biome format ., the version pinned in package.json
```


### GitHub Actions - Ruff

```yaml
- name: Check formatting
  run: uv run ruff format --check .
```


### GitHub Actions - rustfmt

```yaml
- name: Check formatting
  run: cargo fmt --all -- --check
```


## VS Code Editor Integration


### `.vscode/settings.json`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "biomejs.biome",
  "[javascript]": { "editor.defaultFormatter": "biomejs.biome" },
  "[typescript]": { "editor.defaultFormatter": "biomejs.biome" },
  "[python]": { "editor.defaultFormatter": "charliermarsh.ruff" },
  "[rust]": { "editor.defaultFormatter": "rust-lang.rust-analyzer", "editor.formatOnSave": true }
}
```


### `.vscode/extensions.json`

```json
{
  "recommendations": [
    "biomejs.biome",
    "charliermarsh.ruff",
    "rust-lang.rust-analyzer",
    "editorconfig.editorconfig"
  ]
}
```

---

## configure-tests

# /configure:tests

Check and configure testing frameworks against best practices (Vitest, Jest, pytest, cargo-nextest).


## Version Checking

**CRITICAL**: Before flagging outdated versions, verify latest releases:

1. **Vitest**: Check [vitest.dev](https://vitest.dev/) or [GitHub releases](https://github.com/vitest-dev/vitest/releases)
2. **Jest**: Check [jestjs.io](https://jestjs.io/) or [npm](https://www.npmjs.com/package/jest)
3. **pytest**: Check [pytest.org](https://pytest.org/) or [PyPI](https://pypi.org/project/pytest/)
4. **cargo-nextest**: Check [nexte.st](https://nexte.st/) or [GitHub releases](https://github.com/nextest-rs/nextest/releases)

Use WebSearch or WebFetch to verify current versions before reporting outdated frameworks.


## Execution

Execute this testing framework compliance check:


### Step 1: Detect framework

Identify the project language and existing test framework:

| Indicator | Language | Detected Framework |
|-----------|----------|-------------------|
| `vitest.config.*` | JavaScript/TypeScript | Vitest |
| `jest.config.*` | JavaScript/TypeScript | Jest |
| `pyproject.toml` `[tool.pytest.ini_options]` or `[tool.pytest]` | Python | pytest |
| `pytest.ini` | Python | pytest |
| `Cargo.toml` | Rust | cargo test |
| `.config/nextest.toml` | Rust | cargo-nextest |

If `--framework` flag is provided, use that value instead.


### Step 2: Analyze current state

Read the detected framework's configuration and check completeness. For each framework, verify:

**Vitest:**
- Config file exists (`vitest.config.ts` or `.js`)
- `globals: true` only when migrating Jest tests that use globals
- `environment` set appropriately (jsdom, happy-dom, node)
- Coverage configured with `@vitest/coverage-v8` or `@vitest/coverage-istanbul`
- `coverage.include` set, so untested files count

**Jest:**
- Config file exists (`jest.config.js` or `.ts`)
- `testEnvironment` configured
- `coverageThreshold` (singular) and `collectCoverageFrom` present
- Transform configured for TypeScript/JSX
- Module path aliases configured

**pytest:**
- `pyproject.toml` has `[tool.pytest.ini_options]`, or `[tool.pytest]` with pytest 9+
- `testpaths` configured
- `addopts` includes useful flags (`-v`, `--strict-markers`)
- `markers` defined for test categorization
- `pytest-cov` installed

**cargo-nextest:**
- `.config/nextest.toml` exists (nextest does not read a `.nextest.toml` in the root)
- Profile configurations (default, ci)
- Retry policy configured
- Test groups defined if needed


### Step 3: Report results

Print a compliance report with:
- Detected framework and version
- Configuration check results for each item
- Test organization (unit/integration/e2e directories)
- Package scripts status (test, test:watch, test:coverage)
- Overall issue count and recommendations

If `--check-only`, stop here.


### Step 4: Apply fixes (if --fix or user confirms)

Install dependencies and create configuration using templates from :

1. **Missing config**: Create framework config file from template
2. **Missing dependencies**: Install required packages
3. **Missing coverage**: Add coverage configuration with 80% threshold
4. **Missing scripts**: Add test scripts to package.json
5. **Missing test directories**: Create standard test directory structure


### Step 5: Set up test organization

Create standard test directory structure for the detected language. See directory structure patterns in .


### Step 6: Configure CI/CD integration

Check for test commands in GitHub Actions workflows. If missing, add CI test commands using the CI templates from .


### Step 7: Handle migration (if upgrading)

If migrating between frameworks (e.g., Jest to Vitest, unittest to pytest), follow the migration guide in .


### Step 8: Update standards tracking

Update `.project-standards.yaml`:

```yaml
standards_version: "2025.1"
last_configured: "<timestamp>"
components:
  tests: "2025.1"
  tests_framework: "<vitest|jest|pytest|nextest>"
  tests_coverage_threshold: 80
  tests_ci_integrated: true
checked:
  tests: "[YYYY-MM-DD]"
```

For detailed configuration templates, migration guides, CI/CD integration examples, and directory structure patterns, see .


## Error Handling

- **No package.json found**: Cannot configure JS/TS tests, skip or error
- **Conflicting frameworks**: Warn about multiple test configs, require manual resolution
- **Missing dependencies**: Offer to install required packages
- **Invalid config syntax**: Report parse error, offer to replace with template


# Testing Configuration Reference


## Report Template

```
Testing Framework Compliance Report
====================================
Project: [name]
Language: [TypeScript | Python | Rust]
Framework: [Vitest 5.x | pytest 9.x | cargo-nextest 0.9.x]

Configuration:
  Config file             <file>                     EXISTS/MISSING
  Test directory          <dir>                      EXISTS/NON-STANDARD
  Coverage provider       <provider>                 CONFIGURED/MISSING
  Environment             <env>                      CONFIGURED/NOT SET
  Coverage include        <patterns>                 CONFIGURED/MISSING

Test Organization:
  Unit tests              <pattern>                  FOUND/NONE
  Integration tests       <dir>                      FOUND/N/A
  E2E tests               <dir>                      FOUND/N/A

Scripts:
  test command            package.json scripts       CONFIGURED/MISSING
  test:watch              package.json scripts       CONFIGURED/MISSING
  test:coverage           package.json scripts       CONFIGURED/MISSING

Overall: [X issues found]

Recommendations:
  - <recommendation>
```


## Vitest Configuration


### Install Dependencies

```bash
npm install --save-dev vitest @vitest/ui @vitest/coverage-v8

# or
bun add --dev vitest @vitest/ui @vitest/coverage-v8
```

The `jsdom` and `happy-dom` environments are separate packages; add the one the config names.


### vitest.config.ts Template

```typescript
import { fileURLToPath } from 'node:url';
import { configDefaults, defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    // Enable globals for compatibility with Jest-style tests
    globals: true,

    // Test environment (jsdom for DOM testing, node for backend)
    environment: 'jsdom', // or 'node', 'happy-dom'

    // Setup files to run before tests
    setupFiles: ['./tests/setup.ts'],

    // Coverage configuration
    coverage: {
      provider: 'v8', // or 'istanbul'
      reporter: ['text', 'json', 'html', 'lcov'],
      // Without `include` only files that a test imports are counted
      include: ['src/**/*.{ts,tsx}'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },
    },

    // Test timeout
    testTimeout: 10000,

    // Include/exclude patterns
    include: ['**/*.{test,spec}.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'],
    // The default excludes only node_modules and .git
    exclude: [...configDefaults.exclude, '**/dist/**', '**/.next/**', '**/out/**'],
  },

  // Resolve aliases (if using path aliases)
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
});
```


### Package.json Scripts

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage",
    "test:ci": "vitest run --coverage --reporter=junit --reporter=default"
  }
}
```


## Jest Configuration

```bash
npm install --save-dev jest ts-jest @types/jest
npm install --save-dev jest-environment-jsdom   # only for testEnvironment: 'jsdom'
```


### jest.config.ts Template

```typescript
import type { Config } from 'jest';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
  roots: ['<rootDir>/src', '<rootDir>/tests'],
  testMatch: ['**/__tests__/**/*.ts', '**/?(*.)+(spec|test).ts'],

  transform: {
    '^.+\\.tsx?$': ['ts-jest', {
      tsconfig: 'tsconfig.json',
    }],
  },

  collectCoverageFrom: [
    'src/**/*.{js,jsx,ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.stories.tsx',
  ],

  // Singular. Jest warns about `coverageThresholds` and enforces nothing
  coverageThreshold: {
    global: {
      lines: 80,
      functions: 80,
      branches: 80,
      statements: 80,
    },
  },

  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },

  setupFilesAfterEnv: ['<rootDir>/tests/setup.ts'],
};

export default config;
```


## Python pytest Configuration


### pyproject.toml Template

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]

addopts = [
    "-v",
    "--strict-markers",
    "--strict-config",
    "--cov=src",
    "--cov-report=term-missing",
    "--cov-report=html",
    "--cov-report=xml",
    "--cov-fail-under=80",
]

markers = [
    "unit: Unit tests",
    "integration: Integration tests",
    "e2e: End-to-end tests",
    "slow: Slow running tests",
]

[tool.coverage.run]
source = ["src"]
omit = [
    "*/tests/*",
    "*/migrations/*",
    "*/__init__.py",
]

[tool.coverage.report]

# exclude_lines would replace the defaults, `pragma: no cover` included
exclude_also = [
    "def __repr__",
    "if __name__ == .__main__.:",
    "raise AssertionError",
    "raise NotImplementedError",
    "if 0:",
    "if False:",
    "if TYPE_CHECKING:",
]
```


### Install Dependencies

```bash
uv add --group dev pytest pytest-cov pytest-asyncio pytest-mock
```


## Rust cargo-nextest Configuration


### Install

```bash
cargo install cargo-nextest --locked
```


### .config/nextest.toml Template

```toml
[profile.default]
retries = 0
fail-fast = false

test-threads = "num-cpus"

[profile.ci]
retries = 2
fail-fast = true
test-threads = 2


# Relative to target/nextest/<profile>/, so this is target/nextest/ci/junit.xml
[profile.ci.junit]
path = "junit.xml"
```


### Optional cargo alias (.cargo/config.toml)

```toml
[alias]
nt = "nextest run"
```

An alias named `test` has no effect: Cargo ignores aliases that shadow a built-in
command. Doctests are not run by nextest; run `cargo test --doc` beside it.


## Test Directory Structures


### JavaScript/TypeScript

```
tests/
├── setup.ts              # Test setup and global mocks
├── unit/                 # Unit tests
│   └── utils.test.ts
├── integration/          # Integration tests
│   └── api.test.ts
└── e2e/                  # E2E tests
    └── user-flow.test.ts
```


### Python

```
tests/
├── conftest.py           # pytest fixtures and configuration
├── unit/                 # Unit tests
│   └── test_utils.py
├── integration/          # Integration tests
│   └── test_api.py
└── e2e/                  # E2E tests
    └── test_user_flow.py
```


### Rust

```
tests/
├── integration_test.rs   # Integration tests
└── common/               # Shared test utilities
    └── mod.rs
```


## CI/CD Integration Templates


### JavaScript/TypeScript (Vitest)

```yaml
- name: Run tests
  run: npm test -- --reporter=default --reporter=junit --outputFile.junit=junit.xml --coverage

- name: Upload coverage
  uses: codecov/codecov-action@v7.1.1
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: ./coverage/lcov.info
```


### Python (pytest)

```yaml
- name: Run tests
  run: |
    uv run pytest --junitxml=junit.xml --cov-report=xml

- name: Upload coverage
  uses: codecov/codecov-action@v7.1.1
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: ./coverage.xml
```


### Rust (cargo-nextest)

```yaml
- name: Install nextest
  uses: taiki-e/install-action@nextest

- name: Run tests
  run: cargo nextest run --profile ci --no-fail-fast

- name: Upload test results
  uses: actions/upload-artifact@v7.0.2
  with:
    name: test-results
    path: target/nextest/ci/junit.xml
```


## Migration Guides


### Jest to Vitest

1. **Update dependencies:**
   ```bash
   npm uninstall jest @types/jest
   npm install --save-dev vitest @vitest/ui @vitest/coverage-v8
   ```

2. **Write `vitest.config.ts` and delete `jest.config.*`.** The formats differ, so renaming the file is not enough: `testEnvironment` → `environment`, `setupFilesAfterEnv` → `setupFiles`, `moduleNameMapper` → `resolve.alias`, `coverageThreshold.global` → `coverage.thresholds`, `collectCoverageFrom` → `coverage.include`. `transform` goes away.

3. **Update test imports:**
   ```typescript
   // Before (Jest)
   import { describe, it, expect } from '@jest/globals';

   // After (Vitest)
   import { describe, it, expect, vi } from 'vitest';
   // or globals: true in the config and "types": ["vitest/globals"] in tsconfig.json
   ```

4. **Rename the API:** `jest.fn`/`spyOn`/`mock` → `vi.*`. Behaviour differences (mock hoisting, `mockReset`, module factories) are in `testing-plugin:vitest-testing`.

5. **Update package.json scripts:**
   ```json
   {
     "scripts": {
       "test": "vitest run",
       "test:watch": "vitest"
     }
   }
   ```


### unittest to pytest (Python)

1. **Install pytest:**
   ```bash
   uv add --group dev pytest pytest-cov
   ```

2. **Convert test files:**
   ```python
   # Before (unittest)
   import unittest
   class TestExample(unittest.TestCase):
       def test_something(self):
           self.assertEqual(1, 1)

   # After (pytest)
   def test_something():
       assert 1 == 1
   ```

3. **Convert assertions:**
   - `self.assertEqual(a, b)` -> `assert a == b`
   - `self.assertTrue(x)` -> `assert x`
   - `self.assertRaises(Error)` -> `with pytest.raises(Error):`

---

## configure-pre-commit

# /configure:pre-commit

Check and configure pre-commit hooks against project standards.


## Execution

Execute this pre-commit compliance check:


### Step 1: Detect project type

1. Read `.project-standards.yaml` for `project_type` field if it exists
2. If not found, auto-detect:
   - **infrastructure**: Has `terraform/`, `helm/`, `argocd/`, or `*.tf` files
   - **frontend**: Has `package.json` with vue/react dependencies
   - **typescript**: Has any other `package.json` (`node` in an older standards file means the same). Use the frontend template without `helmlint`
   - **python**: Has `pyproject.toml` or `requirements.txt`
3. Apply `--type` flag override if provided


### Step 2: Check configuration file

1. If `.pre-commit-config.yaml` is missing: report FAIL, offer to create from template
2. If it exists: read and parse the configuration


### Step 3: Verify hook versions against latest releases

**CRITICAL**: Take the latest revs from the tool, not from a pinned list or memory. After writing or auditing the config, run `pre-commit autoupdate`, then `pre-commit validate-config .pre-commit-config.yaml`. A new config written from a template with older revs moved `pre-commit-hooks` v5.0.0 to v6.0.0, `conventional-pre-commit` v4.3.0 to v4.5.0 and `actionlint` v1.7.7 to v1.7.12 in one run.

`autoupdate` takes the newest tag **reachable from the hook repo's default branch** (git describe on its HEAD), not the newest release. A release tagged off a side branch is invisible to it, so it can propose a *downgrade*: gitleaks v8.30.1 is not on gitleaks' `master`, and autoupdate turns a current `v8.30.1` into `v8.30.0`. It also proposes pre-releases (helm-docs v1.16.1 → v1.17.0-rc1). Reject every proposed rev that is older than the one in the config or a pre-release, and keep the current rev.

`autoupdate` cannot resolve a `repo: local` hook; read a local hook's version from where it is pinned (for a Biome hook, `package.json`). Use WebSearch or WebFetch on a hook repo's releases page only when `autoupdate` fails for it. For `--check-only`, run it on a copy (`cp .pre-commit-config.yaml /tmp/pc.yaml && pre-commit autoupdate --config /tmp/pc.yaml`, then `diff .pre-commit-config.yaml /tmp/pc.yaml`), so the audit writes nothing.


### Step 4: Analyze compliance

Compare existing configuration against the project standards in :

**Required Base Hooks (All Projects):**
- `pre-commit-hooks` v5.0.0+ with: trailing-whitespace, end-of-file-fixer, check-yaml, check-json, check-merge-conflict, check-added-large-files
- `conventional-pre-commit` v4.3.0+ with commit-msg stage
- `default_install_hook_types` listing `pre-commit` and `commit-msg`, plus `default_stages: [pre-commit]` whenever `commit-msg` is installed. Flag a missing `default_stages` as WARN: without it every unstaged file hook runs at both installed stages, so each commit runs the hook list twice

**Frontend-specific:**
- `biome` (pre-commit) v2.0.0+, `rev` equal to the version in `package.json` and no `additional_dependencies`; or a local hook that runs the `package.json` version
- `helmlint` (if helm/ directory exists)

**Infrastructure-specific:**
- `tflint`, `helmlint` (gruntwork v0.1.29+)
- `actionlint` v1.7.7+
- `helm-docs` v1.14.2+
- `gitleaks` v8.22.1+

**Python-specific:**
- `ruff-pre-commit` v0.11.10+ (ruff-check, ruff-format; the `ruff` id is a legacy alias of `ruff-check`)
- `gitleaks` v8.22.1+


### Step 5: Generate compliance report

Print a report in this format:

```
Pre-commit Compliance Report
================================
Project Type: [type] ([detected|override])
Config File: .pre-commit-config.yaml ([found|missing])

Hook Status:
  [hook-name]     [version]   [PASS|WARN|FAIL] ([details])

Hook Types:
  default_install_hook_types  [pre-commit, commit-msg]  [PASS|FAIL]
  default_stages              [pre-commit]              [PASS|WARN] (missing: file hooks run twice per commit)

Outdated Hooks:
  - [hook]: [current] -> [standard]

Overall: [N] issues found
```


### Step 6: Apply fixes (if requested)

If `--fix` flag is set or user confirms:

1. **Missing config file**: Create from standard template for detected project type
2. **Missing hooks**: Add required hooks with standard versions
3. **Outdated versions**: Update `rev:` values to standard versions
4. **Missing hook types**: Add `default_install_hook_types` with `pre-commit` and `commit-msg`, and `default_stages: [pre-commit]` beside it. Keep the explicit `stages: [commit-msg]` on conventional-pre-commit or commitizen hooks

After modification, run `pre-commit install --install-hooks`. `default_install_hook_types` makes that one command install both hook types; see  for why `default_stages` is needed.


### Step 7: Update standards tracking

Update or create `.project-standards.yaml`:

```yaml
standards_version: "2025.1"
project_type: "[detected]"
last_configured: "[timestamp]"
components:
  pre-commit: "2025.1"
checked:
  pre-commit: "[YYYY-MM-DD]"
```


## Error Handling

- **No git repository**: Write the config, but `pre-commit install` and `pre-commit run` fail outside a git repository; tell the user to initialise one first
- **Invalid YAML**: Report parse error, offer to replace with template
- **Unknown hook repos**: Skip (do not remove custom hooks)
- **Permission errors**: Report and suggest manual fix


# configure-pre-commit Reference

Canonical hook list, pinned versions, per-project-type configurations, and
compliance conventions. (Absorbed the former `pre-commit-standards`
reference skill.)


## Version: 2025.1

Standard pre-commit configuration for repository compliance.


## Standard Versions (2025.1)

| Hook | Version | Purpose |
|------|---------|---------|
| pre-commit-hooks | v6.0.0 | Core hooks (trailing-whitespace, check-yaml, etc.) |
| conventional-pre-commit | v4.4.0 | Conventional commit message validation |
| biome | v2.6.11 | Code formatting and linting (JS, TS, JSON) |
| gruntwork pre-commit | v0.1.30 | helmlint, tflint (infrastructure only) |
| actionlint | v1.7.12 | GitHub Actions validation (infrastructure only) |
| helm-docs | v1.16.1 | Helm documentation (infrastructure only) |
| gitleaks | v8.30.1 | Secret scanning (recommended) |


## Project Type Configurations


### Frontend App (Vue/React)

Required hooks for frontend applications:

```yaml
default_install_hook_types:
  - pre-commit
  - commit-msg
default_stages: [pre-commit]

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        exclude: ^(helm/templates/|skaffold/|k8s/).*\.ya?ml$
      - id: check-json
        exclude: tsconfig\.json$
      - id: check-added-large-files
        args: ['--maxkb=1000']
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v4.5.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]

  - repo: https://github.com/biomejs/pre-commit
    rev: v2.6.11
    hooks:
      - id: biome-check # the tag installs the Biome of the same number

  # Optional: If project has Helm charts
  - repo: https://github.com/gruntwork-io/pre-commit
    rev: v0.1.30
    hooks:
      - id: helmlint
        files: ^helm/
```


### Infrastructure Repository

Required hooks for infrastructure (Terraform, Helm, ArgoCD):

```yaml
default_install_hook_types:
  - pre-commit
  - commit-msg
default_stages: [pre-commit]

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        args: [--allow-multiple-documents]
        exclude: argocd/.*templates/|helm/[^/]+/templates/
      - id: check-json
      - id: check-merge-conflict
      - id: check-symlinks
      - id: check-toml
      - id: check-added-large-files

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v4.5.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]

  - repo: https://github.com/gruntwork-io/pre-commit
    rev: v0.1.30
    hooks:
      - id: tflint
      - id: helmlint

  - repo: https://github.com/rhysd/actionlint
    rev: v1.7.12
    hooks:
      - id: actionlint

  - repo: https://github.com/norwoodj/helm-docs
    rev: v1.16.1
    hooks:
      - id: helm-docs
        args:
          - --chart-search-root=helm

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```


### Python Service

Required hooks for Python projects:

```yaml
default_install_hook_types:
  - pre-commit
  - commit-msg
default_stages: [pre-commit]

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-toml
      - id: check-added-large-files
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v4.5.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.8
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```


## Compliance Checking


### Required Base Hooks (All Projects)

Every repository MUST have these hooks:

1. **pre-commit-hooks** (v6.0.0+)
   - `trailing-whitespace`
   - `end-of-file-fixer`
   - `check-yaml`
   - `check-json`
   - `check-merge-conflict`
   - `check-added-large-files`

2. **conventional-pre-commit** (v4.4.0+)
   - `conventional-pre-commit` in `commit-msg` stage

3. **Hook-type settings**
   - `default_install_hook_types` lists `pre-commit` and `commit-msg`
   - `default_stages: [pre-commit]` is set whenever `commit-msg` is installed
     (WARN when missing: every file hook runs twice per commit)


### Status Levels

| Status | Meaning |
|--------|---------|
| PASS | Hook present with compliant version |
| WARN | Hook present but version outdated |
| FAIL | Required hook missing |
| SKIP | Hook not applicable for project type |


### Version Comparison

When checking versions:
- Exact match or newer: PASS
- Older by patch version: WARN (functional but should update)
- Missing entirely: FAIL (must add)


## Exclusion Patterns


### Frontend Apps

Exclude Kubernetes/Helm templates from YAML checks:

```yaml
exclude: ^(helm/templates/|skaffold/|k8s/).*\.ya?ml$
```


### Infrastructure

Exclude ArgoCD and Helm templates:

```yaml
exclude: argocd/.*templates/|helm/[^/]+/templates/
```


### Python

No special exclusions needed for standard Python projects.


## Installation

After configuring `.pre-commit-config.yaml`:

```bash
pre-commit install --install-hooks
```

`default_install_hook_types` makes that one command install both the
`pre-commit` and `commit-msg` hook types; `--install-hooks` also builds the hook
environments up front. Without `default_install_hook_types`, plain
`pre-commit install` installs only the `pre-commit` type and commit-msg hooks
never run.


### Why `default_stages: [pre-commit]`

A hook with no `stages` key runs at every installed stage. Once the
`commit-msg` type is installed, every file hook (whitespace fixers,
`check-yaml`, `gitleaks`, …) runs twice per commit, once at pre-commit and again
at commit-msg, which doubles the time and prints the hook list twice.
`default_stages: [pre-commit]` confines unstaged hooks to the pre-commit stage;
the message hooks keep their explicit `stages: [commit-msg]`. Write it whenever
`commit-msg` is among the installed hook types (observed with pre-commit 4.6.2
and pre-commit-hooks v6.0.0, #2824).


## Updating

To update all hooks to latest versions:

```bash
pre-commit autoupdate
```

Then verify versions match project standards. `autoupdate` skips `repo: local`
hooks and accepts `--config <file>`, so an audit can run it on a copy and diff
without touching the real config.


## Gitleaks and documentation placeholders

gitleaks' default `curl-auth-header` rule matches an API-key header in a docs
`curl` example, so a README or usage page with a placeholder key blocks the
commit that adds it (three hits on one `docs/usage.md`). Allowlist the
placeholder string, not the file, so a real key in the same file is still caught:

```toml

# .gitleaks.toml
[extend]
useDefault = true

[allowlist]
description = "Documentation placeholders, not credentials"
regexes = ['''YOUR_API_KEY''', '''your_api_key''']
```

`gitleaks git --staged -c .gitleaks.toml` reports `no leaks found` with
this file and exits 1 without it. The pre-commit hook scans staged changes, so a
placeholder committed before the hook existed surfaces only when a later commit
touches that text.


## First commit after adding hooks

`trailing-whitespace` and `end-of-file-fixer` rewrite every file a commit
touches, not just the changed lines. The first commit that stages an old file
fails with "files were modified by this hook"; `git add -- <paths>` the rewrite
and commit again. Expect the whole-file diff, and expect it to conflict with
another open PR that edits the same file.

---

## configure-workflows

# /configure:workflows

Check and configure GitHub Actions CI/CD workflows against project standards.


## Execution

Execute this GitHub Actions workflow configuration check:


### Step 1: Fetch latest action versions

Verify latest versions before reporting outdated actions:

1. `actions/checkout` - [releases](https://github.com/actions/checkout/releases)
2. `actions/setup-node` - [releases](https://github.com/actions/setup-node/releases)
3. `actions/cache` - [releases](https://github.com/actions/cache/releases)
4. `docker/setup-buildx-action` - [releases](https://github.com/docker/setup-buildx-action/releases)
5. `docker/build-push-action` - [releases](https://github.com/docker/build-push-action/releases)
6. `docker/login-action` - [releases](https://github.com/docker/login-action/releases)
7. `docker/metadata-action` - [releases](https://github.com/docker/metadata-action/releases)
8. `reproducible-containers/buildkit-cache-dance` - [releases](https://github.com/reproducible-containers/buildkit-cache-dance/releases)
9. `googleapis/release-please-action` - [releases](https://github.com/googleapis/release-please-action/releases)

Use WebSearch or WebFetch to verify current versions.


### Step 2: Detect project type and list workflows

1. Check for `.github/workflows/` directory
2. List all workflow files (*.yml, *.yaml)
3. Categorize workflows by purpose (container build, test, release, renovate)
4. Read the repo owner from `git remote get-url origin`. An owner of `laurigates` means the account-wide `laurigates-renovate` App autodiscovers the repo and already runs Renovate for it

Determine required workflows based on project type:

| Project Type | Required Workflows |
|--------------|-------------------|
| Frontend | container-build†, release-please (optional: claude-auto-fix) |
| Python | container-build†, release-please, test (optional: claude-auto-fix) |
| Infrastructure | release-please (optional: docs, claude-auto-fix) |

† Only when a `Dockerfile` or `Containerfile` exists: a PyPI, `uvx`, npm or static-host project has nothing to build.

Renovate is not a per-project-type requirement; where it runs depends on the repo owner (see the Renovate Workflow Checks table). A repo the `laurigates-renovate` App covers needs no Renovate workflow at all. A repo in an org the App does not cover gets the reusable Renovate caller from .


### Step 3: Analyze workflow compliance

**Container Build Workflow Checks:**

| Check | Standard | Severity |
|-------|----------|----------|
| checkout action | v7 | WARN if older |
| build-push action | v7 | WARN if older |
| Multi-platform | amd64 + arm64 | WARN if missing |
| Registry | GHCR (ghcr.io) | INFO |
| Caching | GHA cache enabled | WARN if missing |
| Permissions | Explicit | WARN if missing |
| `id-token: write` | Only for keyless signing (cosign, `actions/attest`); BuildKit provenance/SBOM do not need it | WARN if a signing step lacks it |
| Cache scope | Explicit `scope=` when multiple build jobs | WARN if missing |
| Dead metadata tags | No `type=schedule` without schedule trigger | INFO |
| Semver regex escaping | Dots escaped in `type=match` patterns (`\d+\.\d+`) | WARN if unescaped |
| Hardcoded image names | Derive from `${{ github.repository }}` | INFO if hardcoded |
| Digest output | Capture `build-push` digest via `id:` for traceability | INFO if missing |
| Job summary | Write image/digest/tags to `$GITHUB_STEP_SUMMARY` | INFO if missing |
| Duplicated job conditions | Identical `if:` on sibling jobs; suggest gate job | INFO |

**Release Please Workflow Checks:**

| Check | Standard | Severity |
|-------|----------|----------|
| Action version | v5 | WARN if older |
| Token | App token (`create-github-app-token`) or MY_RELEASE_PLEASE_TOKEN | WARN if GITHUB_TOKEN |
| Permissions | `contents: write`, `pull-requests: write` for a `GITHUB_TOKEN` or PAT step; `contents: read` for an App token (`GITHUB_TOKEN` unused) | FAIL if a `GITHUB_TOKEN`/PAT step lacks them |

**Test Workflow Checks:**

| Check | Standard | Severity |
|-------|----------|----------|
| Node version | A supported LTS line: 24 or 26 (22 is maintenance-only until April 2027) | WARN if older |
| Linting | npm run lint | WARN if missing |
| Type check | npm run typecheck | WARN if missing |
| Coverage | Coverage upload | INFO |

**Renovate Workflow Checks:**

Decide coverage first, from the owner read in Step 2:

| Repo owner | Per-repo Renovate workflow | Verdict |
|------------|----------------------------|---------|
| `laurigates` (App-covered) | Absent | PASS — the `laurigates-renovate` App runs Renovate |
| `laurigates` (App-covered) | Present (`renovatebot/github-action` or a reusable Renovate caller) | WARN: duplicate Renovate identity — two dependency dashboards contend on the same `renovate/*` branches; recommend removing the workflow |
| Any other org | Absent | INFO — recommend the reusable caller |
| Any other org | Present | Run the per-repo checks |

Per-repo checks, only for a repo the App does not cover:

| Check | Standard | Severity |
|-------|----------|----------|
| RENOVATE_REPOSITORIES env var | Must be set (`${{ github.repository }}`) | FAIL if missing |
| checkout action | v7 | WARN if older |
| renovatebot/github-action | Full version (e.g., v48.0.4), not major tag | WARN if major-only |
| Uses reusable workflow | Preferred (except infrastructure) | INFO if standalone |

**Claude Auto-Fix Workflow Checks (if present):**

| Check | Standard | Severity |
|-------|----------|----------|
| workflow_run trigger | Monitors at least one workflow | WARN if misconfigured |
| Loop prevention | Skips fix(auto): commits | FAIL if missing |
| Fork guard | `workflow_run.head_repository.full_name == github.repository` in the job `if:` | WARN if missing |
| Deduplication | Caps open auto-fix PRs, counted by `headRefName` prefix (`--search "head:auto-fix/"` finds none) | WARN if missing |
| Claude Code Action | anthropics/claude-code-action@v1 | WARN if older |
| OAuth token | CLAUDE_CODE_OAUTH_TOKEN secret | FAIL if missing |
| Permissions | Minimal required set | WARN if excessive |


### Step 4: Generate compliance report

Print a formatted compliance report showing workflow status, per-workflow check results, and missing workflows.

If `--check-only` is set, stop here.

For the report format, see .


### Step 5: Apply configuration (if --fix or user confirms)

1. **Missing workflows**: Create from standard templates
2. **Outdated actions**: Update version numbers
3. **Missing multi-platform**: Add platforms to build-push
4. **Missing caching**: Add GHA cache configuration
5. **Duplicate Renovate identity**: Delete the per-repo Renovate workflow only after the user confirms, since `--fix` never removes a workflow on its own

For standard templates (container build, test workflow), see .


### Step 6: Update standards tracking

Update `.project-standards.yaml`:

```yaml
components:
  workflows: "2025.1"
checked:
  workflows: "[YYYY-MM-DD]"
```


# configure-workflows Reference


## Compliance Report Format

```
GitHub Workflows Compliance Report
======================================
Project Type: frontend (detected)
Workflows Directory: .github/workflows/ (found)

Workflow Status:
  container-build.yml   [PASS | MISSING | N/A (no Dockerfile)]
  release-please.yml    [PASS | MISSING]
  test.yml              [PASS | MISSING]

container-build.yml Checks:
  checkout              v7              [PASS | OUTDATED]
  build-push-action     v7              [PASS | OUTDATED]
  Multi-platform        amd64,arm64     [PASS | MISSING]
  Caching               GHA cache       [PASS | MISSING]
  Permissions           Explicit        [PASS | MISSING]

release-please.yml Checks:
  Action version        v5              [PASS | OUTDATED]
  Token                 App / PAT       [PASS | WRONG TOKEN]
  Permissions           per token       [PASS | MISSING (GITHUB_TOKEN/PAT only)]

Renovate:
  Owner                 laurigates      [App-covered | not covered]
  Per-repo workflow     renovate.yml    [PASS (absent) | WARN duplicate Renovate identity]

Missing Workflows:
  - test.yml (recommended for frontend projects)

Overall: X issues found
```


## Container Build Template

```yaml
name: "Container: Build"

on:
  push:
    branches: [main]
    tags:
      - 'v*.*.*'
      - '*-v*.*.*'   # release-please component tags, matched by type=match below
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  # Derive from repository — avoids hardcoded image names
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v7.0.1

      - uses: docker/setup-buildx-action@v4.4.1

      - uses: docker/login-action@v4.8.0
        if: github.event_name != 'pull_request'
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v6.2.0
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha
            # For release-please component tags: {component}-v{version}
            # Escape dots in semver regex for correct matching
            type=match,pattern=.*-v(\d+\.\d+\.\d+),group=1
            type=match,pattern=.*-v(\d+\.\d+),group=1
            type=match,pattern=.*-v(\d+),group=1

      - id: build-push
        uses: docker/build-push-action@v7.4.0
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          # Provenance and SBOM only on tagged releases (saves ~30s otherwise)
          provenance: ${{ startsWith(github.ref, 'refs/tags/') && 'mode=max' || 'false' }}
          sbom: ${{ startsWith(github.ref, 'refs/tags/') }}

      - name: Job summary
        if: always()
        run: |
          echo "## Container Build" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Image**: \`${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Digest**: \`${{ steps.build-push.outputs.digest }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Tags**:" >> "$GITHUB_STEP_SUMMARY"
          echo '${{ steps.meta.outputs.tags }}' | while read -r tag; do
            echo "  - \`$tag\`" >> "$GITHUB_STEP_SUMMARY"
          done
```


### Multi-Job Cache Scope

When a workflow has multiple build jobs (e.g., app + db-init), use explicit `scope=` to prevent cache collisions:

```yaml

# Job 1: main image
cache-from: type=gha,scope=app
cache-to: type=gha,mode=max,scope=app


# Job 2: secondary image
cache-from: type=gha,scope=db-init
cache-to: type=gha,mode=max,scope=db-init
```


### BuildKit Cache Dance (Optional)

For persisting BuildKit `--mount=type=cache` mounts across CI runs:

```yaml
- name: Cache BuildKit mounts
  id: cache
  uses: actions/cache@v6.1.0
  with:
    path: buildkit-cache
    key: ${{ runner.os }}-buildkit-${{ hashFiles('package.json', 'bun.lock') }}
    restore-keys: |
      ${{ runner.os }}-buildkit-

- name: Inject BuildKit cache mounts
  uses: reproducible-containers/buildkit-cache-dance@v3.4.0
  with:
    cache-map: |
      {
        "dep-cache": {
          "target": "/root/.cache",
          "id": "dep-cache"
        }
      }
    skip-extraction: ${{ steps.cache.outputs.cache-hit }}
```


## Test Workflow Template (Node)

```yaml
name: "Test: Suite"

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1

      - uses: actions/setup-node@v7.2.0
        with:
          node-version: '26'
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:coverage
```


## Renovate Caller Workflow Template

Only for a repo whose org the account-wide `laurigates-renovate` App does not
cover, such as `ForumViriumHelsinki`. A `laurigates/*` repo gets Renovate from
the App, and adding this caller there creates a duplicate Renovate identity: a
second dependency dashboard and a second runner contending on the same
`renovate/*` branches.

```yaml
name: "Renovate: Run"

on:
  schedule:
    - cron: '0 * * * *'
  workflow_dispatch:
    inputs:
      dryRun:
        description: 'Dry run mode'
        required: false
        default: 'false'
        type: choice
        options:
          - 'false'
          - 'full'
          - 'lookup'
      logLevel:
        description: 'Log level'
        required: false
        default: 'info'
        type: choice
        options:
          - info
          - debug
          - warn

jobs:
  renovate:
    uses: ForumViriumHelsinki/.github/.github/workflows/reusable-renovate.yml@main
    with:
      log-level: ${{ inputs.logLevel || 'info' }}
      dry-run: ${{ inputs.dryRun || 'false' }}
    secrets: inherit
```


## Claude Auto-Fix Workflow Template

```yaml
name: "Auto-fix: CI failures"

on:
  workflow_run:
    # Customize: the exact `name:` of each CI workflow to monitor for failures
    workflows: ["Test: Suite"]
    types: [completed]

  # Manual trigger for testing — provide the failed run ID
  workflow_dispatch:
    inputs:
      run_id:
        description: "Failed workflow run ID to analyze"
        required: true
        type: string

concurrency:
  group: auto-fix-${{ github.event.workflow_run.head_branch || github.ref_name }}
  cancel-in-progress: false

jobs:
  auto-fix:
    name: Analyze and fix CI failure
    runs-on: ubuntu-latest
    timeout-minutes: 30

    # Only run on failures, skip auto-fix commits (loop prevention) and runs from
    # forks: workflow_run has a write token and secrets, and a fork controls the logs
    if: >
      (github.event_name == 'workflow_dispatch') ||
      (
        github.event.workflow_run.conclusion == 'failure' &&
        github.event.workflow_run.head_repository.full_name == github.repository &&
        !startsWith(github.event.workflow_run.head_commit.message, 'fix(auto):')
      )

    permissions:
      contents: write
      pull-requests: write
      issues: write
      actions: read
      checks: read
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7.0.1
        with:
          ref: ${{ github.event.workflow_run.head_branch || github.ref }}
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}

      # -- Project setup --
      # Add your project-specific setup steps here:
      # - Language runtime (actions/setup-node, actions/setup-python, etc.)
      # - Package manager (npm ci, pip install, etc.)
      # - Code generation or build prerequisites
      #
      # Examples:
      #   - uses: actions/setup-node@v7.2.0
      #     with:
      #       node-version: '26'
      #   - run: npm ci

      - name: Gather failure context
        id: context
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          CI_CONTEXT_DIR: ${{ runner.temp }}/ci-failure-context
        run: |
          # Determine which run to analyze
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            RUN_ID="${{ inputs.run_id }}"
          else
            RUN_ID="${{ github.event.workflow_run.id }}"
          fi
          echo "run_id=${RUN_ID}" >> "$GITHUB_OUTPUT"

          # Get run metadata
          WORKFLOW_NAME=$(gh run view "${RUN_ID}" --json workflowName -q '.workflowName')
          HEAD_BRANCH=$(gh run view "${RUN_ID}" --json headBranch -q '.headBranch')
          HEAD_SHA=$(gh run view "${RUN_ID}" --json headSha -q '.headSha')
          RUN_URL=$(gh run view "${RUN_ID}" --json url -q '.url')
          echo "workflow_name=${WORKFLOW_NAME}" >> "$GITHUB_OUTPUT"
          echo "head_branch=${HEAD_BRANCH}" >> "$GITHUB_OUTPUT"
          echo "head_sha=${HEAD_SHA}" >> "$GITHUB_OUTPUT"
          echo "run_url=${RUN_URL}" >> "$GITHUB_OUTPUT"

          # Check for associated PR
          PR_NUMBER=$(gh pr list --head "${HEAD_BRANCH}" --json number -q '.[0].number // empty' 2>/dev/null || echo "")
          echo "pr_number=${PR_NUMBER}" >> "$GITHUB_OUTPUT"
          if [ -n "${PR_NUMBER}" ]; then
            echo "is_pr=true" >> "$GITHUB_OUTPUT"
          else
            echo "is_pr=false" >> "$GITHUB_OUTPUT"
          fi

          # Save failure logs to runner temp directory
          mkdir -p "${CI_CONTEXT_DIR}"
          echo "context_dir=${CI_CONTEXT_DIR}" >> "$GITHUB_OUTPUT"

          gh run view "${RUN_ID}" --log-failed 2>/dev/null \
            | tail -c 65536 > "${CI_CONTEXT_DIR}/failure-logs.txt"

          gh run view "${RUN_ID}" --json jobs \
            -q '.jobs[] | select(.conclusion == "failure") | "Job: \(.name)\nStatus: \(.conclusion)\nSteps:\n" + ([.steps[] | select(.conclusion == "failure") | "  - \(.name): \(.conclusion)"] | join("\n"))' \
            > "${CI_CONTEXT_DIR}/failed-jobs.txt"

          cat > "${CI_CONTEXT_DIR}/metadata.txt" <<EOF
          Workflow: ${WORKFLOW_NAME}
          Branch: ${HEAD_BRANCH}
          Commit: ${HEAD_SHA}
          Run URL: ${RUN_URL}
          Run ID: ${RUN_ID}
          PR Number: ${PR_NUMBER:-none}
          EOF

          echo "Failure context saved to ${CI_CONTEXT_DIR}/"

      - name: Check for existing auto-fix attempts
        id: dedup
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # Filter by branch prefix here: a search for `head:auto-fix/` does not
          # match branches that only start with it, so the cap would never apply
          EXISTING_PRS=$(gh pr list \
            --state open \
            --limit 200 \
            --json headRefName \
            -q '[.[] | select(.headRefName | startswith("auto-fix/"))] | length')

          if [ "${EXISTING_PRS}" -gt "2" ]; then
            echo "skip=true" >> "$GITHUB_OUTPUT"
            echo "::warning::Skipping auto-fix: ${EXISTING_PRS} auto-fix PRs already open"
          else
            echo "skip=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Run Claude auto-fix analysis
        if: steps.dedup.outputs.skip != 'true'
        uses: anthropics/claude-code-action@v1.0.298
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}

          additional_permissions: |
            actions: read
            checks: read

          prompt: |
            ## CI Failure Auto-Fix Task

            A CI workflow has failed and you need to analyze and potentially fix the issue.

            ### Failure Context

            - **Workflow**: ${{ steps.context.outputs.workflow_name }}
            - **Branch**: ${{ steps.context.outputs.head_branch }}
            - **Commit**: ${{ steps.context.outputs.head_sha }}
            - **Run URL**: ${{ steps.context.outputs.run_url }}
            - **Run ID**: ${{ steps.context.outputs.run_id }}
            - **Is PR**: ${{ steps.context.outputs.is_pr }}
            - **PR Number**: ${{ steps.context.outputs.pr_number }}

            ### Step 0: Read the failure logs

            IMPORTANT: Start by reading these files to understand what failed:
            1. Read `${{ steps.context.outputs.context_dir }}/failed-jobs.txt` for failed job/step summary
            2. Read `${{ steps.context.outputs.context_dir }}/failure-logs.txt` for detailed output

            ### Step 1: Analyze the failure

            After reading the logs:
            - Identify the root cause of the failure
            - Categorize: lint, type error, test failure, build error, infrastructure, external dependency
            - Determine if this is auto-fixable or requires human intervention

            ### Step 2: Decide on action

            Auto-fixable failures:
            - Lint or formatting errors
            - Import errors (missing/incorrect/unused imports)
            - Type errors with straightforward fixes
            - Test failures where expectations need updating for intentional changes
            - Simple build errors (missing regeneration, config typos)
            - Dependency issues fixable by updating lockfile

            NOT auto-fixable (open issue instead):
            - Complex business logic bugs requiring design decisions
            - External service/infrastructure failures
            - Flaky tests with non-deterministic behavior
            - Security vulnerabilities requiring architectural changes
            - Multiple interrelated failures across many unrelated files
            - Missing secrets or environment variable configuration
            - Failures in CI workflow configuration itself
            - Ambiguous or unclear failure cause

            ### Step 3A: If auto-fixable — Fix and create PR

            1. Create branch: `auto-fix/${{ steps.context.outputs.head_branch }}-${{ steps.context.outputs.run_id }}`
            2. Make the necessary code changes
            3. Run the project's lint, type check, test, and build commands to verify
            4. Commit: `fix(auto): {concise description}`
            5. Push and create PR with `gh pr create`:
               - Title: `fix(auto): {description}` (under 70 chars)
               - Base: `${{ steps.context.outputs.head_branch }}`
               - Body: summary, changes, link to failed run, verification, "Automated fix — review before merging."
            6. If PR failure (is_pr == true), comment on PR #${{ steps.context.outputs.pr_number }}

            ### Step 3B: If NOT auto-fixable — Open an issue

            Create issue with `gh issue create`:
            - Title: `CI failure: {workflow name} on {branch}` (under 70 chars)
            - Labels: `bug,ci-failure` (leave out any the repo does not have; `gh issue create` fails on an unknown label)
            - Body: failure summary, root cause, link to run, suggested approach, why not auto-fixed

            If PR failure, comment on PR #${{ steps.context.outputs.pr_number }} with issue link.

            ### Constraints (this run is unattended — nobody can answer a question, so act on these rather than asking)

            - No force-push or history rewrite: the branch may already be checked out by a reviewer, and a rewrite destroys their view of what failed.
            - Leave `.github/workflows/` alone: the token this job runs with cannot push workflow-file changes, and those files need a human change anyway.
            - No new dependencies unless the failure is literally a missing one: a dependency added by a bot lands unreviewed in the lockfile.
            - Fix only what the failing job reported. Note any unrelated bug you notice in the PR body as a follow-up instead of changing it.
            - Follow the project conventions in CLAUDE.md.
            - When you are unsure the fix is right, open the issue (Step 3B) and stop.

          # opus is an alias for the current Opus generation; set --effort explicitly — it is the cost lever and the harness default is high.
          claude_args: |
            --model opus
            --effort low
            --allowedTools "Edit,Write,Read,Glob,Grep,Bash(npm:*),Bash(npx:*),Bash(yarn:*),Bash(pnpm:*),Bash(bun:*),Bash(bunx:*),Bash(pip:*),Bash(python:*),Bash(cargo:*),Bash(go:*),Bash(make:*),Bash(just:*),Bash(git status:*),Bash(git diff:*),Bash(git log:*),Bash(git show:*),Bash(git branch:*),Bash(git add:*),Bash(git commit:*),Bash(git push:*),Bash(git switch:*),Bash(git checkout -b:*),Bash(gh issue create:*),Bash(gh issue list:*),Bash(gh issue comment:*),Bash(gh pr create:*),Bash(gh pr list:*),Bash(gh pr comment:*),Bash(gh pr view:*),Bash(gh run view:*),Bash(gh run list:*),Bash(ls:*),Bash(find:*),Bash(grep:*),Bash(cat:*)"
            --max-turns 50
```

---

## configure-coverage

# /configure:coverage

Check and configure code coverage thresholds and reporting for test frameworks.


## Execution

Execute this code coverage compliance check:


### Step 1: Detect test framework and coverage configuration

Check for framework indicators:

| Indicator | Framework | Coverage Tool |
|-----------|-----------|---------------|
| `vitest.config.*` with coverage | Vitest | @vitest/coverage-v8 |
| `jest.config.*` with coverage | Jest | Built-in |
| `pyproject.toml` [tool.coverage] | pytest | pytest-cov |
| `Cargo.toml`, and `llvm-cov` in CI or `.cargo/config.toml` | Rust | cargo-llvm-cov |

Use WebSearch or WebFetch to verify latest versions of coverage tools before configuring.


### Step 2: Analyze current coverage state

For the detected framework, check configuration completeness:

**Vitest:**
- [ ] Coverage provider configured (`v8` or `istanbul`)
- [ ] Coverage reporters configured (`text`, `json`, `html`, `lcov`)
- [ ] Thresholds set for lines, functions, branches, statements
- [ ] `include` set to the source files
- [ ] Output directory specified

**Jest:**
- [ ] `collectCoverage` enabled
- [ ] `coverageProvider` set (`v8` or `babel`)
- [ ] `collectCoverageFrom` patterns configured
- [ ] `coverageThreshold` configured (singular; the plural is ignored with a warning)
- [ ] `coverageReporters` configured

**pytest:**
- [ ] `pytest-cov` installed
- [ ] `[tool.coverage.run]` section exists
- [ ] `[tool.coverage.report]` section exists
- [ ] Coverage threshold configured (`--cov-fail-under`)

**Rust (cargo-llvm-cov):**
- [ ] `cargo-llvm-cov` installed
- [ ] Threshold enforced (`--fail-under-lines`)
- [ ] HTML/LCOV output configured


### Step 3: Generate compliance report

Print a formatted compliance report:

```
Code Coverage Compliance Report
================================
Project: [name]
Framework: [Vitest 5.x | pytest 9.x | cargo-llvm-cov 0.x]

Coverage Configuration:
  Provider                @vitest/coverage-v8        [CONFIGURED | MISSING]
  Reporters               text, json, html, lcov     [ALL | PARTIAL]
  Output directory        coverage/                  [CONFIGURED | DEFAULT]
  Include                 src/**                     [CONFIGURED | MISSING]

Thresholds:
  Lines                   80%                        [PASS | LOW | NOT SET]
  Branches                80%                        [PASS | LOW | NOT SET]
  Functions               80%                        [PASS | LOW | NOT SET]
  Statements              80%                        [PASS | LOW | NOT SET]

CI/CD Integration:
  Coverage upload         codecov/coveralls          [CONFIGURED | MISSING]
  Artifact upload         coverage reports           [CONFIGURED | MISSING]

Overall: [X issues found]
```

If `--check-only`, stop here.


### Step 4: Configure coverage (if --fix or user confirms)

Apply coverage configuration based on detected framework. Use templates from :

1. **Install coverage provider** (e.g., `@vitest/coverage-v8`, `pytest-cov`)
2. **Update config file** with thresholds, reporters, exclusions
3. **Add scripts** to package.json or pyproject.toml
4. **Configure CI/CD** with Codecov upload and artifact storage


### Step 5: Update standards tracking

Update `.project-standards.yaml`:

```yaml
standards_version: "2025.1"
last_configured: "[timestamp]"
components:
  coverage: "2025.1"
  coverage_threshold: 80
  coverage_provider: "[v8|istanbul|pytest-cov|llvm-cov]"
  coverage_reporters: ["text", "json", "html", "lcov"]
  coverage_ci: "codecov"
checked:
  coverage: "[YYYY-MM-DD]"
```


### Step 6: Print final report

Print a summary of changes applied, scripts added, and next steps for verifying coverage.

For detailed configuration templates, see .


## Examples

```bash

# Check compliance and offer fixes
/configure:coverage


# Check only, no modifications
/configure:coverage --check-only


# Auto-fix with custom threshold
/configure:coverage --fix --threshold 90
```


## Error Handling

- **No test framework detected**: Suggest running `/configure:tests` first
- **Coverage provider missing**: Offer to install
- **Invalid threshold**: Reject values <0 or >100
- **CI token missing**: Warn about Codecov/Coveralls setup


# Coverage Configuration Reference

Detailed configuration templates for code coverage tools.


## Vitest Coverage Configuration


### Install Coverage Provider

```bash
npm install --save-dev @vitest/coverage-v8

# or for Istanbul
npm install --save-dev @vitest/coverage-istanbul
```


### `vitest.config.ts` Template

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',

      reporter: [
        'text',           // Console output
        'json',           // JSON report for tools
        'html',           // HTML report for browsing
        'lcov',           // LCOV for CI/CD (codecov, coveralls)
      ],

      reportsDirectory: './coverage',

      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },

      // Load-bearing: pins the denominator to source files (see below)
      include: ['src/**/*.{js,ts,jsx,tsx}'],

      // Test files are left out by themselves
      exclude: ['**/*.d.ts', '**/types/**'],
    },
  },
});
```

**Vitest 4 removed `coverage.all`** (and `coverage.extensions`). It now reports only the files the tests loaded, unless `coverage.include` is set. An `all: true` left in a v4 config is silently ignored, so the config looks correct while the denominator stays unpinned. Use `include` in its place.

Without `include`, the denominator is the test suite's import graph, not the codebase. A PR that adds *only tests* can then lower the measured figure and fail its own threshold. The first test that imports a module with many untested siblings pulls them in at near-zero coverage (observed: 61.8% → 42.0% against 60% thresholds, with no regression). Treat thresholds as a ratchet. A change of basis, such as adding `include`, goes in its own commit that states the old and new figures.


### Package.json Scripts

```json
{
  "scripts": {
    "test:coverage": "vitest run --coverage",
    "coverage:report": "open coverage/index.html"
  }
}
```

`test:coverage` exits non-zero below a threshold, so CI needs no separate check.


## Jest Coverage Configuration


### `jest.config.ts` Template

```typescript
import type { Config } from 'jest';

const config: Config = {
  collectCoverage: true,
  coverageProvider: 'v8',

  collectCoverageFrom: [
    'src/**/*.{js,jsx,ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.stories.*',
    '!src/**/__tests__/**',
    '!src/**/types/**',
  ],

  coverageDirectory: 'coverage',

  coverageReporters: [
    'text',
    'text-summary',
    'json',
    'html',
    'lcov',
  ],

  // Singular: `coverageThresholds` only prints a warning and enforces nothing
  coverageThreshold: {
    global: {
      lines: 80,
      functions: 80,
      branches: 80,
      statements: 80,
    },
    './src/critical/**/*.ts': {
      lines: 90,
      functions: 90,
      branches: 90,
      statements: 90,
    },
  },

  coveragePathIgnorePatterns: [
    '/node_modules/',
    '/dist/',
    '/tests/',
    '.config.js',
  ],
};

export default config;
```


## pytest Coverage Configuration


### Install pytest-cov

```bash
uv add --group dev pytest-cov
```


### `pyproject.toml` Template

```toml
[tool.pytest.ini_options]
addopts = [
    "-v",
    "--cov=src",
    "--cov-report=term-missing",
    "--cov-report=html",
    "--cov-report=xml",
    "--cov-report=json",
    "--cov-fail-under=80",
]

[tool.coverage.run]
source = ["src"]
branch = true
parallel = true
omit = [
    "*/tests/*",
    "*/migrations/*",
    "*/__init__.py",
    "*/config.py",
    "*/settings.py",
]

[tool.coverage.report]
precision = 2
show_missing = true
fail_under = 80


# Added to the defaults; `exclude_lines` would replace them
exclude_also = [
    "def __repr__",
    "def __str__",
    "if __name__ == .__main__.:",
    "raise AssertionError",
    "raise NotImplementedError",
    "if 0:",
    "if False:",
    "if TYPE_CHECKING:",
    "@abstractmethod",
    "@overload",
]

[tool.coverage.html]
directory = "coverage/html"

[tool.coverage.xml]
output = "coverage/coverage.xml"

[tool.coverage.json]
output = "coverage/coverage.json"
```


## Rust Coverage Configuration


### Install cargo-llvm-cov

```bash
cargo install cargo-llvm-cov --locked
```


### `.cargo/config.toml` Template

```toml
[alias]
coverage = "llvm-cov --html --open"
coverage-lcov = "llvm-cov --lcov --output-path lcov.info"
coverage-check = "llvm-cov --fail-under-lines 80 --ignore-filename-regex generated/"
```

cargo-llvm-cov reads no exclusions from `Cargo.toml`. It leaves out `tests/`,
`examples/` and `benches/` by itself; name others with `--ignore-filename-regex`.


### Run Coverage

```bash

# Generate HTML report
cargo coverage


# Generate LCOV for CI
cargo coverage-lcov
```


## CI/CD Integration


### GitHub Actions - Vitest/Jest

```yaml
- name: Run tests with coverage
  run: npm run test:coverage

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v7.1.1
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: ./coverage/lcov.info
    flags: unittests
    name: codecov-umbrella
    fail_ci_if_error: true

- name: Upload coverage artifacts
  uses: actions/upload-artifact@v7.0.2
  if: always()
  with:
    name: coverage-report
    path: coverage/
```


### GitHub Actions - pytest

```yaml
- name: Run tests with coverage
  run: uv run pytest --cov --cov-report=xml --cov-report=html

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v7.1.1
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: ./coverage/coverage.xml
    flags: unittests
    name: codecov-umbrella
    fail_ci_if_error: true

- name: Upload coverage artifacts
  uses: actions/upload-artifact@v7.0.2
  if: always()
  with:
    name: coverage-report
    path: coverage/
```


### GitHub Actions - Rust

```yaml
- name: Install cargo-llvm-cov
  uses: taiki-e/install-action@cargo-llvm-cov

- name: Generate coverage
  run: cargo llvm-cov --all-features --lcov --output-path lcov.info

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v7.1.1
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: ./lcov.info
    flags: unittests
    fail_ci_if_error: true
```


## Coverage Badges

**Codecov:**
```markdown
[![codecov](https://codecov.io/gh/USERNAME/REPO/branch/main/graph/badge.svg)](https://codecov.io/gh/USERNAME/REPO)
```

**Coveralls:**
```markdown
[![Coverage Status](https://coveralls.io/repos/github/USERNAME/REPO/badge.svg?branch=main)](https://coveralls.io/github/USERNAME/REPO?branch=main)
```


## Codecov Configuration


### `codecov.yml` Template

```yaml
coverage:
  status:
    project:
      default:
        target: 80%
        threshold: 1%
    patch:
      default:
        target: 80%

comment:
  layout: "reach,diff,flags,tree"
  behavior: default
  require_changes: false
```


### Codecov Setup Steps

1. Sign up at https://codecov.io
2. Add repository
3. Copy token from Codecov dashboard
4. Add secret: GitHub repo -> Settings -> Secrets -> `CODECOV_TOKEN`
5. Add upload step to workflow

---

## configure-release-please

# /configure:release-please

Check and configure release-please against project standards.


## Execution

Execute this release-please configuration check:


### Step 1: Fetch latest action version

Run this command to get the current release-please-action version dynamically:

```bash
curl -s https://api.github.com/repos/googleapis/release-please-action/releases/latest | jq -r '.tag_name'
```

**References**:
- [release-please-action releases](https://github.com/googleapis/release-please-action/releases)
- [release-please CLI releases](https://github.com/googleapis/release-please/releases)


### Step 2: Detect project type

Determine appropriate release-type from detected package files:

- **node**: Has `package.json` (default for frontend/backend apps)
- **python**: Has `pyproject.toml` without `package.json`
- **rust**: Has `Cargo.toml` with a ` § Rust Workspaces)
- **go**: Has `go.mod`
- **helm**: Infrastructure with Helm charts
- **simple**: Generic projects


### Step 3: Analyze compliance

**Workflow file checks**:
- Action version: `googleapis/release-please-action@v5` (the portfolio
  standard; v5's only breaking change is the node24 runtime, so a v4 workflow
  upgrades without input changes)
- Token: Uses a non-`GITHUB_TOKEN` release token. Accept **either** pattern:
  - **GitHub App token (preferred)** — `actions/create-github-app-token` mints
    a token from `client-id: ${{ vars.RELEASE_PLEASE_CLIENT_ID }}` /
    `private-key: ${{ secrets.RELEASE_PLEASE_PRIVATE_KEY }}`, passed as
    `token: ${{ steps.app-token.outputs.token }}`. Treat this as compliant —
    do **not** flag it to switch to `MY_RELEASE_PLEASE_TOKEN`.
  - **PAT (legacy)** — `token: ${{ secrets.MY_RELEASE_PLEASE_TOKEN }}`.
- Trigger: Push to `main` branch
- Permissions follow the token. With `token: ${{ secrets.MY_RELEASE_PLEASE_TOKEN }}`
  or no `token:` (the action falls back to `GITHUB_TOKEN`), require
  `contents: write` and `pull-requests: write`. With the GitHub App token the
  release step authenticates as the App and `GITHUB_TOKEN` is unused, so
  `permissions: contents: read` (or `{}`) is the least-privilege setting:
  treat it as compliant and do **not** propose write scopes.

**Config file checks**:
- Valid release-type for project
- changelog-sections includes `feat` and `fix`
- Appropriate plugins (`node-workspace` for a repo with npm workspaces; a single package needs none)
- `python` with a committed `uv.lock`: a `toml` extra-file on `uv.lock` that
  selects the project's own `[[package]]` entry. Without it every release PR
  fails `uv sync --locked` / `uv lock --check`. A `release-lock.yml` (or any
  workflow that runs `uv lock` on the release branch and pushes) is a WARN:
  replace it with the extra-file. Entry shape and why:
  `git-plugin:release-please-configuration` (`references/uv-lock.md`)

**Manifest file checks**:
- Valid JSON structure
- Package paths match config
- A `0.0.0` entry with no release tag for that package and no
  `initial-version` on the matching config package is a FAIL: until the first
  tag exists release-please ignores the manifest and falls back to its default
  initial version, so the first release PR proposes `1.0.0`


### Step 4: Generate compliance report

Print a formatted compliance report showing file status and configuration check results. If `--check-only` is set, stop here.

For the report format, see .


### Step 5: Apply configuration (if --fix or user confirms)

1. **Missing workflow**: Create from standard template
2. **Missing config**: Create with detected release-type
3. **Missing manifest**: Create with `0.0.0` and set `initial-version` on the package in `release-please-config.json`
   whenever the repo has no release tag yet: the version already in the
   package file, or `0.1.0` for a pre-1.0 project. Without it the first
   release is `1.0.0`
4. **Outdated action**: Update to v5
5. **Wrong token**: Use the GitHub App-token pattern (preferred) or
   `MY_RELEASE_PLEASE_TOKEN` — never `GITHUB_TOKEN`. A workflow already on
   `create-github-app-token` is compliant; leave it as-is.
6. **`uv.lock` not bumped**: add to the root package's `extra-files`, with
   `<name>` from `pyproject.toml`'s `[project]` table:
   `{"type": "toml", "path": "uv.lock", "jsonpath": "$.package[?(@.name==='<name>' || @.name.value==='<name>')].version"}`.
   Delete a relock workflow it replaces, and update CI comments that named it.

For both token templates (App-token preferred, PAT legacy), see .


### Step 6: Update standards tracking

Update `.project-standards.yaml`:

```yaml
components:
  release-please: "2025.1"
checked:
  release-please: "[YYYY-MM-DD]"
```


## Important Notes

- **Release token (not `GITHUB_TOKEN`)** — a release PR needs a token that can
  trigger other workflows. Two patterns, App-token preferred:
  - **GitHub App token (preferred)** — `actions/create-github-app-token` reads
    `RELEASE_PLEASE_CLIENT_ID` (a repo/org **variable**) and
    `RELEASE_PLEASE_PRIVATE_KEY` (a **secret**). For the laurigates org these
    credentials are pushed by gitops to repos flagged `release_please = true`,
    so this is the standard that matches every other repo.
  - **`MY_RELEASE_PLEASE_TOKEN` PAT (legacy)** — a personal-access-token secret
    in repository settings. Still valid, but diverges from the org standard.
- **Tag listeners need the release token too** — a tag or release created
  with `GITHUB_TOKEN` starts no other workflow, so a downstream build on
  `push: tags` (binary dist, container publish) never runs. Use the App token
  (or PAT) whenever anything listens on the tag, not only so release PRs get CI
- **First release version** — with no release tag the manifest is ignored;
  set `initial-version` in the config or the first release is `1.0.0`
- **Rust workspaces** — the `# x-release-please-version` marker and the
  `Cargo.lock` extra-file are in  § Rust Workspaces
- CHANGELOG.md is managed by release-please - never edit manually
- Version fields in package.json/pyproject.toml are managed automatically
- Works with `conventional-pre-commit` hook for commit validation


# configure-release-please Reference

Standard release-please configuration (v2025.1) for automated semantic
versioning and changelog generation. (Absorbed the former
`release-please-standards` reference skill; the **monorepo** strategy —
component tags, per-package `extra-files`, tag migration — lives in
`git-plugin:release-please-configuration`.)


## Compliance Report Format

```
Release-Please Compliance Report
====================================
Project Type: node (detected)

File Status:
  Workflow        .github/workflows/release-please.yml  [PASS | MISSING]
  Config          release-please-config.json            [PASS | MISSING]
  Manifest        .release-please-manifest.json         [PASS | MISSING]

Configuration Checks:
  Action version  v5                                    [PASS | OUTDATED]
  Token           App token / MY_RELEASE_PLEASE_TOKEN    [PASS | WRONG TOKEN]
  Release type    node                                  [PASS | WRONG TYPE]
  Changelog       feat, fix sections                    [PASS | INCOMPLETE]
  Plugin          node-workspace (workspaces only)      [PASS | MISSING | N/A]
  First release   tag or initial-version set            [PASS | 1.0.0 RISK]

Overall: Fully compliant | X issues found
```


## Standard Templates


### Workflow Template — GitHub App token (preferred)

This is the laurigates org standard. `create-github-app-token` mints a
short-lived token from the `laurigates-release-please` GitHub App;
`RELEASE_PLEASE_CLIENT_ID` (variable) and `RELEASE_PLEASE_PRIVATE_KEY` (secret)
are provisioned by gitops on repos flagged `release_please = true`. The action
deprecates its older `app-id` input. Keep the SHA pin: actionlint 1.7.12
rejects `client-id` on a version tag.

```yaml
name: Release Please

on:
  push:
    branches:
      - main


# The release step authenticates with the App token; GITHUB_TOKEN is unused,

# so it gets read-only scope.
permissions:
  contents: read

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e # v3.5.0
        id: app-token
        with:
          client-id: ${{ vars.RELEASE_PLEASE_CLIENT_ID }}
          private-key: ${{ secrets.RELEASE_PLEASE_PRIVATE_KEY }}
      - uses: googleapis/release-please-action@v5.0.3
        with:
          token: ${{ steps.app-token.outputs.token }}
```


### Workflow Template — PAT (legacy)

Still valid where the GitHub App isn't set up, but diverges from the org
standard and won't consume the gitops-provisioned App credentials.

```yaml
name: Release Please

on:
  push:
    branches:
      - main

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v5.0.3
        with:
          token: ${{ secrets.MY_RELEASE_PLEASE_TOKEN }}
```


### Config Template (Node)

```json
{
  "packages": {
    ".": {
      "release-type": "node",
      "changelog-sections": [
        {"type": "feat", "section": "Features"},
        {"type": "fix", "section": "Bug Fixes"},
        {"type": "perf", "section": "Performance"},
        {"type": "deps", "section": "Dependencies"}
      ]
    }
  }
}
```

For npm workspaces, add `"plugins": ["node-workspace"]` at the top level and one
`packages` entry per workspace.


### Manifest Template

```json
{
  ".": "0.0.0"
}
```

`0.0.0` is safe only once the repository has a release tag. Before the first
tag, release-please ignores the manifest and falls back to its default initial
version, so the first release PR proposes `1.0.0` even for a 0.x project with
no breaking commits. When bootstrapping a repo with no release tag, also set
`initial-version` on the package in `release-please-config.json` — the version
already in the package file, or `0.1.0` for a pre-1.0 project:

```json
{
  "packages": {
    ".": {
      "release-type": "node",
      "initial-version": "0.1.0"
    }
  }
}
```

After the first release the tag exists, the manifest is authoritative, and
`initial-version` has no further effect.


### Rust Workspaces

A Cargo workspace that keeps its version in `[workspace.package]` uses
`release-type: simple` with `Cargo.toml` as an extra file, and marks the
version line so release-please knows which line to rewrite:

```json
{
  "packages": {
    ".": {
      "release-type": "simple",
      "initial-version": "0.1.0",
      "extra-files": ["Cargo.toml"]
    }
  }
}
```

```toml
[workspace.package]
version = "0.1.0" # x-release-please-version
```

`release-type: simple` does not touch `Cargo.lock`. If CI builds with `--locked`,
the release PR fails until the lockfile matches the bumped version. Add one
`toml` extra-file per workspace member that inherits the version, so the release
PR carries the lockfile edit itself:

```json
{
  "type": "toml",
  "path": "Cargo.lock",
  "jsonpath": "$.package[?(@.name==='<crate>' || @.name.value==='<crate>')].version"
}
```

With too many members to list, use a lock-sync job on the release branch
(`release-please--branches--main` by default) instead: run
`cargo update --workspace`, commit `Cargo.lock`, and push with the release token
so the commit triggers CI on the release PR.


### Downstream Workflows on the Release Tag

A tag or release created with `GITHUB_TOKEN` starts no other workflow. A
release build that listens on `push: tags` or `release: published` (binary
dist, container publish) therefore never runs if release-please used
`GITHUB_TOKEN`. Whenever anything listens on the tag, release-please needs the
App token (or PAT) — see [Token Configuration](#token-configuration).


### Immutable Releases: Draft, Attach, Publish

With GitHub [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)
enabled, assets cannot be added to a release after it is published. An upload
step triggered by `release: published` therefore fails, and anything after it
in the job, such as a store or registry publish, is skipped. Follow GitHub's
recommended order instead: create a draft, attach the assets, then publish.

```json
{
  "packages": { ".": { "release-type": "node" } },
  "draft": true,
  "force-tag-creation": true
}
```

- `force-tag-creation` is required with `draft`. GitHub creates no tag for a
  draft until it is published, so without it release-please cannot find the
  previous release on its next run.
- Gate an asset job in the release-please workflow on
  `release_created == 'true'`. It builds from `tag_name`, uploads to the draft,
  runs any external publish, and finally publishes the draft
  (`gh release edit <tag> --draft=false`).
- A release that stays in draft means that job did not finish. Retry it with
  **Re-run failed jobs**. A full re-run recomputes `release_created`, finds
  nothing new to release, and skips the job. Any re-run replays the workflow
  file from the original commit, so a fix merged since then does not apply.
  Rebuild from a new `workflow_dispatch` run instead.
- To rebuild an already-published release, a `workflow_dispatch` run with a
  `tag` input can build it, but the assets can only go to a run artifact.


## Project Type Variations

| Project type | release-type | Updates |
|--------------|--------------|---------|
| Node.js frontend/backend | `node` (+ `node-workspace` plugin for npm workspaces) | `package.json` version field |
| Python service | `python` | `pyproject.toml` version field, `__version__` in code; `uv.lock` via a `toml` extra-file (`git-plugin:release-please-configuration`) |
| Rust crate | `rust` | `Cargo.toml` and `Cargo.lock` |
| Go module | `go` | `CHANGELOG.md` only; the version is the tag |
| Infrastructure (Helm) | `helm` | `Chart.yaml` version field |
| Multi-package repo | per-package `component` + root `include-component-in-tag: true` | See `git-plugin:release-please-configuration` for the full monorepo strategy |


## Token Configuration

The workflow uses a dedicated release token (not `GITHUB_TOKEN`) so release
PRs can trigger other workflows, CI runs on release PRs, and the audit trail
stays clean. Two accepted patterns:

| Pattern | How | When |
|---------|-----|------|
| **GitHub App token (preferred)** | `actions/create-github-app-token` → `client-id: ${{ vars.RELEASE_PLEASE_CLIENT_ID }}`, `private-key: ${{ secrets.RELEASE_PLEASE_PRIVATE_KEY }}`, passed as `token: ${{ steps.app-token.outputs.token }}` | laurigates org standard — credentials are gitops-provisioned on `release_please = true` repos |
| **PAT (legacy)** | `token: ${{ secrets.MY_RELEASE_PLEASE_TOKEN }}` | Where the GitHub App isn't set up |

A workflow already using the App-token pattern is compliant — do not flag it
to switch to `MY_RELEASE_PLEASE_TOKEN`.


## Validation Rules

| Status | Condition |
|--------|-----------|
| PASS | All three files present with valid configuration |
| WARN | Files present but using a deprecated action version (older than v5) |
| FAIL | Missing required files or invalid configuration |

1. **Workflow**: action version v5 (warn if older); token from a secret,
   never hardcoded; triggers on `push` to `main`. v5's one breaking change
   (5.0.0, 2026-04-22) is the move to the node24 runtime: inputs and outputs
   are unchanged, so `@v4` → `@v5` is a ref bump, but a self-hosted runner
   must be new enough to run node24 actions.
2. **Config**: valid release-type (`node`, `python`, `rust`, `go`, `helm`, `simple`, or another type
   release-please registers);
   changelog-sections include at least `feat` and `fix`
3. **Manifest**: valid JSON; packages match the config; a `0.0.0` entry
   with no release tag and no `initial-version` in the config FAILs (the
   first release would be `1.0.0`)


## Protected Files

Release-please manages these automatically — never edit them manually:
`CHANGELOG.md`, version fields in `package.json` / `pyproject.toml` /
`Chart.yaml`, and `.release-please-manifest.json` (initial setup only). See
`git-plugin:release-please-protection` for enforcement.


## Conventional Commits

| Prefix | Release Type | Example |
|--------|--------------|---------|
| `feat:` | Minor | `feat: add user authentication` |
| `fix:` | Patch | `fix: correct login timeout` |
| `feat!:` | Major | `feat!: redesign API` |
| `BREAKING CHANGE:` | Major | In commit body |


## Installation Steps

1. Create workflow, config, and manifest files ([§ Standard Templates](#standard-templates))
2. Provide the release token — preferred: `RELEASE_PLEASE_CLIENT_ID` variable +
   `RELEASE_PLEASE_PRIVATE_KEY` secret (gitops provisions these on
   `release_please = true` repos); legacy: `MY_RELEASE_PLEASE_TOKEN` secret
3. Ensure pre-commit has the conventional-pre-commit hook


## Troubleshooting

| Symptom | Check |
|---------|-------|
| Release PR not created | Conventional commit format; workflow permissions; token has write access |
| Version not updated | Manifest is valid JSON; release-type matches project; release-please logs in Actions |
| CI not running on release PR | Token must be a dedicated release token (App token or PAT), not `GITHUB_TOKEN` |
| Asset upload fails on a published release; later publish steps skipped | Immutable releases are on — use `draft: true` + `force-tag-creation` (see [§ Immutable Releases](#immutable-releases-draft-attach-publish)) |
| Release stuck in draft | The asset/publish job did not finish — **Re-run failed jobs**, not a full re-run |

---

## configure-dockerfile

# /configure:dockerfile

Check and configure Dockerfile against project standards with emphasis on **minimal images**, **non-root users**, and **multi-stage builds**.


## Execution

Execute this Dockerfile compliance check:


### Step 1: Detect project type and Dockerfiles

1. Find Dockerfile(s) in project root
2. Detect project type from context (package.json, pyproject.toml, go.mod, Cargo.toml)
3. Parse Dockerfile to analyze current configuration
4. Apply `--type` override if provided


### Step 2: Verify latest base image versions

Before flagging outdated base images, use WebSearch or WebFetch to verify latest versions:

1. **Node.js Alpine**: Check Docker Hub for latest LTS Alpine tags
2. **Python slim**: Check Docker Hub for latest slim tags
3. **nginx Alpine**: Check Docker Hub for latest Alpine tags
4. **Go Alpine**: Check Docker Hub for latest Alpine tags
5. **Rust Alpine**: Check Docker Hub for latest Alpine tags


### Step 3: Analyze compliance

Check the Dockerfile against these standards:

**Frontend (Node.js) Standards:**

| Check | Standard | Severity |
|-------|----------|----------|
| Build base | An LTS Node on Alpine (`node:26-alpine`) | WARN if other |
| Runtime base | `nginxinc/nginx-unprivileged:1.30-alpine` | WARN if other |
| Multi-stage | Required | FAIL if missing |
| HEALTHCHECK | Required | FAIL if missing |
| Non-root user | Required | FAIL if missing |
| Build caching | `--mount=type=cache` recommended | INFO |
| OCI Labels | Required for GHCR integration | WARN if missing |

**Python Service Standards:**

| Check | Standard | Severity |
|-------|----------|----------|
| Base image | `python:3.14-slim` | WARN if other |
| Multi-stage | Required for production | FAIL if missing |
| HEALTHCHECK | Required | FAIL if missing |
| Non-root user | Required | FAIL if missing |
| OCI Labels | Required for GHCR integration | WARN if missing |

For Go and Rust, apply the Python table with the project's own base image. In a
`scratch` or distroless runtime stage, report a missing HEALTHCHECK as SKIP
unless the binary has a probe mode.

The non-root check reads the **final** stage. A `USER` line in a build stage
does not count, and neither does `USER root` or `USER 0`.

**OCI Container Labels:**

| Label | Purpose | Severity |
|-------|---------|----------|
| `org.opencontainers.image.source` | Links to repository | WARN if missing |
| `org.opencontainers.image.description` | Package description | WARN if missing |
| `org.opencontainers.image.licenses` | SPDX license identifier | WARN if missing |
| `org.opencontainers.image.version` | Semantic version (via ARG) | INFO if missing |
| `org.opencontainers.image.revision` | Git commit SHA (via ARG) | INFO if missing |


### Step 4: Report results

Print a compliance report:

```
Dockerfile Compliance Report
================================
Project Type: <type> (detected)
Dockerfile: ./Dockerfile (found)

Configuration Checks:
  Build base      <image>           [PASS|WARN]
  Runtime base    <image>           [PASS|WARN]
  Multi-stage     <N> stages        [PASS|FAIL]
  HEALTHCHECK     <present|missing> [PASS|FAIL]
  Non-root user   <present|missing> [PASS|FAIL]
  Build caching   <enabled|missing> [PASS|INFO]

OCI Labels Checks:
  image.source       <present|missing> [PASS|WARN]
  image.description  <present|missing> [PASS|WARN]
  image.licenses     <present|missing> [PASS|WARN]

Recommendations:
  <list specific fixes needed>
```

If `--check-only`, stop here.


### Step 5: Apply fixes (if requested)

If `--fix` flag is set or user confirms:

1. **Missing Dockerfile**: Create it from the matching template in 
2. **Missing HEALTHCHECK**: Add standard healthcheck
3. **Missing multi-stage**: Suggest restructure (manual fix needed)
4. **Outdated base images**: Update FROM lines
5. **Missing OCI labels**: Add LABEL instructions


### Step 6: Update standards tracking

Update `.project-standards.yaml`:

```yaml
components:
  dockerfile: "2025.1"
checked:
  dockerfile: "[YYYY-MM-DD]"
```


## Standard Templates

Copy the template for the project type from :
frontend (Node build, unprivileged nginx runtime, server config), Python
service, or Go. Each one passes the checks in Step 3.


### Trivy Gate Fails on a CVE Debian Already Fixed

A Debian-based tag (`python:3.x-slim`) can lag a package fix Debian has
already published, and a Trivy gate with `--ignore-unfixed` still fails on it.
Upgrade packages in the runtime stage, before `USER` (it needs root):

```dockerfile
RUN apt-get update && apt-get upgrade -y --no-install-recommends && rm -rf /var/lib/apt/lists/*
```

Verify the rebuilt image with the gate's own scope:

```bash
trivy image --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 <image>
```

A bare `trivy image` also runs the secret scanner, which can flag strings
inside installed packages (docstrings in the `anthropic` SDK read as GCP
service-account keys). Those findings are outside a vuln-only gate.

> Evidence (2026-11-10, telegram-ingest v0.1.1): `python:3.12-slim-trixie`
> still had `zlib1g 1:1.3.dfsg+really1.3.1-1+b1` (CVE-2026-76844,
> CVE-2026-85091); Debian's fix is `+deb13u1`. The upgrade step cleared the
> gate (telegram-ingest#29).


## Notes

- Node 26 is Active LTS since October 2026; Node 24 is in maintenance
- The nginx Alpine variant is preferred over the Debian one
- HEALTHCHECK serves Docker and Compose. Kubernetes ignores it, so the pod spec needs its own liveness and readiness probes
- Build caching significantly improves CI/CD speed
- Non-root user is mandatory for production containers


# configure-dockerfile Reference

Dockerfile templates for `/configure:dockerfile` and `/configure:container`.
Replace `OWNER/REPO`, the vendor, the port and the health path with the
project's own.


## Frontend (Node build, nginx runtime)

```dockerfile
FROM node:26-alpine AS build

ARG VITE_SENTRY_DSN

WORKDIR /app

COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

COPY . .
RUN --mount=type=cache,target=/root/.npm \
    --mount=type=cache,target=/app/node_modules/.vite \
    --mount=type=secret,id=sentry_auth_token,env=SENTRY_AUTH_TOKEN \
    npm run build

FROM nginxinc/nginx-unprivileged:1.30-alpine


# OCI labels for GHCR integration
LABEL org.opencontainers.image.source="https://github.com/OWNER/REPO" \
      org.opencontainers.image.description="Production frontend application" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="Your Organization"


# Dynamic labels via build args
ARG VERSION=dev
ARG BUILD_DATE
ARG VCS_REF
LABEL org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.revision="${VCS_REF}"

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx/default.conf.template /etc/nginx/templates/

USER 101

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/health || exit 1
```

`nginx/default.conf.template` (nginx renders it into `conf.d/default.conf` at
start; only defined environment variables are substituted, so `$uri` survives):

```nginx
server {
    listen 8080;
    root /usr/share/nginx/html;

    location = /health {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

- **Why the unprivileged image.** The official `nginx` image starts as root:
  its `conf.d` is root-owned, so with another `USER` the entrypoint reports it
  as not writable and skips the template, and its pid file is in `/run`.
  `nginxinc/nginx-unprivileged` runs as UID 101, listens on 8080 and keeps its
  pid and temp files in `/tmp`.
- **`npm ci` installs devDependencies on purpose.** The build needs them; the
  runtime stage copies only `dist`, so they never reach the final image.
- **Secrets are mounted, not passed as `ARG`.** A build arg is recorded in the
  image history. Build with
  `docker build --secret id=sentry_auth_token,env=SENTRY_AUTH_TOKEN .`, or the
  `secrets:` input of `docker/build-push-action`. `VITE_*` values end up in the
  browser bundle anyway, so an `ARG` is fine for those.
- **The health check uses `127.0.0.1`.** `localhost` can resolve to `::1`, and
  this server listens on IPv4 only.


## Python Service

```dockerfile
FROM python:3.14-slim AS builder

WORKDIR /app

RUN pip install --no-cache-dir uv

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

FROM python:3.14-slim


# OCI labels for GHCR integration
LABEL org.opencontainers.image.source="https://github.com/OWNER/REPO" \
      org.opencontainers.image.description="Production Python API server" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="Your Organization"

ARG VERSION=dev
ARG BUILD_DATE
ARG VCS_REF
LABEL org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.revision="${VCS_REF}"

RUN groupadd -g 1001 appgroup && \
    useradd -u 1001 -g appgroup -s /bin/false appuser

WORKDIR /app

COPY --from=builder /app/.venv /app/.venv
COPY --chown=appuser:appgroup . .

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

USER 1001

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- **`--no-install-project`** installs only the dependencies. Without it,
  `uv sync` also builds the project itself when `pyproject.toml` has a
  `[build-system]`, and fails because the source is not copied yet. The
  template runs the app from the copied source.
- **The health check uses Python** because `python:*-slim` ships neither `curl`
  nor `wget`.


## Go (scratch)

```dockerfile
FROM golang:1.26-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/server

FROM scratch

LABEL org.opencontainers.image.source="https://github.com/OWNER/REPO" \
      org.opencontainers.image.description="Production Go service" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="Your Organization"

COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

COPY --from=builder /app/server /server

USER 1001:1001

EXPOSE 8080

ENTRYPOINT ["/server"]
```

`scratch` has no shell or `wget`, so a `HEALTHCHECK` can only run the binary
itself. Add one when the server has a probe mode
(`HEALTHCHECK CMD ["/server", "-healthcheck"]`); otherwise report HEALTHCHECK as
SKIP and rely on the orchestrator's probes.

---

## configure-sentry

# /configure:sentry

Check and configure Sentry error tracking integration against project standards.


## Version Checking

**CRITICAL**: Before configuring Sentry SDKs, verify latest versions:

1. **@sentry/vue** / **@sentry/react**: Check [npm](https://www.npmjs.com/package/@sentry/vue)
2. **@sentry/nextjs**: Check [npm](https://www.npmjs.com/package/@sentry/nextjs)
3. **@sentry/node**: Check [npm](https://www.npmjs.com/package/@sentry/node)
4. **sentry-sdk** (Python): Check [PyPI](https://pypi.org/project/sentry-sdk/)
5. **@sentry/vite-plugin**: Check [npm](https://www.npmjs.com/package/@sentry/vite-plugin)

Use WebSearch or WebFetch to verify current SDK versions before configuring Sentry.


## Execution

Execute this Sentry compliance check:


### Step 1: Detect project type

Determine the project type to select the appropriate SDK and configuration:

1. Read `.project-standards.yaml` for `project_type` field
2. If not found, auto-detect:
   - **nextjs**: Has `package.json` with `next` dependency (check for `@sentry/nextjs`)
   - **frontend**: Has `package.json` with vue/react dependencies (without Next.js)
   - **node**: Has `package.json` with Node.js backend (express, fastify, etc.)
   - **python**: Has `pyproject.toml` or `requirements.txt`
3. If `--type` flag is provided, use that value instead


### Step 2: Check SDK installation

Check for Sentry SDK based on detected project type:

**Next.js:**
- `@sentry/nextjs` in package.json dependencies
- `@sentry/profiling-node` (recommended for server profiling)

**Frontend (Vue/React):**
- `@sentry/vue` or `@sentry/react` in package.json dependencies
- `@sentry/vite-plugin` for source maps

**Node.js Backend:**
- `@sentry/node` in package.json dependencies
- `@sentry/profiling-node` (recommended)

**Python:**
- `sentry-sdk` in pyproject.toml or requirements.txt
- Framework integrations (django, flask, fastapi)


### Step 3: Analyze configuration

Read the Sentry initialization files and check against the compliance tables in . Validate:

1. DSN comes from environment variables (not hardcoded)
2. Tracing sample rate is configured (different for prod vs dev)
3. Source maps are enabled (frontend/Next.js)
4. Init location is correct (Node.js: loaded with `--import`)
5. Framework integration is enabled (Python)

**Additional checks for Next.js projects:**

6. `src/instrumentation.ts` exists with `register()` and `onRequestError` exports
7. `src/instrumentation-client.ts` exists with client-side Sentry init
8. `sentry.server.config.ts` and `sentry.edge.config.ts` exist at project root
9. `next.config.mjs` wraps config with `withSentryConfig()`
10. Tunnel configured (`tunnel: true` in the client init, `serveTunnelIntegration()` in the server and edge inits)
11. Client source maps deleted after upload (`sourcemaps.delete` is not `false`)
12. `@sentry/profiling-node` listed in `serverExternalPackages`
13. Browser profiling has its `Document-Policy: js-profiling` response header; without it the browser refuses to start the profiler
14. Error boundaries exist (`src/app/error.tsx`, `src/app/global-error.tsx`)
15. `dataCollection` is set on purpose, and no option that v11 removed is left (`sendDefaultPii`, `enableLogs`, `hideSourceMaps`)
16. Sensitive header stripping in `beforeSend`
17. Trace filtering with `ignoreSpans` (drop health checks, static assets); `beforeSendTransaction` never runs in v11


### Step 4: Run security checks

1. Verify no hardcoded DSN in any source files
2. Check that DSN is not committed in git-tracked files
3. Verify no auth tokens in frontend code
4. Check production sample rates are reasonable (not 1.0)


### Step 5: Report results

Print a compliance report with:
- Project type (detected or overridden)
- SDK version and installation status
- Configuration check results (PASS/WARN/FAIL)
- Security check results
- Missing configuration items
- Recommendations

If `--check-only`, stop here.


### Step 6: Apply fixes (if --fix or user confirms)

1. **Missing SDK**: Add appropriate Sentry SDK to dependencies
2. **Missing Vite plugin**: Add `@sentry/vite-plugin` for source maps, last in the `plugins` array
3. **Missing config file**: Create Sentry initialization file using templates from 
4. **Hardcoded DSN**: Replace with environment variable reference
5. **Missing sample rates**: Add recommended sample rates


### Step 7: Check CI/CD integration

Verify Sentry integration in CI/CD:
- `SENTRY_AUTH_TOKEN` secret configured
- Source map upload step in build workflow
- Release creation on deploy

If missing, offer to add the recommended workflow steps from .


### Step 8: Update standards tracking

Update or create `.project-standards.yaml`:

```yaml
standards_version: "2025.1"
project_type: "<detected>"
last_configured: "<timestamp>"
components:
  sentry: "2025.1"
checked:
  sentry: "[YYYY-MM-DD]"
```


## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SENTRY_DSN` | Sentry Data Source Name (server-side) | Yes |
| `NEXT_PUBLIC_SENTRY_DSN` | Sentry DSN for client-side (Next.js) | Next.js only |
| `SENTRY_ENVIRONMENT` | Environment name (server-side) | Recommended |
| `NEXT_PUBLIC_SENTRY_ENVIRONMENT` | Environment name (client-side, Next.js) | Next.js only |
| `SENTRY_ORG` | Sentry organization slug | For source maps |
| `SENTRY_PROJECT` | Sentry project slug | For source maps |
| `SENTRY_AUTH_TOKEN` | Auth token for CI/CD | For source maps |
| `NEXT_PUBLIC_SENTRY_SKIP_BUILD` | Skip Sentry webpack plugin in builds | Container builds |

Never commit DSN or auth tokens. Use environment variables or secrets management.

For detailed configuration check tables, initialization templates, and CI/CD workflow examples, see .


## Error Handling

- **No Sentry SDK**: Offer to install appropriate SDK for project type
- **Hardcoded DSN**: Report as FAIL, offer to fix with env var reference
- **Invalid DSN format**: Report error, provide DSN format guidance
- **Missing Sentry project**: Report warning, provide setup instructions


# Sentry Configuration Reference


## Configuration Check Tables


### Next.js Configuration Checks

| Check | Standard | Severity |
|-------|----------|----------|
| DSN from env (server) | `process.env.SENTRY_DSN` | FAIL if hardcoded |
| DSN from env (client) | `process.env.NEXT_PUBLIC_SENTRY_DSN` | FAIL if hardcoded |
| Server config | `sentry.server.config.ts` at root | FAIL if missing |
| Edge config | `sentry.edge.config.ts` at root | WARN if missing |
| Instrumentation hook | `src/instrumentation.ts` with `register()` | FAIL if missing |
| Client instrumentation | `src/instrumentation-client.ts` | FAIL if missing |
| withSentryConfig | `next.config.mjs` wraps with `withSentryConfig()` from `@sentry/nextjs/config` | FAIL if missing |
| Tunnel | `tunnel: true` in the client init + `serveTunnelIntegration()` in the server and edge inits | WARN if missing |
| Source maps deleted | `sourcemaps: { delete: true }` | WARN if `false` |
| Data collection | `dataCollection` set on purpose; unset sends user info, HTTP bodies and query data | WARN if missing |
| Removed v10 options | No `sendDefaultPii`, `enableLogs`, `hideSourceMaps`, `disableLogger` | WARN if present |
| Tracing | `tracesSampleRate` set (prod ≤ 0.2) | WARN if missing/high |
| Profiling (server) | `@sentry/profiling-node` + `nodeProfilingIntegration()` | INFO (optional) |
| Profiling (client) | `browserProfilingIntegration()` + `Document-Policy: js-profiling` response header | INFO (optional); WARN if the header is missing |
| Session replay | `replayIntegration()` | INFO (optional) |
| Structured logging | `Sentry.logger.*` calls or a logging integration (v11 has no `enableLogs`) | INFO (optional) |
| Error boundaries | `src/app/error.tsx` + `src/app/global-error.tsx` | WARN if missing |
| Sensitive header stripping | `beforeSend` removes auth/cookie headers | WARN if missing |
| Trace filtering | `ignoreSpans` drops health/static (`beforeSendTransaction` never runs in v11) | INFO (recommended) |
| External packages | `@sentry/profiling-node` in `serverExternalPackages` | FAIL if profiling used |
| Container build skip | `NEXT_PUBLIC_SENTRY_SKIP_BUILD` support | INFO (for Docker) |
| User identity sync | Component calling `Sentry.setUser()` | INFO (optional) |
| Enrichment helpers | Custom contexts, breadcrumb categories | INFO (optional) |
| Feedback widget | `feedbackIntegration()` | INFO (optional) |


### Frontend Configuration Checks

| Check | Standard | Severity |
|-------|----------|----------|
| DSN from env | `import.meta.env.VITE_SENTRY_DSN` | FAIL if hardcoded |
| Source maps | Vite plugin configured | WARN if missing |
| Tracing | `tracesSampleRate` set | WARN if missing |
| Session replay | Replay integration | INFO (optional) |
| Release | Auto-injected by build | WARN if missing |


### Node.js Configuration Checks

| Check | Standard | Severity |
|-------|----------|----------|
| DSN from env | `process.env.SENTRY_DSN` | FAIL if hardcoded |
| Init location | Loaded with `node --import ./instrument.js` | WARN if late or `--require` |
| Tracing | `tracesSampleRate` set | WARN if missing |
| Profiling | Profiling integration | INFO (optional) |
| Release | Auto-set by CI/CD | WARN if missing |


### Python Configuration Checks

| Check | Standard | Severity |
|-------|----------|----------|
| DSN from env | `os.getenv('SENTRY_DSN')` | FAIL if hardcoded |
| Framework | Correct integration enabled | WARN if missing |
| Tracing | `traces_sample_rate` set | WARN if missing |
| Release | Auto-set by CI/CD | WARN if missing |


## Report Template

```
Sentry Compliance Report
============================
Project Type: <type> (detected)
SDK: <sdk-name> <version>

Installation Status:
  <sdk-package>          <version>       PASS/FAIL
  <plugin-package>       <version>       PASS/FAIL

Configuration Checks:
  DSN from environment     PASS/FAIL
  Source maps enabled      PASS/WARN
  Tracing configured       PASS/WARN
  Session replay           PASS/SKIP
  Release auto-injection   PASS/WARN
  Profiling configured     PASS/SKIP
  Structured logging       PASS/SKIP
  Error boundaries         PASS/WARN
  Header stripping         PASS/WARN
  Transaction filtering    PASS/SKIP

Security Checks:
  No hardcoded DSN         PASS/FAIL
  No DSN in git history    PASS/FAIL
  Sample rates reasonable  PASS/WARN
  No auth tokens in client PASS/FAIL

Missing Configuration:
  - <item>

Recommendations:
  - <recommendation>

Overall: <N> warnings, <N> failures
```


## Initialization Templates


### Next.js — Server Config

```typescript
// sentry.server.config.ts (project root)
import * as Sentry from "@sentry/nextjs"
import { nodeProfilingIntegration } from "@sentry/profiling-node"

const isProduction = process.env.NODE_ENV === "production"

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  release: process.env.NEXT_PUBLIC_APP_VERSION,
  environment: process.env.SENTRY_ENVIRONMENT || process.env.NODE_ENV,

  tracesSampleRate: isProduction ? 0.1 : 1.0,

  // Everything is collected by default; turn off what you don't need
  dataCollection: { userInfo: false, httpBodies: [], databaseQueryData: false },

  // Profiling
  profileSessionSampleRate: 1.0,
  profileLifecycle: "trace",

  // Structured logging (sent whenever Sentry.logger is used)
  beforeSendLog(log) {
    if (isProduction && (log.level === "trace" || log.level === "debug")) {
      return null // Drop verbose logs in production
    }
    return log
  },

  integrations: [
    Sentry.httpIntegration(),
    Sentry.onUnhandledRejectionIntegration(),
    nodeProfilingIntegration(),
    // Answers the browser SDK's `tunnel: true` requests
    Sentry.serveTunnelIntegration(),
  ],

  // Strip sensitive headers
  beforeSend(event) {
    const headers = event.request?.headers
    if (headers) {
      delete headers.authorization
      delete headers.cookie
      delete headers["x-api-key"]
    }
    return event
  },

  // Drop low-value traces: matching the root span drops everything under it
  ignoreSpans: [{ name: /^GET \/(api\/health|_next\/)/, op: "http.server" }],

  initialScope: {
    tags: {
      runtime: "nodejs",
      ...(process.env.HOSTNAME && { "k8s.pod": process.env.HOSTNAME }),
    },
  },
})
```


### Next.js — Edge Config

```typescript
// sentry.edge.config.ts (project root)
import * as Sentry from "@sentry/nextjs"

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  release: process.env.NEXT_PUBLIC_APP_VERSION,
  environment: process.env.SENTRY_ENVIRONMENT || process.env.NODE_ENV,
  tracesSampleRate: process.env.NODE_ENV === "production" ? 0.1 : 1.0,
  integrations: [Sentry.serveTunnelIntegration()],
  initialScope: {
    tags: { runtime: "edge" },
  },
})
```


### Next.js — Client Instrumentation

```typescript
// src/instrumentation-client.ts
import * as Sentry from "@sentry/nextjs"

const isProduction = process.env.NODE_ENV === "production"

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment:
    process.env.NEXT_PUBLIC_SENTRY_ENVIRONMENT || process.env.NODE_ENV,

  tracesSampleRate: isProduction ? 0.1 : 1.0,

  // Session replay
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,

  // Profiling
  profileSessionSampleRate: 1.0,
  profileLifecycle: "trace",

  // Send events through this app's own server, past ad blockers
  tunnel: true,

  integrations: [
    Sentry.replayIntegration({ maskAllText: true, blockAllMedia: true }),
    Sentry.browserTracingIntegration(),
    Sentry.feedbackIntegration({
      colorScheme: "system",
      autoInject: true,
      enableScreenshot: true,
      showBranding: false,
    }),
    Sentry.browserProfilingIntegration(),
  ],

  ignoreErrors: [
    /chrome-extension:\/\//,
    /moz-extension:\/\//,
    "Network request failed",
    "Failed to fetch",
    "AbortError",
  ],
})

// Export for Next.js router transition instrumentation
export const onRouterTransitionStart = Sentry.captureRouterTransitionStart
```


### Next.js — Server Instrumentation Hook

```typescript
// src/instrumentation.ts
import * as Sentry from "@sentry/nextjs"

export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("../sentry.server.config")
  }
  if (process.env.NEXT_RUNTIME === "edge") {
    await import("../sentry.edge.config")
  }
}

export const onRequestError = Sentry.captureRequestError
```


### Next.js — next.config.mjs Integration

```javascript
// next.config.mjs
import { withSentryConfig } from "@sentry/nextjs/config"

const nextConfig = {
  // Keep @sentry/profiling-node unbundled (native bindings)
  serverExternalPackages: ["@sentry/profiling-node"],
  // Browser profiling does not start without this header
  async headers() {
    return [
      {
        source: "/:path*",
        headers: [{ key: "Document-Policy", value: "js-profiling" }],
      },
    ]
  },
}

const sentryOptions = {
  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,
  authToken: process.env.SENTRY_AUTH_TOKEN,
  silent: !process.env.CI,
  release: {
    name: process.env.NEXT_PUBLIC_APP_VERSION,
    setCommits: { auto: true, ignoreMissing: true },
  },
  sourcemaps: { delete: true }, // delete client source maps after the upload
}

// Skip Sentry plugin during container builds (saves ~1GB memory)
const skipSentry = process.env.NEXT_PUBLIC_SENTRY_SKIP_BUILD === "1"
export default skipSentry ? nextConfig : withSentryConfig(nextConfig, sentryOptions)
```


### Next.js — Error Boundaries

```tsx
// src/app/error.tsx
"use client"
import * as Sentry from "@sentry/nextjs"
import { useEffect } from "react"

export default function Error({
  error,
  reset,
}: { error: Error & { digest?: string }; reset: () => void }) {
  useEffect(() => {
    Sentry.captureException(error, {
      tags: { errorBoundary: "route" },
      extra: { digest: error.digest },
    })
  }, [error])

  return (
    <div>
      <h2>Something went wrong</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

```tsx
// src/app/global-error.tsx
"use client"
import * as Sentry from "@sentry/nextjs"
import { useEffect } from "react"

export default function GlobalError({
  error,
  reset,
}: { error: Error & { digest?: string }; reset: () => void }) {
  useEffect(() => {
    Sentry.captureException(error, {
      tags: { errorBoundary: "global" },
      extra: { digest: error.digest },
    })
  }, [error])

  return (
    <html>
      <body>
        <h2>Something went wrong</h2>
        <button onClick={reset}>Try again</button>
      </body>
    </html>
  )
}
```


### Next.js — User Identity Sync

```tsx
// src/lib/sentry/sentry-user-identity.tsx
"use client"
import * as Sentry from "@sentry/nextjs"
import { useSession } from "next-auth/react"
import { useEffect } from "react"

export function SentryUserIdentity() {
  const { data: session } = useSession()

  useEffect(() => {
    if (session?.user) {
      Sentry.setUser({
        id: session.user.id, // Auth.js omits `id` unless your session callback adds it
        email: session.user.email ?? undefined,
        username: session.user.name ?? undefined,
      })
    } else {
      Sentry.setUser(null)
    }
  }, [session])

  return null // Invisible component
}

// Include in root layout: <SentryUserIdentity />
```


### Next.js — Enrichment Helpers

```typescript
// src/lib/sentry/enrichment.ts
import * as Sentry from "@sentry/nextjs"

// --- User identity ---
export function setSentryUser(user: { id: string; email?: string; username?: string }) {
  Sentry.setUser(user)
}

export function clearSentryUser() {
  Sentry.setUser(null)
}

// --- Custom contexts ---
export function setSentryAIContext(data: {
  operation: string
  model: string
  entityType?: string
  entityId?: string
}) {
  Sentry.setContext("ai_operation", data)
}

export function setSentrySyncContext(data: {
  source: string
  operation: string
  entityCount?: number
  userId?: string
}) {
  Sentry.setContext("sync_operation", data)
}

// --- Breadcrumb categories ---
export const BREADCRUMB_CATEGORIES = {
  EXTERNAL_API: "external-api",
  AI_OPERATION: "ai-operation",
  SYNC_OPERATION: "sync-operation",
  AUTH: "auth",
} as const

export function addExternalApiBreadcrumb(data: {
  service: string
  method: string
  url: string
  status?: number
}) {
  Sentry.addBreadcrumb({
    category: BREADCRUMB_CATEGORIES.EXTERNAL_API,
    message: `${data.method} ${data.url}`,
    level: data.status && data.status >= 400 ? "error" : "info",
    data,
  })
}

// --- Custom fingerprinting for upstream errors ---
export function captureUpstreamError(
  error: Error,
  service: string,
  extra?: Record<string, unknown>,
) {
  Sentry.captureException(error, {
    fingerprint: ["upstream-service", service],
    tags: { errorType: "upstream", service },
    extra,
  })
}
```


### Frontend (Vue)

```typescript
// src/sentry.ts
import * as Sentry from '@sentry/vue'
import type { App } from 'vue'

export function initSentry(app: App) {
  Sentry.init({
    app,
    dsn: import.meta.env.VITE_SENTRY_DSN,
    environment: import.meta.env.MODE,
    release: import.meta.env.VITE_SENTRY_RELEASE,
    integrations: [
      Sentry.browserTracingIntegration(),
    ],
    tracesSampleRate: import.meta.env.PROD ? 0.1 : 1.0,
  })
}
```

```typescript
// vite.config.ts
import { sentryVitePlugin } from '@sentry/vite-plugin'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [
    // framework plugin here; Sentry goes last
    sentryVitePlugin({
      org: process.env.SENTRY_ORG,
      project: process.env.SENTRY_PROJECT,
      authToken: process.env.SENTRY_AUTH_TOKEN,
    }),
  ],
})
```

With `build.sourcemap` unset, the plugin generates hidden source maps, uploads
them and deletes them from the output. If you set `build.sourcemap` yourself,
add `sourcemaps: { delete: true }`, or the maps ship with the app.


### Python

```python

# sentry_init.py
import os
import sentry_sdk

def init_sentry():
    sentry_sdk.init(
        dsn=os.getenv('SENTRY_DSN'),
        environment=os.getenv('SENTRY_ENVIRONMENT', 'development'),
        release=os.getenv('SENTRY_RELEASE'),
        traces_sample_rate=0.1 if os.getenv('SENTRY_ENVIRONMENT') == 'production' else 1.0,
    )
```


### Node.js

```javascript
// instrument.js (run as: node --import ./instrument.js app.js)
import * as Sentry from '@sentry/node'

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  release: process.env.SENTRY_RELEASE,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
})
```


## CI/CD Integration


### Recommended GitHub Actions Workflow Addition

```yaml
- name: Create Sentry Release
  uses: getsentry/action-release@v3.9.2
  env:
    SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
    SENTRY_ORG: your-org
    SENTRY_PROJECT: your-project
  with:
    environment: production
    sourcemaps: './dist'
```


### Next.js Container Build Optimization

For Docker builds where source map upload happens in CI (not during build):

```dockerfile

# Skip Sentry webpack plugin during container build
ARG NEXT_PUBLIC_SENTRY_SKIP_BUILD=1
```

This saves ~1GB memory and significant build time. Source maps are uploaded separately via CI/CD.


## Recommended Sample Rates

| Feature | Production | Development |
|---------|-----------|-------------|
| `tracesSampleRate` | 0.1 (10%) | 1.0 (100%) |
| `replaysSessionSampleRate` | 0.1 (10%) | 0.0 (disabled) |
| `replaysOnErrorSampleRate` | 1.0 (100%) | 1.0 (100%) |
| `profileSessionSampleRate` | 1.0 (of sampled) | 1.0 |
