# /blueprint:prp-create

Create a comprehensive PRP (Product Requirement Prompt) - a self-contained packet with all context an AI agent needs to deliver production code on first attempt.

**What is a PRP?** PRD + Curated Codebase Intelligence + Implementation Blueprint + Validation Gates = everything needed for reliable implementation.

**Usage**: `/blueprint:prp-create [feature-name]`

**Prerequisites**:
- Blueprint Development initialized (`docs/blueprint/` exists)
- Clear understanding of the feature to implement


## Execution

Execute the complete PRP creation workflow:


### Step 1: Verify prerequisites and understand requirements

1. If Blueprint not initialized → Error: "Run `/blueprint:init` first"
2. Ask user to describe the feature: "What feature needs to be implemented?"
   - Capture: Goal, why it matters, success criteria
3. Ask if this implements an existing PRD: "Does this implement an existing PRD or is it standalone?"
   - If PRD chosen → Store PRD ID for linking
4. Determine feature type (API endpoint, database, UI, integration, etc.)


### Step 2: Research codebase patterns

Use Explore agent to find existing patterns:

1. Similar features already implemented (identify existing patterns to follow)
2. Relevant file locations and integration points
3. Testing patterns used for similar features
4. Architecture decisions that affect this feature

Store findings with specific file paths and line numbers.


### Step 3: Research external documentation

For relevant libraries/frameworks, gather:

1. Official documentation sections (capture URLs with specific sections)
2. Known issues and gotchas from Stack Overflow / GitHub discussions
3. Best practices from documentation
4. Common implementation patterns

Use WebSearch/WebFetch as needed. Create or update curated rule entries if needed (see [REFERENCE.md](REFERENCE.md#creating-curated-rules)).


### Step 4: Generate PRP document ID and structure

Take the next PRP ID from the "Next PRP ID" line in [Context](#context), or run
`bash "${CLAUDE_SKILL_DIR}/../../scripts/blueprint-next-id.sh" --kind PRP`. It is
max(`id_registry.last_prp`, highest PRP id on disk) + 1 in `PRP-NNN` form, so a
PRP pulled in since the last registry update is not assigned again.

Create `docs/prps/[feature-name].md` with frontmatter and sections (see [REFERENCE.md](REFERENCE.md#prp-structure)).


### Step 5: Draft PRP content with research findings

Fill all required sections (see [REFERENCE.md](REFERENCE.md#prp-structure)):

1. **Context Framing**: One-sentence goal, business justification, target users, priority
2. **AI Documentation**:
   - Documentation references (URLs with specific sections)
   - Curated rule references (links to `.claude/rules/` library/pattern entries)
   - **Codebase Intelligence**: File paths, code snippets with line numbers, patterns to follow
   - **Known Gotchas**: Critical warnings with mitigations
3. **Implementation Blueprint**:
   - Architecture decision with rationale
   - Task breakdown (Required / Deferred / Nice-to-Have categories)
   - Order of implementation
4. **Test Strategy**: Test levels and critical test cases
5. **Validation Gates**: Executable commands (linting, type-checking, tests, coverage)
6. **Success Criteria**: Specific, testable acceptance criteria with metrics

Keep these six headings as written: `/blueprint:prp-execute` is blocked when one is missing.

**Critical**: All tasks must be explicitly categorized (see [REFERENCE.md](REFERENCE.md#task-categorization)).


### Step 6: Score confidence across dimensions

Rate each dimension 1-10:

| Dimension | Criteria |
|-----------|----------|
| **Context Completeness** | Are all file paths, code snippets, and references explicit? |
| **Implementation Clarity** | Is pseudocode clear enough for AI to follow? |
| **Gotchas Documented** | Are all known pitfalls documented with mitigations? |
| **Validation Coverage** | Are all validation gates with executable commands? |

The overall score is the average of the dimensions, rounded down to a whole number (`8/10`, never `8.5/10`: the schema and the readiness hook reject a decimal). Target: 7+ for execution, 9+ for subagent delegation.

If score < 7 → Return to Steps 2-3 to fill gaps.


### Step 7: Review and validate completeness

Verify checklist (see [REFERENCE.md](REFERENCE.md#review-checklist)):
- [ ] Goal is clear and specific
- [ ] Success criteria are testable
- [ ] All file paths are explicit (not "somewhere in...")
- [ ] Code snippets show actual patterns with line references
- [ ] Gotchas include mitigations
- [ ] Validation commands are copy-pasteable
- [ ] Confidence score is honest

The PostToolUse hook registers the new PRP in the manifest's `id_registry` when the file is written. To register it without the hook, run the same engine (`id_registry` is derived from frontmatter, so never edit it by hand):

```bash
bash "${CLAUDE_SKILL_DIR}/../../scripts/blueprint-autorun.sh" --registry-reconcile
```


### Step 8: Report PRP and prompt for next action

Display summary showing:
- PRP ID and location
- Feature summary and approach
- Context collected (curated rules, patterns, documentation)
- Linked documents (source PRD if applicable)
- Confidence score with breakdown
- Any gaps if score < 7

**If confidence >= 7**, offer user choices:
- Execute PRP now → `/blueprint:prp-execute [feature-name]`
- Create work-order for subagent → `/blueprint:work-order`
- Review and refine → Show file location and gaps
- Done for now → Exit (save for later execution)

**If confidence < 7**, offer user choices:
- Research more context → Use Explore agent for gaps
- Create curated rule entries → `/blueprint:curate-docs`
- Execute anyway (risky) → Proceed with warning
- Done for now → Save incomplete PRP


# blueprint-prp-create REFERENCE

Reference material for PRP document structure, section templates, task categorization, and quality checklists.


## PRP Structure

The frontmatter follows `schemas/prp.schema.json`. The six `## ` headings
`Context Framing`, `AI Documentation`, `Implementation Blueprint`,
`Test Strategy`, `Validation Gates` and `Success Criteria` are fixed:
`hooks/check-prp-readiness.sh` blocks `/blueprint:prp-execute` when one is
missing or renamed.

````markdown
---
id: PRP-NNN
created: YYYY-MM-DD
modified: YYYY-MM-DD
reviewed: YYYY-MM-DD
status: draft
confidence: N/10
domain: [kebab-case area, e.g. authentication]
implements: []      # e.g. [PRD-001]
relates-to: []      # e.g. [ADR-0003]
github-issues: []   # e.g. [42]
---


# Feature Name


## Context Framing


### Goal
[One sentence goal]


### Problem Statement
[Business justification for this feature]


### Target Users
[Who will use this feature]


### Priority
[P0/P1/P2 - impact and urgency]


## AI Documentation


### Documentation References
- [Library Name](https://docs.example.com/section) - Specific section explaining [what]
- [Framework Name](https://docs.example.com/api) - API endpoint for [feature]


### Curated Rule References
- `.claude/rules/lib-[library-name].md` - Patterns for [feature type]
- `.claude/rules/[pattern-name].md` - Integration pattern [X]


### Codebase Intelligence

**Existing Patterns to Follow:**
- File: `src/features/auth/routes.ts:23-45` - Shows authentication middleware pattern
- File: `test/features/auth/handlers.test.ts:1-30` - Shows testing pattern for routes

**Integration Points:**
- Route handler location: `src/features/[feature]/routes.ts`
- Test file location: `test/features/[feature]/handlers.test.ts`
- Middleware chain: Line 15-25 in `src/middleware.ts`


### Known Gotchas

| Gotcha | Impact | Mitigation |
|--------|--------|-----------|
| OAuth tokens expire in 1 hour | Feature breaks silently | Implement token refresh with 10-min buffer |
| Database connection pool limits | Performance degrades under load | Set pool size to CPU count * 4 |
| File upload size limit | Large files fail silently | Return 413 error with clear message |


## Implementation Blueprint


### Architecture Decision

**Chosen Approach**: [Pattern Name]

**Rationale**:
- [Why this approach]
- [What problem it solves]
- [Trade-offs considered]


### Required Tasks
1. Implement core API endpoint
   - Pseudocode: [High-level implementation outline]
   - Files: `src/features/[feature]/handlers.ts`
   - Dependencies: [List]

2. Add input validation
   - Patterns: Follow validation middleware from `src/middleware.ts`
   - Files: `src/features/[feature]/validators.ts`

3. Write unit tests
   - Strategy: [Specific test cases needed]
   - File: `test/features/[feature]/handlers.test.ts`


### Deferred Tasks (Phase 2)
4. Add caching layer
   - Reason: Requires Redis infrastructure decision
   - Follow-up: Create separate work-order after infrastructure ready

5. Add rate limiting
   - Reason: Needs capacity planning
   - Follow-up: Implement based on production metrics


### Nice-to-Have
6. Add OpenAPI docs generation
7. Add request logging middleware


## Test Strategy


### Test Levels
- **Unit tests**: Logic and error handling
- **Integration tests**: API endpoints with database
- **E2E tests**: User flows (if applicable)


### Critical Test Cases

```javascript
// Template for login endpoint tests
describe('POST /auth/login', () => {
  test('succeeds with valid credentials', async () => {
    // Arrange: Set up test data
    // Act: Make request
    // Assert: Verify response
  });

  test('fails with invalid credentials', async () => {
    // Validate error response
  });

  test('implements rate limiting', async () => {
    // Verify after 5 attempts within 1 minute, returns 429
  });
});
```


## Validation Gates

Execute these commands during and after implementation:

**Linting:**
```bash
npm run lint  # Expected: No errors
```

**Type Checking:**
```bash
npm run type-check  # Expected: No errors
```

**Unit Tests:**
```bash
npm test -- test/features/[feature]  # Expected: All pass
```

**Integration Tests:**
```bash
npm run test:integration -- test/features/[feature]  # Expected: All pass
```

**Coverage:**
```bash
npm run test:coverage  # Expected: >= 80% line coverage
```

**Security Scan:**
```bash
npm audit  # Expected: No vulnerabilities
```


## Success Criteria

- [ ] Criterion 1: [Specific, testable condition]
- [ ] Criterion 2: [Specific, testable condition]
- [ ] Criterion 3: [Performance baseline with metric]
- [ ] Criterion 4: [Security requirement]
````


### Field Values

| Field | Value |
|-------|-------|
| `status` | `draft` while the score is under 7, `ready` from 7 up; `/blueprint:prp-execute` sets `in-progress` and `complete` |
| `confidence` | A whole number, as `8/10` or `8`. Both the schema and the readiness hook reject a decimal |
| `domain` | Lowercase kebab-case, the vocabulary ADRs use |
| `.claude/rules/*.md` references | Name only files that exist: the readiness hook blocks on a missing one |


## Task Categorization


### Required Tasks
- **Definition**: Must be implemented for MVP
- **Execution Behavior**: Fully implemented during PRP execution
- **Example**: Core API endpoint, authentication, input validation


### Deferred (Phase 2)
- **Definition**: Important but not blocking MVP
- **Execution Behavior**: Logged with reason, GitHub issue created
- **Example**: Caching, rate limiting, advanced features
- **When to Use**: Feature is valuable but:
  - Requires infrastructure decision
  - Needs capacity planning
  - Depends on other work
  - Time constraint


### Nice-to-Have
- **Definition**: Optional enhancement
- **Execution Behavior**: May be skipped, logged if deferred
- **Example**: OpenAPI docs, logging middleware, UI polish
- **When to Use**: Feature is "nice but not critical"


### Example Task List

```markdown

### Required Tasks
1. Implement authentication middleware
2. Create login endpoint
3. Create logout endpoint
4. Write unit tests for auth
5. Add input validation


### Deferred Tasks (Phase 2)
6. Add OAuth2 integration
   - Reason: OAuth provider not yet configured
   - Follow-up: Implement after infrastructure setup

7. Add session caching
   - Reason: Requires Redis evaluation
   - Follow-up: Implement based on performance metrics


### Nice-to-Have
8. Add two-factor authentication
9. Add authentication metrics dashboard
```


## Review Checklist

Before finalizing PRP:

- [ ] **Goal is clear and specific** - Can be understood without context
- [ ] **Success criteria are testable** - Each criterion has clear verification method
- [ ] **All file paths are explicit** - No "somewhere in..." references
- [ ] **Code snippets show actual patterns** - Include file path and line numbers
- [ ] **Gotchas include mitigations** - Don't just warn, provide solutions
- [ ] **Validation commands are executable** - Copy-paste ready
- [ ] **All tasks categorized** - Required/Deferred/Nice-to-Have explicit
- [ ] **Confidence score is honest** - Score reflects actual completeness


## Confidence Scoring

Rate each dimension 1-10:


### Context Completeness
- **10**: All file paths explicit, code snippets with line numbers, all documentation referenced
- **7**: Most context provided, some gaps acceptable
- **4**: Significant gaps, important details missing


### Implementation Clarity
- **10**: Pseudocode covers all cases, edge cases identified
- **7**: Main path clear, some edge cases may need discovery
- **4**: High-level only, implementation approach unclear


### Gotchas Documented
- **10**: All known pitfalls documented with mitigations
- **7**: Major gotchas documented, some minor ones may be missed
- **4**: Some gotchas mentioned, mitigations incomplete


### Validation Coverage
- **10**: All gates have executable commands, clear expectations
- **7**: Main validation commands provided, some gaps acceptable
- **4**: Incomplete validation gates, unclear expectations


### Overall Score Calculation
Average of all 4 dimensions, rounded down to a whole number (8.5 → `8/10`).

**Decision Rules**:
- **9-10**: Ready for AI subagent execution (full autonomy)
- **7-8**: Ready for execution, some discovery expected
- **< 7**: Not ready, needs more research/context


## Creating Curated Rules

If you discover new patterns during research, create curated rule entries (via `/blueprint:curate-docs` or directly):

**Location**: `$RULES_DIR/lib-[library-name].md` or `$RULES_DIR/[pattern-name].md`, where `$RULES_DIR` is `structure.generated_rules_path` from the manifest (default `.claude/rules/`)

**Format** ([/blueprint:curate-docs](../blueprint-curate-docs/REFERENCE.md#template) has the full template):
```markdown
---
paths:
  - "[glob of the files that use it]"
---


# [Library Name] - [Pattern Name]


## What
[One sentence description]


## Pattern
[Code example with explanation]


## Gotchas
- [Gotcha 1]: [Mitigation]
- [Gotcha 2]: [Mitigation]


## References
- [Link to official docs](https://...)
```

**Guidelines**:
- Keep under 200 lines
- Include code examples
- Document gotchas explicitly
- Make it searchable and reusable