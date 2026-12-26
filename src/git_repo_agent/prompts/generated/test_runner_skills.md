## test-run

## Your task

**Delegate this task to the `test-runner` agent.**

Use the Agent tool with `subagent_type: testing-plugin:test-runner` to run tests with the appropriate framework. Pass all the context gathered in [Context](#context) and the parsed parameters to the agent.

The test-runner agent should:

1. **Detect project type and test framework**:
   - Python: pytest, unittest
   - Node.js: vitest, jest, mocha
   - Rust: cargo test
   - Go: go test

2. **Run appropriate test command**:
   - Apply test pattern if provided
   - Enable coverage if requested
   - If `--watch`: start the watcher in the background and report its first run; a watcher never exits, so a foreground call only ends at the timeout

3. **Analyze results**:
   - Parse test output for pass/fail counts
   - Identify failing tests with clear error messages
   - Extract coverage metrics if available

4. **Provide concise summary**:
   ```
   Tests: [PASS|FAIL]
   Passed: X | Failed: Y | Duration: Zs

   Failures (if any):
   - test_name: Brief error (file:line)

   Coverage: XX% (if requested)
   ```

5. **Suggest next actions**:
   - If failures: specific fix recommendations
   - If coverage gaps: areas needing tests
   - If slow: optimization suggestions

Provide the agent with:
- All context from [Context](#context)
- The parsed parameters (pattern, --coverage, --watch)
- Any specific test configuration detected

The agent has expertise in:
- Multi-framework test execution
- Test failure analysis and debugging
- Coverage reporting and gap identification
- Tiered test execution (unit, integration, e2e)

---

## test-report

## Cached Result Locations

| Framework | Location | Holds |
|-----------|----------|-------|
| pytest | `.pytest_cache/v/cache/lastfailed`, `nodeids` | Failed test ids and all known ids; no pass or skip counts |
| Vitest | `node_modules/.vite/vitest/*/results.json` | Per file: failed or not, duration, names of failed tests |
| Playwright | `test-results/.last-run.json`, `playwright-report/` | Status and ids of failed tests; HTML report if that reporter is on |
| Any runner | JUnit XML or JSON file the project's config or CI writes | Full counts, durations, messages |
| Coverage | `coverage/`, `htmlcov/`, `coverage.xml`, `coverage.out`, `lcov.info` | Coverage only, not test results |

Jest, Cargo and Go keep no results in the project; for them only
a report file counts. The timestamp is the file's modification time.


## Behavior

1. **Find Latest Results**:
   - Check cache directories
   - Parse last run timestamp
   - Extract pass/fail counts
   - If no cache location exists, report `no data` (see [Output Format](#output-format)) and stop

2. **Coverage Summary** (if --coverage):
   - Read coverage reports
   - Show percentage vs target
   - List uncovered files

3. **Flaky Detection** (if --flaky):
   - Compare recent runs, when more than one report file exists: the caches keep the last run only
   - Identify tests with inconsistent results
   - Flag suspected flaky tests

4. **History** (if --history):
   - Show up to the last 5 runs from dated report files; with one run on disk, report `no data`
   - Track pass rate trend
   - Identify regression patterns


## Output Format

Fill every `<...>` slot from a file you actually read in Behavior step 1. A
slot with no backing file is reported as `no data`; never estimate or carry over
a number.

**When no cached results exist** (none of the locations in
[Cached Result Locations](#cached-result-locations) is present), print only:

```

## Test Status: no data

No cached test results found (checked: <locations checked>).
Run `/test:quick` to produce results.
```

Otherwise:

```

## Test Status (last run: <timestamp from the result file>)

| Tier        | Passed   | Failed   | Skipped   |
|-------------|----------|----------|-----------|
| <tier>      | <passed> | <failed> | <skipped> |

**Coverage**: <percent from the coverage report, or "no data"> (target: <target, if configured>)


### Recent Failures
- <test id>: <error type> (<file>:<line>)


### Flaky Tests (if --flaky)
- <test id>: <failures> failures in last <runs> runs


### Suggested Actions
- Run `/test:quick` to verify current state
- Use `/test:consult coverage` for gap analysis
```


## Post-Actions

- If failures exist: Suggest `/test:quick` to verify current state
- If coverage low: Suggest `/test:consult coverage`
- If flaky detected: Suggest `/test:consult flaky`
- If stale (> 1 hour): Suggest running `/test:quick` or `/test:full`

---

## test-tier-selection

# Test Tier Selection

Automatic guidance for selecting appropriate test tiers based on change context and scope.


## Test Tier Definitions

Tiers are defined by **scope**; the durations are budgets, not the definition.

| Tier | Scope | Budget | When to Run |
|------|-------|--------|-------------|
| **Unit** | One unit through its public interface; doubles only at slow or non-deterministic boundaries | < 30s total | After every code change |
| **Integration** | One boundary per test: DB, filesystem, one HTTP service (real or stub server), one contract | < 5min | When the change touches that boundary |
| **E2E** | A few critical user journeys through the deployed stack | < 30min | When a journey's wiring changed, and in CI before deploy |


## Decision Matrix

Push tests down: a tier is required only when a lower tier cannot see the fault.
E2E covers the critical journeys, not every feature (Fowler/Vocke, *The Practical Test Pyramid*).


### Change Type → Test Tier

| Change Type | Unit | Integration | E2E |
|-------------|------|-------------|-----|
| Single function fix | Required | Skip | Skip |
| New feature, logic only | Required | Skip | Skip |
| New feature crossing a boundary (DB, HTTP, queue, file format) | Required | Required (that boundary) | Skip |
| Refactoring, no behaviour change | Required | Run if boundary code moved | Skip |
| API change (request/response shape) | Required | Required + contract tests | Only if a critical journey uses it |
| UI change, component behaviour | Required (component test) | Skip | Only if a critical journey's flow changed |
| Database schema or query | Required | Required | Skip unless a migration runs at deploy |
| Auth / session / routing wiring | Required | Required | Required |
| Config or dependency bump | Required | Required | Optional |


## Escalation Signals

**Escalate to Integration when:**
- The change crosses a boundary a unit test replaces with a double
- Queries, serialization, or a file/wire format changed
- A contract with another service or repo changed

**Escalate to E2E when:**
- Wiring between deployed components changed (routing, auth, config)
- A critical user journey's steps changed
- Never only "because it is a PR": CI runs E2E; locally it is opt-in

**A high-level failure with no lower-level failure** means a unit or integration test is missing. Write it before fixing.


## Commands by Tier

```bash

# Tier 1: Unit (fast feedback)
/test:quick


# Tier 2: Integration (when the change touches a boundary)
/test:run tests/integration


# Tier 3: E2E (CI, or when a critical journey changed)
/test:full
```


## Escalation Beyond Running Tests

| Situation | Use |
|---|---|
| New module, coverage drop > 5%, > 3 flaky tests, framework or layering question | `/test:consult` |
| Several failures to execute and summarise | `testing-plugin:test-runner` agent |
| Integration failure with unclear cause, timing or concurrency flake | `agents-plugin:debug` agent |


### After Small Change
```
1. Run /test:quick
2. If pass: Continue working
3. If fail: Fix immediately
```


### After Feature Completion
```
1. Run /test:full --coverage
2. Check coverage targets met
3. If gaps: /test:consult coverage
```


### Before Commit/PR
```
1. Run the tiers the matrix requires
2. Leave the full E2E run to CI unless a critical journey changed
3. Review coverage report
```


### For New Features
```
1. /test:consult new-feature
2. Write tests (TDD)
3. Run /test:quick during development
4. Run /test:full before PR
```


## Activation Triggers

This skill auto-activates when:
- User mentions "test", "run tests", "testing"
- After code modification by Claude
- During TDD workflow
- When `/test:*` commands invoked
- When discussing test strategy

---

## test-analyze

# Test Analysis and Fix Planning

Analyzes test results from any testing framework, uses PAL planner to create a systematic fix strategy, and delegates fixes to appropriate subagents.


## Usage

```bash
/test:analyze <results-path> [--type <test-type>] [--focus <area>]
```


## Subagent Routing

**This table is the single source of truth for delegation.** Every `subagent_type` this skill dispatches is listed in this table; no other section restates it. The values are plugin-qualified `plugin:agent` IDs — the form the `Task`/`Agent` tool resolves for plugin-provided agents (a bare name only resolves for user- or project-level agents in `~/.claude/agents/` or `.claude/agents/`).

It is also the contract the workflow harness's `category` enum and `AGENT_FOR` map encode — **edit them together.** `scripts/check-subagent-types.sh` fails CI if any value here stops resolving to a real `plugins/agents-plugin/agents/*.md`.

| Issue category | Triggers | Dispatch | Focus to pass |
|---|---|---|---|
| Accessibility violations | WCAG, ARIA, colour contrast, keyboard nav | `subagent_type: agents-plugin:review` | WCAG 2.1 compliance, semantic HTML, ARIA best practices |
| Security vulnerabilities | XSS, SQLi, CSRF, auth bypass | `subagent_type: agents-plugin:security-audit` | OWASP Top 10, input validation, authentication |
| Performance issues | Slow tests/queries, memory leaks, timeouts | `subagent_type: agents-plugin:performance` | Profiling, bottleneck identification, optimization |
| Code quality / smells | Duplication, complexity, coupling, maintainability | `subagent_type: agents-plugin:refactor` | SOLID principles, DRY, behaviour-preserving restructure |
| Flaky tests / test infrastructure | Race conditions, timing, shared state, isolation | `subagent_type: agents-plugin:test` | Test stability, isolation, determinism |
| Integration failures | Failing behaviour needing root-cause diagnosis | `subagent_type: agents-plugin:debug` | Root cause, minimal fix, verification |
| Build / CI failures | Pipeline errors, dependency issues | `subagent_type: agents-plugin:ci` | GitHub Actions, dependency management, caching |
| Documentation gaps | Missing docs, outdated examples | `subagent_type: agents-plugin:docs` | API docs, test documentation, migration guides |


## Workflow harness (template)

`workflows/test-analyze.workflow.js` ships beside this skill. **It is a TEMPLATE to adapt,
not a script to run verbatim.** Read it, then rewrite it for the work in front of you.

**Adapt freely:** the agent prompts, the severity vocabulary, the result-file globs and
format hints for your test framework, the `--focus` weighting, and the verification
command each plan agent is told to emit. The parse stage runs on
`agents-plugin:lean-reader` (Haiku 5.5, no CLAUDE.md, Read/Grep/Glob only), so its
brief must carry everything it needs. Without `agents-plugin`, drop its `agentType`.

**Preserve across any adaptation:** (a) the fan-out width comes from the `AGENT_FOR`
table above — one agent per *agent type*, never a prose "for each failure", which is what
caps the harness at 8 concurrent agents; (b) the `category` and `severity` enums in
`RoutedFailuresSchema`, which force every failure either onto a route or into
`unroutable[]` with a stated reason instead of the nearest-looking row; (c) the
`parallel()` barrier before Synthesize — group agents emit `depends_on` edges pointing at
failures in *other* groups, so the ordering only exists once every group has returned.

**Agent budget:** 2 + agent types — parse and synthesize, plus one planning agent
per routed agent type (at most 8, the `AGENT_FOR` table). The scale guard asks
before every run, because the groups are derived from the parsed failures.

**Skip the harness when:** there are fewer than 5 routable failures — the script returns
`{mode:'inline'}` at that floor, because below it one opus agent per category costs more
than the linear pass. That floor is a hard bound, not a tunable knob. The steps below
remain the authoritative description of *what* each stage must produce; the harness only
fixes *how* the work is split.

Two consequences of running the harness:

- **The harness surrenders `mcp__pal__planner`.** A workflow script cannot reach MCP
  tools, so the dependency edges in the merged plan are *inferred by the group agents*,
  not planned. A run that genuinely needs PAL planning (Step 2 below) should stay inline.
- **`context: fork` stays, and it is not what justifies the harness.** The pin lives in
  `scripts/plugin-compliance-check.sh` (the `for fork_skill in` loop inside
  `check_skill_body()` — cited by name, because a line number in that file drifts every
  time a regression guard is inserted) and is unchanged by this template. Per
  `.claude/rules/workflow-vs-skill.md` § "The `context: fork` corollary", fork already
  bought context isolation for free — so this harness has to earn its tokens by
  **splitting** the planning work across agent types behind a real barrier, which it does.
  The `parallel()` width is capped at the fixed agent-type set (8) precisely so it does
  not become the wide fan-out `.claude/rules/skill-fork-context.md` warns about.

---

**Prompt:**

Analyze test results from `<results-path>` and create a systematic fix plan.

Bind the three values from `$ARGUMENTS` first (see [Parameters](#parameters)) —
they come from the **caller**, and nothing substitutes them for you:

| Value | Source | When absent |
|---|---|---|
| `<results-path>` | first non-flag token (required) | ask for it; do not guess a path |
| `<test-type>` | `--type <test-type>` | auto-detect from the result files' formats and content |
| `<focus-area>` | `--focus <area>` | analyze all areas with no prioritization bias |

**Step 1: Analyze Test Results**

Read the test result files from `<results-path>` and extract:
- Failed tests with error messages
- Warnings and deprecations
- Performance metrics (if available)
- Coverage gaps (if available)
- Categorize by: severity (critical/high/medium/low), type (functional/security/performance/accessibility)

**Step 2: Use PAL Planner**

Call `mcp__pal__planner` (no model call; omit `model`) to create a systematic fix plan:
- Step 1: Summarize findings and identify root causes
- Step 2: Prioritize issues (impact × effort matrix)
- Step 3: Break down fixes into actionable tasks
- Step 4: Identify dependencies between fixes
- Step 5: Assign each fix category to appropriate subagent
- Continue planning steps as needed for complex scenarios

**Step 3: Subagent Delegation Strategy**

For each issue category found, look it up in the **Subagent Routing** table above and dispatch a `Task` with that row's `subagent_type` (a plugin-qualified `plugin:agent` ID) and that row's focus. Do not invent a `subagent_type` that is absent from the table — an unlisted value does not resolve and the dispatch fails.

**Step 4: Create Execution Plan**

For each subagent assignment:
1. **Context**: What files/areas need attention
2. **Objective**: Specific fix goal
3. **Success Criteria**: How to verify the fix
4. **Dependencies**: What must be done first
5. **Verification**: Commands to re-run tests

**Step 5: Present Summary**

Provide:
- 📊 **Issue Breakdown**: Count by category and severity
- 🎯 **Priorities**: Top 3-5 issues to fix first
- 🤖 **Subagent Plan**: Which agents will handle what
- ✅ **Next Steps**: Concrete actions to take
- 🔍 **Verification**: How to confirm fixes worked

When a `<focus-area>` was bound: prioritize issues related to that area and give
the relevant subagents extra context about it. When none was passed, skip this —
do not invent a focus.

**Documentation-First Reminder**: Before implementing fixes, research relevant documentation using context7 to verify:
- Test framework best practices
- Accessibility standards (WCAG 2.1)
- Security patterns (OWASP)
- Performance optimization techniques

**TDD Workflow**: Follow RED → GREEN → REFACTOR:
1. Verify tests fail (RED) ✓ (already done)
2. Implement minimal fix (GREEN)
3. Refactor for quality
4. Re-run tests to confirm

Proceed with the analysis and planning now — this skill runs `context: fork`
and cannot wait for a reply. Present the completed Step 5 summary as the
deliverable; the caller reviews the plan after the fact, not before it.

---

## test-quality-analysis

# Test Quality Analysis


## Core Expertise

**Test Quality Dimensions**
- **Correctness**: Tests verify the right behavior
- **Reliability**: Tests are deterministic and not flaky
- **Maintainability**: Tests are easy to understand and modify
- **Performance**: Tests run quickly
- **Coverage**: Tests cover critical code paths
- **Isolation**: Tests don't depend on external state


## Test Smells - Quick Reference

| Smell | Symptom | Fix |
|-------|---------|-----|
| **Overmocking** | 3+ mocks per test; mocking pure functions | Mock only I/O boundaries; use real implementations |
| **Fragile tests** | Break on refactor without behavior change | Test public APIs; use semantic selectors |
| **Flaky tests** | Non-deterministic pass/fail | Proper async/await; mock time; ensure isolation |
| **Test duplication** | Copy-pasted setup across tests | Extract to `beforeEach()`, fixtures, helpers |
| **Cross-tier duplication** | One behaviour asserted in unit *and* E2E | Keep the lowest tier that catches it; drop the higher copy |
| **Testing private methods** | `_private` imports, reflection | Test via the public API; extract a class if needed |
| **Slow tests** | Suite > 10s for unit tests | `beforeAll()` for expensive setup; parallelize |
| **Poor assertions** | `toBeDefined()`, no assertions, mock-only assertions | Specific matchers; assert outputs and state |
| **Insufficient coverage** | Critical paths untested | 80%+ on business logic; test error paths and boundaries |
| **Real user environment** | Test spawns git/CLIs or touches config with the developer's `HOME` | Temp `HOME` + `XDG_*_HOME` + `GIT_CONFIG_GLOBAL`; see [Tests That Reach the Real User Environment](#tests-that-reach-the-real-user-environment) |


## Test Doubles

Meszaros: **stub** returns canned answers, **spy** records calls, **mock** asserts expected calls, **fake** is a working light implementation (in-memory repo, stub HTTP server).

| Choice | Use when | Not when |
|---|---|---|
| Real collaborator (sociable) | Fast and deterministic | Network, clock, randomness, another team's code |
| Stub / fake | You need its *answers* | You are tempted to assert on how it was called |
| Mock (call assertions) | The call *is* the behaviour (sent email, published event) | The call is an implementation detail of computing a value |
| Stub HTTP server | Narrow integration test of your client | No contract test pins the stub to the provider |

Solitary tests (all collaborators doubled) break on refactors: default to sociable.


## Analysis Tools


### TypeScript/JavaScript

```bash
npx vitest run --coverage                      # Coverage report
npx vitest run --coverage --coverage.thresholds.lines=80  # Threshold check
npx vitest run --reporter=verbose              # Find slow tests
```


### Python

```bash
uv run pytest --cov --cov-report=term-missing  # Coverage with missing lines
uv run pytest --cov --cov-fail-under=80        # Threshold check
uv run pytest --durations=10                   # Find slow tests
```


## Key Anti-Patterns


### Testing Implementation vs Behavior

```typescript
// BAD: Testing how
test('uses correct algorithm', () => {
  const spy = vi.spyOn(Math, 'sqrt')
  calculateDistance({ x: 0, y: 0 }, { x: 3, y: 4 })
  expect(spy).toHaveBeenCalled()
})

// GOOD: Testing what
test('calculates distance correctly', () => {
  const distance = calculateDistance({ x: 0, y: 0 }, { x: 3, y: 4 })
  expect(distance).toBe(5)
})
```


### Weak Assertions

```typescript
// BAD
expect(users).toBeDefined()     // Too vague
expect(mockAPI).toHaveBeenCalled() // Testing mock, not behavior

// GOOD
expect(user).toMatchObject({
  id: expect.any(Number),
  name: 'John',
  email: 'john@example.com',
})
```


### Missing Coverage

```typescript
// BAD: Only tests happy path
test('applies discount', () => {
  expect(calculateDiscount(100, 'SAVE20')).toBe(80)
})

// GOOD: Tests all paths
describe('calculateDiscount', () => {
  it('applies SAVE20', () => expect(calculateDiscount(100, 'SAVE20')).toBe(80))
  it('applies SAVE50', () => expect(calculateDiscount(100, 'SAVE50')).toBe(50))
  it('invalid coupon', () => expect(calculateDiscount(100, 'INVALID')).toBe(100))
  it('no coupon', () => expect(calculateDiscount(100)).toBe(100))
})
```


### Tests That Reach the Real User Environment

A test that spawns `git`, `gh`, or any CLI with a login, or that reads or writes config, credentials or tokens, inherits the developer's real home directory. A cleanup or logout step in such a test can delete the live login. Point every user-level location at a temp dir before the first spawn:

| Variable | Why |
|----------|-----|
| `HOME` | `~`, `os.homedir()` (Node) and `Path.home()` resolve from it on POSIX |
| `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME` | An exported value is an absolute path and survives a `HOME` change. git reads `$XDG_CONFIG_HOME/git/config`; `gh` keeps `hosts.yml` under it. With `XDG_CONFIG_HOME=~/.config` exported, `HOME=$(mktemp -d) gh auth status` still lists the real account |
| `GIT_CONFIG_GLOBAL` | Replaces both global files (`~/.gitconfig` and the XDG one). Point it at a file in the temp dir so `git config --global` writes land there |
| `GIT_CONFIG_NOSYSTEM=1` | Skips the system-level config |

Also unset the `GIT_DIR` family, which overrides `git -C <sandbox>` — see [issue #1745](https://github.com/laurigates/claude-plugins/issues/1745) for the list and why a partial unset is not enough. OS keychains (macOS Keychain, `gh`'s `keyring` store) live outside `HOME`, so a test of login or logout must stub the CLI or credential helper rather than call it.

```python

# conftest.py
@pytest.fixture(autouse=True)
def isolated_home(tmp_path, monkeypatch):
    home = tmp_path / "home"
    home.mkdir()
    monkeypatch.setenv("HOME", str(home))
    for xdg, sub in [("CONFIG", ".config"), ("DATA", ".local/share"),
                     ("STATE", ".local/state"), ("CACHE", ".cache")]:
        monkeypatch.setenv(f"XDG_{xdg}_HOME", str(home / sub))
    monkeypatch.setenv("GIT_CONFIG_GLOBAL", str(home / ".gitconfig"))
    monkeypatch.setenv("GIT_CONFIG_NOSYSTEM", "1")
    for var in ("GIT_DIR", "GIT_WORK_TREE", "GIT_INDEX_FILE", "GIT_OBJECT_DIRECTORY",
                "GIT_COMMON_DIR", "GIT_NAMESPACE", "GIT_PREFIX"):
        monkeypatch.delenv(var, raising=False)
```

`monkeypatch` edits `os.environ`, so `subprocess` children inherit it. A path computed at import time (`CONFIG = Path.home() / ".tool"` at module level) was resolved before the fixture ran; patch that constant too, or resolve it lazily.

| Runner | Idiom |
|--------|-------|
| Vitest | `vi.stubEnv('HOME', dir)` (and the rest; `vi.stubEnv(name, undefined)` unsets) inside `beforeEach` in a `setupFiles` module. With `unstubEnvs: true` stubs are restored before every test, so a top-level stub would not persist |
| Bun | Set the variables outside the process (`HOME=$(mktemp -d) bun test`, or in the `package.json` / `justfile` recipe). In Bun 1.4.3, assigning `process.env.HOME` at runtime does not change `os.homedir()` or the default env of `Bun.spawn`; only `node:child_process` sees it |
| Shell | `TEST_HOME=$(mktemp -d) \|\| exit 1`, then export `HOME`, the four `XDG_*_HOME` variables, `GIT_CONFIG_GLOBAL` and `GIT_CONFIG_NOSYSTEM=1`, and `unset` the `GIT_DIR` family before the first git command. The `\|\| exit 1` guards the empty-`mktemp` case (#1692) |


## Test Structure (AAA Pattern)

```typescript
test('user registration flow', async () => {
  // Arrange
  const userData = { email: 'user@example.com', password: 'secure123' }
  const mockEmailService = vi.fn()

  // Act
  const user = await registerUser(userData, mockEmailService)

  // Assert
  expect(user).toMatchObject({ email: 'user@example.com', emailVerified: false })
  expect(mockEmailService).toHaveBeenCalledWith('user@example.com', expect.any(String))
})
```


## References

- Test Smells: https://testsmells.org/
- Test Double Patterns: https://martinfowler.com/bliki/TestDouble.html
- Testing Best Practices: https://kentcdodds.com/blog/common-mistakes-with-react-testing-library


# Test Quality Analysis - Reference

Detailed reference material for test quality analysis, test smell examples, and best practices.


## Test Smells - Detailed Examples


### Overmocking

**Problem**: Mocking too many dependencies, making tests fragile and disconnected from reality.

```typescript
// BAD: Overmocked
test('calculate total', () => {
  const mockAdd = vi.fn(() => 10)
  const mockMultiply = vi.fn(() => 20)
  const mockSubtract = vi.fn(() => 5)

  // Testing implementation, not behavior
  const result = calculate(mockAdd, mockMultiply, mockSubtract)
  expect(result).toBe(15)
})

// GOOD: Mock only external dependencies
test('calculate order total', () => {
  const mockPricingAPI = vi.fn(() => ({ tax: 0.1, shipping: 5 }))

  const order = { items: [{ price: 10 }, { price: 20 }] }
  const total = calculateTotal(order, mockPricingAPI)

  expect(total).toBe(38) // 30 + 3 tax + 5 shipping
})
```

**Detection**:
- More than 3-4 mocks in a single test
- Mocking internal utilities or pure functions
- Mocking data structures or value objects
- Complex mock setup that mirrors production code

**Fix**:
- Mock only I/O boundaries (APIs, databases, filesystem)
- Use real implementations for business logic
- Extract testable pure functions
- Consider integration tests instead


### Fragile Tests

**Problem**: Tests break with unrelated code changes.

```typescript
// BAD: Fragile selector
test('submits form', async ({ page }) => {
  await page.locator('.form-container > div:nth-child(2) > button').click()
})

// GOOD: Semantic selector
test('submits form', async ({ page }) => {
  await page.getByRole('button', { name: 'Submit' }).click()
})
```

```python

# BAD: Tests implementation details
def test_user_creation():
    user = User()
    user._internal_id = 123  # Testing private attribute
    assert user._internal_id == 123


# GOOD: Tests public interface
def test_user_creation():
    user = User(id=123)
    assert user.get_id() == 123
```

**Detection**:
- Tests break when refactoring without changing behavior
- Assertions on private methods or attributes
- Brittle CSS selectors in E2E tests
- Testing implementation details vs. behavior

**Fix**:
- Test public APIs, not internal implementation
- Use semantic selectors (role, label, text)
- Follow the "test behavior, not implementation" principle
- Test through public APIs and behavioral boundaries


### Flaky Tests

**Problem**: Tests pass or fail non-deterministically.

```typescript
// BAD: Race condition
test('loads data', async () => {
  fetchData()
  await new Promise(resolve => setTimeout(resolve, 1000))
  expect(data).toBeDefined()
})

// GOOD: Proper async handling
test('loads data', async () => {
  const data = await fetchData()
  expect(data).toBeDefined()
})
```

```python

# BAD: Time-dependent test
def test_expires_in_one_hour():
    token = create_token()
    time.sleep(3601)
    assert token.is_expired()


# GOOD: Inject time dependency
def test_expires_in_one_hour():
    now = datetime(2024, 1, 1, 12, 0)
    future = datetime(2024, 1, 1, 13, 1)
    token = create_token(now)
    assert token.is_expired(future)
```

**Detection**:
- Test passes locally but fails in CI
- Test fails when run in different order
- Tests with arbitrary `sleep()` or `setTimeout()`
- Timing-dependent assertions

**Fix**:
- Use proper async/await patterns
- Mock time and dates
- Use explicit waiting mechanisms (waitFor, assertions with retries)
- Ensure test isolation
- Reset shared state between tests


### Test Duplication

**Problem**: Similar test logic repeated across multiple tests.

```typescript
// BAD: Duplicated setup
test('user can edit profile', async ({ page }) => {
  await page.goto('/login')
  await page.fill('[name=email]', 'user@example.com')
  await page.fill('[name=password]', 'password')
  await page.click('button[type=submit]')
  await page.goto('/profile')
  // Test logic...
})

test('user can view settings', async ({ page }) => {
  await page.goto('/login')
  await page.fill('[name=email]', 'user@example.com')
  await page.fill('[name=password]', 'password')
  await page.click('button[type=submit]')
  await page.goto('/settings')
  // Test logic...
})

// GOOD: Extract to fixture/helper
async function loginAsUser(page) {
  await page.goto('/login')
  await page.fill('[name=email]', 'user@example.com')
  await page.fill('[name=password]', 'password')
  await page.click('button[type=submit]')
}

test('user can edit profile', async ({ page }) => {
  await loginAsUser(page)
  await page.goto('/profile')
  // Test logic...
})
```

**Detection**:
- Copy-pasted test setup code
- Similar assertion patterns across tests
- Repeated fixture or mock configurations

**Fix**:
- Extract common setup to `beforeEach()` hooks
- Create reusable fixtures or test helpers
- Use parameterized tests for similar scenarios
- Apply DRY principle to test code


### Slow Tests

**Problem**: Tests take too long to run, slowing down feedback loop.

```typescript
// BAD: Unnecessary setup in every test
describe('User API', () => {
  beforeEach(async () => {
    await database.migrate() // Slow!
    await seedDatabase()     // Slow!
  })

  test('creates user', async () => {
    const user = await createUser({ name: 'John' })
    expect(user.name).toBe('John')
  })

  test('updates user', async () => {
    const user = await createUser({ name: 'John' })
    const updated = await updateUser(user.id, { name: 'Jane' })
    expect(updated.name).toBe('Jane')
  })
})

// GOOD: Shared expensive setup
describe('User API', () => {
  beforeAll(async () => {
    await database.migrate()
    await seedDatabase()
  })

  beforeEach(async () => {
    await cleanUserTable() // Fast!
  })

  // Tests...
})
```

**Detection**:
- Test suite takes > 10 seconds for unit tests
- Unnecessary database migrations in tests
- No parallelization of independent tests
- Excessive E2E tests for unit-testable logic

**Fix**:
- Use `beforeAll()` for expensive one-time setup
- Mock external dependencies
- Run tests in parallel
- Push tests down the pyramid (more unit, fewer E2E)
- Use in-memory databases or test doubles


### Poor Assertions

**Problem**: Weak or missing assertions that don't verify behavior.

```typescript
// BAD: No assertion
test('creates user', async () => {
  await createUser({ name: 'John' })
  // No verification!
})

// BAD: Weak assertion
test('returns users', async () => {
  const users = await getUsers()
  expect(users).toBeDefined() // Too vague!
})

// BAD: Assertion on mock
test('calls API', async () => {
  const mockAPI = vi.fn()
  await service.fetchData(mockAPI)
  expect(mockAPI).toHaveBeenCalled() // Testing mock, not behavior
})

// GOOD: Strong, specific assertions
test('creates user with correct attributes', async () => {
  const user = await createUser({ name: 'John', email: 'john@example.com' })

  expect(user).toMatchObject({
    id: expect.any(Number),
    name: 'John',
    email: 'john@example.com',
    createdAt: expect.any(Date),
  })
})
```

**Detection**:
- Tests with no assertions
- Assertions only on mocks, not outputs
- Vague assertions (`toBeDefined()`, `toBeTruthy()`)
- Not testing edge cases or error conditions

**Fix**:
- Assert on actual outputs and side effects
- Use specific matchers
- Test both happy path and error cases
- Verify state changes, not just mock calls


### Insufficient Coverage

**Problem**: Critical code paths not tested.

```typescript
// Source code
function calculateDiscount(price: number, coupon?: string): number {
  if (coupon === 'SAVE20') return price * 0.8
  if (coupon === 'SAVE50') return price * 0.5
  return price
}

// BAD: Only tests happy path
test('applies SAVE20 discount', () => {
  expect(calculateDiscount(100, 'SAVE20')).toBe(80)
})

// GOOD: Tests all paths
describe('calculateDiscount', () => {
  it('applies SAVE20 discount', () => {
    expect(calculateDiscount(100, 'SAVE20')).toBe(80)
  })

  it('applies SAVE50 discount', () => {
    expect(calculateDiscount(100, 'SAVE50')).toBe(50)
  })

  it('returns original price for invalid coupon', () => {
    expect(calculateDiscount(100, 'INVALID')).toBe(100)
  })

  it('returns original price when no coupon provided', () => {
    expect(calculateDiscount(100)).toBe(100)
  })
})
```

**Detection**:
- Coverage below 80% for critical modules
- Untested error handling paths
- Missing edge case tests
- No tests for boundary conditions

**Fix**:
- Aim for 80%+ coverage on business logic
- Test error paths and exceptions
- Test boundary values (0, null, max values)
- Use mutation testing to find weak tests


## Coverage Analysis - Detailed Configuration


### TypeScript/JavaScript

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },
      // Without `include` a file that no test imports is missing from the
      // report, so the thresholds pass over it
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['**/types/**'],
    },
  },
})
```


### Python

```toml

# pyproject.toml
[tool.coverage.run]
source = ["src"]
branch = true
omit = ["*/tests/*", "*/test_*.py"]

[tool.coverage.report]
precision = 2
show_missing = true
skip_covered = false

[tool.coverage.html]
directory = "htmlcov"
```


## Best Practices Checklist


### Unit Test Quality (FIRST)

- [ ] **Fast**: Tests run in milliseconds
- [ ] **Isolated**: No dependencies between tests
- [ ] **Repeatable**: Same results every time
- [ ] **Self-validating**: Clear pass/fail without manual inspection
- [ ] **Timely**: Written alongside code (TDD)


### Mock Usage Guidelines

- [ ] Mock only external dependencies (APIs, databases, filesystem)
- [ ] Don't mock business logic or pure functions
- [ ] Don't mock data structures or value objects
- [ ] Use real implementations when possible
- [ ] Limit to 3-4 mocks per test maximum


### Test Coverage Goals

- [ ] 80%+ line coverage for business logic
- [ ] 100% coverage for critical paths (payment, auth, security)
- [ ] All error paths tested
- [ ] Boundary conditions tested
- [ ] Happy path and edge cases covered


### Test Naming

```typescript
// GOOD: Descriptive test names
test('calculateTotal adds tax and shipping to subtotal', () => {})
test('login fails with invalid credentials', () => {})
test('createUser throws ValidationError for invalid email', () => {})

// BAD: Vague test names
test('test1', () => {})
test('works correctly', () => {})
test('handles error', () => {})
```


### Test Structure (AAA Pattern)

```typescript
test('user registration flow', async () => {
  // Arrange: Setup test data and dependencies
  const userData = {
    email: 'user@example.com',
    password: 'secure123',  // gitleaks:allow
  }
  const mockEmailService = vi.fn()

  // Act: Execute the behavior being tested
  const user = await registerUser(userData, mockEmailService)

  // Assert: Verify the expected outcome
  expect(user).toMatchObject({
    email: 'user@example.com',
    emailVerified: false,
  })
  expect(mockEmailService).toHaveBeenCalledWith(
    'user@example.com',
    expect.any(String)
  )
})
```


## Code Review Checklist

When reviewing tests, check for:


### Correctness
- [ ] Tests verify actual behavior, not implementation
- [ ] Assertions are specific and meaningful
- [ ] Error cases are tested
- [ ] Edge cases are covered


### Reliability
- [ ] No flaky tests (timing, ordering issues)
- [ ] Proper async/await usage
- [ ] No arbitrary waits (`sleep`, `setTimeout`)
- [ ] Tests are isolated and independent


### Maintainability
- [ ] Test names clearly describe behavior
- [ ] Tests follow AAA pattern (Arrange, Act, Assert)
- [ ] Minimal code duplication
- [ ] Clear and focused assertions


### Performance
- [ ] Unit tests run in < 10 seconds total
- [ ] Expensive setup in `beforeAll()`, not `beforeEach()`
- [ ] Tests run in parallel when possible
- [ ] Mocks used for slow dependencies


### Coverage
- [ ] Critical paths have tests
- [ ] Coverage meets threshold (80%+)
- [ ] Both happy path and error cases covered
- [ ] Boundary conditions tested


## Refactoring Test Smells


### Overmocking Refactor

```typescript
// Before: Overmocked
test('processes order', () => {
  const mockValidator = vi.fn(() => true)
  const mockCalculator = vi.fn(() => 100)
  const mockFormatter = vi.fn(() => '$100.00')

  const result = processOrder(mockValidator, mockCalculator, mockFormatter)
  expect(result).toBe('$100.00')
})

// After: Mock only I/O
test('processes order and sends confirmation', async () => {
  const mockEmailService = vi.fn()

  const order = { items: [{ price: 50 }, { price: 50 }] }
  await processOrder(order, mockEmailService)

  expect(mockEmailService).toHaveBeenCalledWith(
    expect.objectContaining({
      total: 100,
      formattedTotal: '$100.00',
    })
  )
})
```


### Flaky Test Refactor

```typescript
// Before: Flaky
test('animation completes', async () => {
  triggerAnimation()
  await new Promise(resolve => setTimeout(resolve, 500))
  expect(isAnimationComplete()).toBe(true)
})

// After: Deterministic
test('animation completes', async () => {
  vi.useFakeTimers()

  triggerAnimation()
  await vi.advanceTimersByTimeAsync(500)

  expect(isAnimationComplete()).toBe(true)
})

// In a hook, so that it also runs when the test fails.
// vi.restoreAllMocks() does not restore the timers
afterEach(() => {
  vi.useRealTimers()
})
```


## Common Anti-Patterns


### Testing Implementation Details

```typescript
// BAD
test('uses correct algorithm', () => {
  const spy = vi.spyOn(Math, 'sqrt')
  calculateDistance({ x: 0, y: 0 }, { x: 3, y: 4 })
  expect(spy).toHaveBeenCalled() // Testing how, not what
})

// GOOD
test('calculates distance correctly', () => {
  const distance = calculateDistance({ x: 0, y: 0 }, { x: 3, y: 4 })
  expect(distance).toBe(5) // Testing output
})
```


### Mocking Too Much

```typescript
// BAD: Mocking everything
const mockAdd = vi.fn((a, b) => a + b)
const mockMultiply = vi.fn((a, b) => a * b)
const mockFormat = vi.fn((n) => `$${n}`)

// GOOD: Use real implementations
import { add, multiply, format } from './utils'
// Only mock external services
const mockPaymentGateway = vi.fn()
```


### Ignoring Test Failures

```typescript
// BAD: Skipping failing tests
test.skip('this test is broken', () => {
  // Don't leave broken tests!
})

// GOOD: Fix or remove
test('feature works correctly', () => {
  // Fixed implementation
})
```


## Full Tools and Commands Reference


### TypeScript/JavaScript

```bash

# Run tests with coverage (plain `vitest` stays in watch mode in a terminal)
npx vitest run --coverage


# Find slow tests
npx vitest run --reporter=verbose


# Watch mode for TDD
npx vitest --watch


# UI mode for debugging
npx vitest --ui


# Generate coverage report
npx vitest run --coverage --coverage.reporter=html
```


### Python

```bash

# Run tests with coverage
uv run pytest --cov


# Show missing lines
uv run pytest --cov --cov-report=term-missing


# Find slow tests
uv run pytest --durations=10


# Run only failed tests
uv run pytest --lf


# Generate HTML coverage report
uv run pytest --cov --cov-report=html
```


### Test Performance Analysis

```bash

# Vitest: Show slow tests
npx vitest run --reporter=verbose


# pytest: Show slowest tests
uv run pytest --durations=10


# pytest: Profile test execution (needs the pytest-profiling plugin)
uv run --with pytest-profiling pytest --profile


# Playwright: Trace for performance
npx playwright test --trace on
```
