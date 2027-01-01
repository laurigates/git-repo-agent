## kubectl-debugging

# kubectl debug - Interactive Kubernetes Debugging

Expert knowledge for debugging Kubernetes resources using `kubectl debug` - ephemeral containers, pod copies, and node access.


## Core Capabilities

**kubectl debug** automates common debugging tasks:

- **Ephemeral Containers**: Add debug containers to running pods without restart
- **Pod Copying**: Create modified copies for debugging (different images, commands)
- **Node Debugging**: Access node host namespaces and filesystem


## Context Safety (CRITICAL)

**Always specify `--context`** explicitly in every kubectl command:

```bash

# CORRECT: Explicit context
kubectl --context=prod-cluster debug mypod -it --image=busybox


# WRONG: Relying on current context
kubectl debug mypod -it --image=busybox  # Which cluster?
```


### Add Ephemeral Debug Container

```bash

# Interactive debugging with busybox
kubectl --context=my-context debug mypod -it --image=busybox


# Target specific container's process namespace
kubectl --context=my-context debug mypod -it --image=busybox --target=mycontainer


# Use a specific debug profile
kubectl --context=my-context debug mypod -it --image=busybox --profile=netadmin
```


### Copy Pod for Debugging

```bash

# Create debug copy
kubectl --context=my-context debug mypod -it --copy-to=mypod-debug --image=busybox


# Copy and change container image
kubectl --context=my-context debug mypod --copy-to=mypod-debug --set-image=app=busybox


# Copy and modify command
kubectl --context=my-context debug mypod -it --copy-to=mypod-debug --container=myapp -- sh


# Copy on same node
kubectl --context=my-context debug mypod -it --copy-to=mypod-debug --same-node --image=busybox
```


### Debug Node

```bash

# Interactive node debugging (host namespaces, filesystem at /host)
kubectl --context=my-context debug node/mynode -it --image=busybox


# With sysadmin profile for full capabilities
kubectl --context=my-context debug node/mynode -it --image=ubuntu --profile=sysadmin
```


## Debug Profiles

| Profile | Use case | Security context it sets |
|---------|----------|--------------------------|
| `general` | Default since kubectl 1.36 | Adds `SYS_PTRACE` |
| `baseline` | Pod Security "baseline" namespaces | None |
| `restricted` | Pod Security "restricted" namespaces | Non-root, all capabilities dropped, `RuntimeDefault` seccomp. The image must run as a non-root user: `busybox` and `alpine` do not start |
| `netadmin` | Network troubleshooting | Adds `NET_ADMIN`, `NET_RAW` |
| `sysadmin` | Full access | `privileged: true` |
| `legacy` | Default before 1.36 | Deprecated, removal planned for 1.39 |

On a node, `baseline` and `restricted` give no host namespaces and no `/host`
mount. Use `general`, `netadmin` or `sysadmin` there.

```bash

# Network debugging (tcpdump, netstat, ss)
kubectl --context=my-context debug mypod -it --image=nicolaka/netshoot --profile=netadmin


# System debugging (strace, perf)
kubectl --context=my-context debug mypod -it --image=ubuntu --profile=sysadmin
```


## Common Debug Images

| Image | Size | Use Case |
|-------|------|----------|
| `busybox` | ~1MB | Basic shell, common utilities |
| `alpine` | ~5MB | Shell with apk package manager |
| `ubuntu` | ~77MB | Full Linux with apt |
| `nicolaka/netshoot` | ~350MB | Network debugging (tcpdump, dig, curl, netstat) |


## Debugging Patterns


### Network Connectivity Issues

```bash

# Add netshoot container for network debugging
kubectl --context=my-context debug mypod -it \
  --image=nicolaka/netshoot \
  --profile=netadmin


# Inside container:

# - tcpdump -i any port 80

# - dig kubernetes.default

# - curl -v http://service:port

# - ss -tlnp

# - netstat -an
```


### Application Crashes

```bash

# Copy pod with different entrypoint to inspect
kubectl --context=my-context debug mypod -it \
  --copy-to=mypod-debug \
  --container=app \
  -- sh


# Inside: check filesystem, env vars, config files
```


### Process Inspection

```bash

# Target container's process namespace
kubectl --context=my-context debug mypod -it \
  --image=busybox \
  --target=mycontainer


# Inside: ps aux, /proc inspection
```


### Node-Level Issues

```bash

# Debug node with host access
kubectl --context=my-context debug node/worker-1 -it \
  --image=ubuntu \
  --profile=sysadmin


# Inside:

# - Host filesystem at /host

# - chroot /host for full access (needs --profile=sysadmin)

# - journalctl, systemctl, dmesg
```


### Non-Destructive Debugging

```bash

# Create copy, keeping original running
kubectl --context=my-context debug mypod -it \
  --copy-to=mypod-debug \
  --same-node \
  --share-processes \
  --image=busybox


# Original pod continues serving traffic

# Debug copy shares storage if on same node
```


## Key Options

| Option | Description |
|--------|-------------|
| `-it` | Interactive TTY (required for shell access) |
| `--image` | Debug container image |
| `--container` | Name for the debug container |
| `--target` | Share process namespace with this container |
| `--copy-to` | Create a copy instead of ephemeral container |
| `--same-node` | Schedule copy on same node (with `--copy-to`) |
| `--set-image` | Change container images in copy |
| `--profile` | Security profile (general, netadmin, sysadmin, etc.) |
| `--share-processes` | Enable process namespace sharing (default: true with --copy-to) |
| `--replace` | Delete original pod when creating copy |


## Best Practices

1. **Use appropriate profiles** - Match capabilities to debugging needs
2. **Prefer ephemeral containers** - Less disruptive than pod copies
3. **Use `--copy-to` for invasive debugging** - Preserve original pod
4. **Clean up debug pods** - Delete copies after debugging
5. **Use `--same-node`** - For accessing shared storage/network conditions


## Cleanup

```bash

# Node debug pods stay behind after you exit; they carry this label
kubectl --context=my-context get pods -A -l app.kubernetes.io/managed-by=kubectl-debug


# Copies carry no label: delete them by the name given to --copy-to
kubectl --context=my-context delete pod mypod-debug
```


## Requirements

- Kubernetes 1.25+ for ephemeral containers (stable; beta and on by default in 1.23)
- RBAC: `patch` on `pods/ephemeralcontainers`; `create` on `pods` for copies and node sessions; `create` on `pods/attach` for `-it`
- A session, copy or node pod must be admitted by the namespace's Pod Security level

For detailed option reference, examples, and troubleshooting patterns, see REFERENCE.md.

---

## github-actions-inspection

# GitHub Actions Inspection


## Essential Commands


### List Workflow Runs

```bash

# List all workflow runs
gh run list


# List runs for specific workflow
gh run list --workflow=ci.yml


# Filter by status
gh run list --status=failure
gh run list --status=in_progress


# Filter by branch
gh run list --branch=main


# Combine filters
gh run list --workflow=ci.yml --status=failure --limit 5


# JSON output for parsing
gh run list --json databaseId,status,conclusion,name,createdAt,headBranch
```


### View Workflow Run Details

```bash

# View specific run
gh run view <run-id>


# View failed logs only
gh run view <run-id> --log-failed


# View specific job
gh run view <run-id> --job=<job-id>


# JSON output
gh run view <run-id> --json status,conclusion,jobs,startedAt,updatedAt
```


### Download and Analyze Logs

```bash

# Full log, saved once and searched locally
gh run view <run-id> --log > run.log


# Failed steps only
gh run view <run-id> --log-failed


# One job's log: the job id comes from `gh run view <run-id> --json jobs`
gh run view --job <job-id> --log


# One job's log through the API, which works while other jobs still run
gh api 'repos/{owner}/{repo}/actions/jobs/<job-id>/logs'


# Artifacts the run uploaded. This does not download logs.
gh run download <run-id>
```

`gh run view --log` answers "run <id> is still in progress; logs will be
available when it is complete" until the whole run ends. The run-level API
endpoint (`actions/runs/<run-id>/logs`) returns a zip file, not text.


### Watch Running Workflows

```bash

# Watch workflow progress
gh run watch <run-id>


# Watch with exit status
gh run watch <run-id> --exit-status
```


### Rerun Workflows

```bash

# Rerun entire workflow
gh run rerun <run-id>


# Rerun only failed jobs
gh run rerun <run-id> --failed


# Rerun with debug logging
gh run rerun <run-id> --debug
```

A re-run reuses the original event's `GITHUB_SHA` and `GITHUB_REF`, so
`actions/checkout` fetches the commit the run first saw, not current `main`.
To act on an event against current `main`, dispatch the workflow again
(`gh workflow run <file> -f issue_number=<n>`) rather than re-running it. See
[REFERENCE.md § Event-triggered runs](REFERENCE.md#event-triggered-runs-concurrency-and-re-run-traps).


### Cancel Workflows

```bash

# Cancel specific run
gh run cancel <run-id>
```


## Analysis Patterns


### Find Recent Failures

```bash

# Get last 10 failed runs
gh run list --status=failure --limit 10


# Get failures with details
gh run list --workflow=ci.yml --status=failure --limit 5 \
  --json databaseId,conclusion,name,createdAt,headBranch,headSha
```


### Identify Flaky Tests

```bash

# Get runs for specific commit
gh run list --commit=<sha>


# Split of conclusions over recent runs: a mix on one commit points to a flaky test
gh run list --workflow=test.yml --limit 20 --json conclusion \
  | jq 'group_by(.conclusion) | map({conclusion: .[0].conclusion, count: length})'
```


### Extract Error Messages

```bash

# View failed logs
gh run view <run-id> --log-failed


# Extract error lines
gh run view <run-id> --log-failed | grep -i "error\|failed\|exception"


# Parse JSON for errors
gh api 'repos/{owner}/{repo}/actions/runs/<run-id>/jobs' \
  | jq '.jobs[] | select(.conclusion == "failure") | {name, steps: [.steps[] | select(.conclusion == "failure")]}'
```


### Read job conclusions, not the workflow's

A run's `conclusion: success` also covers jobs that were **skipped**. Jobs gated
on a tag push or a release event (`if: github.event_name == 'push'`,
`if: startsWith(github.ref, 'refs/tags/')`, release-please pre-release only)
report `skipped` on every PR, so PR CI is green for them by construction. A
change that breaks one merges cleanly and fails on the next release, which can
be weeks later.

```bash
gh run view <run-id> --json jobs --jq '.jobs[] | {name, conclusion}'
```

- To judge whether a specific job (an image build, a release upload) actually
  ran, read that job's `conclusion`. `skipped` means it verified nothing.
- Before merging a change to a release-gated job, exercise it: trigger it with
  `workflow_dispatch`, push a throwaway tag, or run the step locally (for
  example `docker build --file <Dockerfile> .`).


### Check Workflow Timing

```bash

# Get run duration
gh run view <run-id> --json startedAt,updatedAt \
  --jq '((.updatedAt | fromdate) - (.startedAt | fromdate)) / 60 | "\(.) min"'


# Compare run times
gh run list --workflow=ci.yml --limit 10 \
  --json databaseId,startedAt,updatedAt \
  --jq '.[] | {id: .databaseId, duration_min: (((.updatedAt | fromdate) - (.startedAt | fromdate)) / 60)}'
```


### Monitor Workflow Status

```bash

# Check current status
gh run list --status=in_progress


# Summary of run statuses
gh run list --limit 50 --json conclusion \
  | jq 'group_by(.conclusion) | map({conclusion: .[0].conclusion, count: length})'
```


## Common Failure Pattern Summary

| Pattern | Symptoms | Quick Fix |
|---------|----------|-----------|
| Authentication | "403 Forbidden", "Resource not accessible" | Check GITHUB_TOKEN scope, workflow permissions |
| Timeout | "exceeded maximum execution time" | Increase timeout-minutes, split parallel jobs |
| Flaky tests | Same test passes/fails inconsistently | Fix race conditions, mock external deps |
| Dependency install | "Could not find package", "Version conflict" | Lock versions, use cache |
| Environment | "Command not found", "Module not found" | Verify setup steps, check runner version |
| Resource constraints | "out of disk space", "Process killed" | Clean artifacts, increase runner size |
| Burst of runs dropped | Many runs end `cancelled` with nobody cancelling them, after a burst of triggers into one `concurrency` group | The group keeps one pending run; see [REFERENCE.md § Event-triggered runs](REFERENCE.md#event-triggered-runs-concurrency-and-re-run-traps) |
| Upstream DNS outage | `apt-get` (or another fetch) fails with `Temporary failure resolving '<host>'` on every job that installs a package, and again on re-run | Ask two public resolvers with a control name before blaming the runner; re-run only once the name resolves. See [REFERENCE.md § Name resolution fails in a package install](REFERENCE.md#name-resolution-fails-in-a-package-install) |
| Budget exhausted | Job `failure` with zero steps, `--log-failed` says `log not found`, every repo red at once | Read `gh api repos/<o>/<r>/check-runs/<job-id>/annotations`: "The job was not started because an Actions budget is preventing further use". Raise the budget; see `actions-billing-usage` § Budgets |


### gh run Commands
- `gh run list` - List workflow runs
- `gh run view <id>` - View run details
- `gh run watch <id>` - Watch run progress
- `gh run download <id>` - Download artifacts
- `gh run rerun <id>` - Rerun workflow
- `gh run cancel <id>` - Cancel running workflow


### Useful Filters
- `--workflow=<name>` - Specific workflow
- `--status=<value>` - Filter by status or conclusion (in_progress, queued, waiting, success, failure, cancelled, skipped, …); there is no `--conclusion` flag
- `--branch=<branch>` - Specific branch
- `--event=<event>` - Specific trigger event
- `--limit=<n>` - Limit results
- `--json <fields>` - JSON output


### Status Values
- `queued` - Waiting to start
- `in_progress` - Currently running
- `completed` - Finished (check conclusion)
- `waiting` - Waiting for approval


### Conclusion Values
- `success` - All jobs succeeded
- `failure` - At least one job failed
- `cancelled` - Cancelled by a person, or by a newer run in its `concurrency` group
- `skipped` - Skipped (conditional)
- `timed_out` - Exceeded time limit


## Resources

- **gh CLI Manual**: https://cli.github.com/manual/gh_run
- **GitHub Actions API**: https://docs.github.com/en/rest/actions
- **Troubleshooting Guide**: https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows


# GitHub Actions Inspection - Reference

Detailed reference material for debugging scenarios, failure patterns, advanced jq parsing, and troubleshooting.


## Real-World Debugging Scenarios


### Debug CI Failure

```bash

# Step 1: Find the failing run
gh run list --workflow=ci.yml --status=failure --limit 1


# Step 2: View details
gh run view <run-id>


# Step 3: Get failed job logs
gh run view <run-id> --log-failed


# Step 4: Extract specific errors
gh run view <run-id> --log-failed | grep -E "FAIL|Error|Exception" -A 5


# Step 5: Check if rerun fixes it (flaky test)
gh run rerun <run-id>
```


### Compare Working vs Failing Runs

```bash

# Get last successful run
SUCCESS=$(gh run list --workflow=ci.yml --status=success --limit 1 --json databaseId -q '.[0].databaseId')


# Get last failed run
FAILURE=$(gh run list --workflow=ci.yml --status=failure --limit 1 --json databaseId -q '.[0].databaseId')


# Compare commits
gh run view "$SUCCESS" --json headSha -q '.headSha'
gh run view "$FAILURE" --json headSha -q '.headSha'


# Compare job results
echo "Success:"
gh api "repos/{owner}/{repo}/actions/runs/$SUCCESS/jobs" | jq '.jobs[].conclusion'
echo "Failure:"
gh api "repos/{owner}/{repo}/actions/runs/$FAILURE/jobs" | jq '.jobs[].conclusion'
```


### Investigate Intermittent Failures

```bash

# Get last 20 runs of a workflow
gh run list --workflow=test.yml --limit 20 --json conclusion,createdAt,headSha


# Calculate failure rate
gh run list --workflow=test.yml --limit 50 --json conclusion \
  | jq 'length as $n | group_by(.conclusion) | map({conclusion: .[0].conclusion, count: length, percent: (length / $n * 100)})'


# Find which commits have failures
gh run list --workflow=test.yml --status=failure --limit 10 --json headSha,createdAt
```


### Trace Workflow Progression

```bash

# Watch from start (blocks until the run ends)
gh run watch "$(gh run list --workflow=ci.yml --limit 1 --json databaseId -q '.[0].databaseId')"


# One snapshot of the job states
gh api 'repos/{owner}/{repo}/actions/runs/<run-id>/jobs' \
  | jq '.jobs[] | {name, status, conclusion}'


# Get step-by-step progress
gh api 'repos/{owner}/{repo}/actions/runs/<run-id>/jobs' \
  | jq '.jobs[0].steps[] | {name, status, conclusion, number}'
```


### Analyze Test Failures

```bash

# Extract test results
gh run view <run-id> --log | grep "FAIL\|PASS" | sort | uniq -c


# Find specific test failures
gh run view <run-id> --log | grep -A 10 "FAIL: test_"


# Get JUnit/TAP output
gh run download <run-id> --name test-results


# Parse test output
gh run view <run-id> --log | grep -E "✓|✗|PASS|FAIL" | wc -l
```


### Check Dependency Issues

```bash

# Find dependency installation errors
gh run view <run-id> --log | grep -i "npm install\|pip install\|bundle install" -A 20


# Check for version conflicts
gh run view <run-id> --log | grep -i "conflict\|incompatible\|version"


# Compare dependency tree
gh run view <success-run-id> --log | grep "installed" > success-deps.txt
gh run view <failure-run-id> --log | grep "installed" > failure-deps.txt
diff success-deps.txt failure-deps.txt
```


## Common Failure Patterns


### Authentication Failures
```bash

# Check for auth errors
gh run view <run-id> --log | grep -i "authentication\|permission\|unauthorized\|403\|401"


# Symptoms: "Resource not accessible by integration", "403 Forbidden"

# Fix: Check workflow permissions, GITHUB_TOKEN scope, secrets configuration
```


### Timeout Issues
```bash

# Find timeout errors
gh run view <run-id> --log | grep -i "timeout\|timed out"


# Check job duration
gh run view <run-id> --json jobs --jq '.jobs[] | select(.status == "completed")
  | {name, minutes: (((.completedAt | fromdate) - (.startedAt | fromdate)) / 60)}'


# Symptoms: "The job running on runner X has exceeded the maximum execution time"

# Fix: Optimize tests, increase timeout-minutes, split into parallel jobs
```


### Flaky Tests
```bash

# Identify flaky tests by running multiple times

# (needs a workflow_dispatch trigger; check that no concurrency group cancels the extras)
for i in {1..5}; do gh workflow run test.yml; done


# Check failure consistency
gh run list --workflow=test.yml --limit 10 --json conclusion


# Symptoms: Same test passes/fails inconsistently

# Fix: Wait on conditions instead of fixed delays, fix race conditions, mock external dependencies
```


### Dependency Installation Failures
```bash

# Find install errors
gh run view <run-id> --log | grep -B 5 -A 10 "error installing\|failed to install"


# Symptoms: "Could not find package", "Version conflict", "Network error"

# Fix: Lock versions, use cache, check package registry status
```


### Environment Issues
```bash

# Check environment differences
gh run view <run-id> --log | grep "runner\|environment\|os\|platform"


# Symptoms: "Command not found", "Module not found", "Path does not exist"

# Fix: Verify setup steps, check runner version, install missing tools
```


### Resource Constraints
```bash

# Check for memory/disk issues
gh run view <run-id> --log | grep -i "out of memory\|disk space\|killed"


# Symptoms: "The runner has run out of disk space", "Process killed"

# Fix: Clean up artifacts, reduce test data, increase runner size
```


### Name resolution fails in a package install

`Temporary failure resolving 'archive.ubuntu.com'` in an `apt-get` step reads as
a runner network problem. It can also be the package host's own DNS, and the two
call for different actions: a runner problem clears on a re-run, an upstream one
fails every re-run until the host's nameservers answer.

Ask two public resolvers, with a control name that must resolve:

```bash
curl -s "https://dns.google/resolve?name=archive.ubuntu.com&type=A" | jq '{Status, n: (.Answer // [] | length), Comment}'
```

```bash
curl -s -H 'accept: application/dns-json' "https://cloudflare-dns.com/dns-query?name=archive.ubuntu.com&type=A" | jq '{Status, n: (.Answer // [] | length)}'
```

```bash
curl -s "https://dns.google/resolve?name=github.com&type=A" | jq '{Status, n: (.Answer // [] | length)}'
```

- `Status` 0 with answers is a successful lookup. 2 is SERVFAIL and 5 is REFUSED.
  Google's `Comment` field names the nameservers that did not respond.
- The control passing while the package host fails places the fault at that
  host's DNS.
- One resolver answering does not clear the host. A resolver can serve a cached
  record, or reach a nameserver the other cannot. Runners that use the failing
  path keep failing.
- A successful `curl` to the host from your own machine is not evidence either:
  it tests your resolver, not the runner's.
- In the job log, check whether other hosts resolved in the same step. Another
  package source downloading normally beside the failing one rules out a
  runner-wide DNS fault.

While the lookup fails, do not re-run. Re-run once the name resolves through the
resolver that failed. A retry option such as `-o Acquire::Retries=3` does not
cover an outage that lasts hours.

Read the step list before reporting what the red job means. A job that builds
and then installs a package for a later test step is red with the build passed:

```bash
gh run view <run-id> --json jobs --jq '.jobs[] | select(.conclusion=="failure") | .steps[] | {name, conclusion}'
```

> Observed 2026-11-11 (laurigates/mcu-tinkering-lab#1112): three jobs failed in
> `apt-get install` from 14:38Z to 16:49Z, across four attempts. The mirrors
> answered over HTTP from the investigating session, so the failure was first
> attributed to the runners. Google Public DNS returned SERVFAIL and REFUSED for
> the Ubuntu names and reported Canonical's nameservers as not responding, while
> Cloudflare still answered. The firmware build step had passed in the job that
> showed red. The jobs passed on the first re-run after the names resolved again.


## Event-triggered runs: concurrency and re-run traps


### A concurrency group keeps one pending run

With `concurrency: {group: X, cancel-in-progress: false}`, a group holds at
most one running and one pending run. Each newly queued run cancels the
pending one and takes its slot ([GitHub Docs, "Control the concurrency of
workflows and jobs"](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)).
`cancel-in-progress: false` protects the running run only; it does not queue
the rest. A workflow that handles one event per run (one issue per
`issues: opened` run, one push per run) therefore drops most of a burst, and
the dropped runs show only as `cancelled`.

Fixes, in order of preference:

- **Make each run a sweep** over every unprocessed item (for example, all open
  issues with the label and no "processed" marker), and add a `schedule`
  trigger as a backstop. Any run that survives then covers the ones that were
  cancelled.
- **`queue: max`** under `concurrency:` allows up to 100 pending runs, served
  first in first out (ordering is not guaranteed). It cannot be combined with
  `cancel-in-progress: true`.
- **Dispatch sequentially**: start the next run after the previous one
  finishes.

Diagnose by listing conclusions for the workflow:
`gh run list --workflow <file> -L 50 --json conclusion,createdAt,event`.

> Evidence (2026-11-10, laurigates/research `process-link.yml`): a Telegram bot
> opened 17 link issues in about 7 minutes. The workflow's comment said it
> would "queue rather than cancel", but most runs were cancelled; re-running
> 18 runs at once ended with 14 cancelled (laurigates/research#50).


### A re-run checks out the original commit

A re-run uses the same `GITHUB_SHA` and `GITHUB_REF` as the event that first
triggered the run ([GitHub Docs, "Re-running workflows and jobs"](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)).
For an `issues` or `push` run, `actions/checkout` then checks out `main` as it
was when the event fired. If `main` has moved and the job regenerates and
pushes shared files, its rebase-and-retry step fails with
`could not apply <sha>…`.

Dispatch the workflow instead, with the item as an input:
`gh workflow run <file> --ref main -f issue_number=<n>`. A `workflow_dispatch`
run on `main` checks out current `main`. The workflow needs a
`workflow_dispatch` trigger with that input.

> Evidence (2026-11-10, laurigates/research): 3 of 18 re-runs of
> `issues: opened` runs failed with `could not apply …` because `main` had
> moved since the original events.


## Integration with jq (Advanced Parsing)

```bash

# Get all failed jobs with step details
gh api 'repos/{owner}/{repo}/actions/runs/<run-id>/jobs' \
  | jq '.jobs[] | select(.conclusion == "failure") | {
      job: .name,
      failed_steps: [.steps[] | select(.conclusion == "failure") | .name]
    }'


# Create failure summary report
gh run list --workflow=ci.yml --limit 20 --json conclusion,createdAt,headBranch \
  | jq 'group_by(.headBranch) | map({
      branch: .[0].headBranch,
      total: length,
      failures: [.[] | select(.conclusion == "failure")] | length,
      success_rate: (([.[] | select(.conclusion == "success")] | length) / length * 100)
    })'


# Failed steps with their finish time
gh api 'repos/{owner}/{repo}/actions/runs/<run-id>/jobs' \
  | jq '.jobs[].steps[] | select(.conclusion == "failure") | {
      name,
      number,
      conclusion,
      completed_at
    }'
```


## Best Practices

**Efficient Debugging**
- Start with `gh run list` to identify problematic runs
- Use `--log-failed` to focus on failures
- Compare with recent successful runs
- Check for patterns across multiple failures

**Performance**
- Use `--limit` to reduce API calls
- Cache run IDs for repeated queries
- Use JSON output with jq for complex parsing
- Download logs once, analyze locally

**Systematic Investigation**
1. Identify the failure (list recent runs)
2. View run details (overall status)
3. Examine failed jobs (specific job failures)
4. Analyze logs (error messages, stack traces)
5. Compare with working runs (what changed)
6. Verify fix (rerun workflow)


## Troubleshooting


### gh CLI Not Working
```bash

# Check authentication
gh auth status


# Re-authenticate
gh auth login


# Check permissions
gh auth refresh -h github.com -s repo,workflow
```


### Rate Limiting
```bash

# Check rate limit
gh api rate_limit


# Reduce API calls with caching
gh run list --limit 100 --json databaseId,conclusion > cache.json
```


### Large Log Files
```bash

# Save the log once, then search the file
gh run view <run-id> --log > run.log
grep -n "Error" run.log
```


### Missing Runs
```bash

# Check workflow file exists
gh workflow list


# Verify workflow is enabled
gh workflow view ci.yml


# Check for pending runs
gh run list --status=queued
gh run list --status=waiting
```

---

## debugging-methodology

# Debugging Methodology

Systematic approach to finding and fixing bugs.


## Core Principles

1. **Occam's Razor** - Start with the simplest explanation
2. **Binary Search** - Isolate the problem area systematically
3. **Preserve Evidence** - Understand state before making changes
4. **Document Hypotheses** - Track what was tried and didn't work


## Debugging Workflow

```
1. Understand → What is expected vs actual behavior?
2. Reproduce → Can you trigger the bug reliably?
3. Locate → Where in the code does it happen?
4. Diagnose → Why does it happen? (root cause)
5. Fix → Minimal change to resolve
6. Verify → Confirm fix works, no regressions
```


## Common Bug Patterns

| Symptom | Likely Cause | Check First |
|---------|--------------|-------------|
| TypeError/null | Missing null check | Input validation |
| Off-by-one | Loop bounds, array index | Boundary conditions |
| Race condition | Async timing | Await/promise handling |
| Import error | Path/module resolution | File paths, exports |
| Type mismatch | Wrong type passed | Function signatures |
| Flaky test | Timing, shared state | Test isolation |


## Diagnose at the Failure Point — Sentinel Values and the Resource Reading

When a tool or library reports a failure, two surface
features routinely misdirect the diagnosis: the **named entity** in the error,
and the **framing** you inherited going in. Both are cheap to check against
reality at the exact point of failure.


### 1. A named entity in an error may be a sentinel/default, not a real object

An error that names something by a **low / zero / default identifier** —
`Memory page 0 doesn't exist`, `id 0`, an empty-string name, `index -1`,
`0.0.0.0`, a null UUID — is often reporting an **uninitialized or sentinel
default**, not a real entity that misbehaved. **Before theorizing on the
entity, verify its identifier came from a real success** (a completed
allocation / lookup / registration), not a fallback path.

> Canonical break (2026-07, cubecl CUDA): `couldn't find resource for that
> handle: Memory page 0 doesn't exist` was read — by a handoff issue, the
> upstream tracker and the debugging session for many iterations — as a memory-pool *reclaim
> race* corrupting "page 0". It was `MemoryLocation::uninit() = {pool:0,page:0}`:
> a **failed allocation** left its handle unbound at the zero default, and every
> downstream lookup of an unbound handle reported "page 0." **Zero** pool
> reclaims had fired. The tell was mechanical: the count of distinct "missing"
> handles equalled the count of allocation failures **exactly**.

The tell is usually a **count or ratio that matches something upstream**
(missing-entity count == failure count) — look for it before accepting the
entity as real.


### 2. For any exhaustion symptom, read the actual resource at the failure point

`OOM` / `out of memory` / `can't allocate` / `ENOSPC` / `too many open files` /
`pool exhausted` are **symptoms with three different fixes** — genuine
exhaustion, fragmentation, or a manager/allocator bug — and one measurement at
the failure point discriminates them:

| Symptom | Read at the failure point | Genuine exhaustion iff |
|---|---|---|
| CUDA/GPU OOM | `cuMemGetInfo` (free, total) | free ≪ requested |
| `ENOSPC` | `df` on the target fs | free ≈ 0 |
| `EMFILE` / too many files | fd count vs `ulimit -n` | count ≈ limit |
| allocator/pool "full" | pool `in_use` vs `reserved` vs device total | in_use ≈ device total |

Instrument the *failing call site* to print this; don't infer it from a sampler
taken seconds earlier (peak may be between samples). In the same case,
`cuMemGetInfo` at the failing `malloc` showed **0.58 GB free of 25.2 GB** —
genuinely full, not fragmented, not a pool bug. That one reading ended the
allocator hunt: the working set simply exceeded the card. Every competing theory
(reclaim race, cursor guard, sync-before-reclaim, a resolution "lever") had
already died to a measurement, not an argument.

**Evidence at the failure point > the framing you were handed > a plausible
mechanism.** A confidently-written issue, a maintainer's stated root cause, and
an error's own wording are all *inputs to verify*, not conclusions. When a
theory and a measurement disagree, the measurement wins — re-diagnose, don't
patch the theory. It bites when an error names an entity by a suspicious
round/zero/default value, when the fix for a "resource exhausted" failure
depends on *why*, and when an inherited handoff or upstream tracker already
asserts a root cause. Skipping the one cheap reading trades a five-second
`cuMemGetInfo`/`df`/count for a multi-iteration hunt down a mechanism that never
occurred. Siblings: `agent-patterns-plugin:probe-input-integrity` (an id *you*
invent), `git-plugin:git-issue-scoping` and `git-plugin:git-upstream-fix-check`
(don't trust the inherited framing), `agent-patterns-plugin:tool-result-traps`
(a well-formed output that silently doesn't match reality).


## Slow but Not CPU-Bound — Find Where Threads Block

When wall time grows while user time stays flat, or adding threads stops
helping, the time is spent asleep, where an on-CPU profiler does not sample.
Compare voluntary context switches against a control
(`/usr/bin/time -f "%e %U %S vol=%w"`), sample `/proc/<pid>/task/*/wchan`
for blocked threads (no root), take deep off-CPU stacks with bpftrace on
`sched:sched_switch` (root), then confirm the lock by removing your own locks
and by changing the suspected lock's count. Method, script and a worked XFS
example: [references/blocking-diagnosis.md](references/blocking-diagnosis.md).


## Debugging Questions

When stuck, ask:
1. What changed recently that could cause this?
2. Does it happen in all environments or just one?
3. Is the bug in my code or a dependency?
4. What assumptions am I making that might be wrong?
5. Can I write a minimal reproduction?


## Effective Debugging Practices

- **Targeted changes**: Form a hypothesis, change one thing at a time
- **Use proper debuggers**: Step through code with breakpoints when possible
- **Find root causes**: Trace issues to their origin, fix the source
- **Reproduce first**: Create a minimal reproduction before attempting a fix
- **Verify the fix**: Confirm the fix resolves the issue and passes tests

For system-level tools (memory analysis, profiling, strace/eBPF tracing, network debugging) and language-specific debugger commands, see .


# Debugging Methodology - Reference

System-level tracing/profiling tools and language-specific debugger commands.


## System-Level Tools


### Memory Analysis
```bash

# Valgrind (C/C++/Rust)
valgrind --leak-check=full --show-leak-kinds=all ./program
valgrind --tool=massif ./program  # Heap profiling


# Python
python -m memray run -o out.bin script.py   # pip install memray
python -m memray flamegraph out.bin
```


### Performance Profiling
```bash

# Linux perf
perf record -g ./program
perf report
perf top  # Real-time CPU usage


# Python
python -m cProfile -s cumtime script.py
```


### System Tracing (Traditional)
```bash

# System calls (ptrace-based, high overhead)
strace -f -e trace=all -p PID


# Library calls
ltrace -f -S ./program


# Open files/sockets
lsof -p PID


# Memory mapping
pmap -x PID
```


### eBPF Tracing (Modern, Production-Safe)

eBPF is the modern replacement for strace/ptrace-based tracing. Key advantages:
- **Low overhead**: Safe for production use
- **No recompilation**: Works on running binaries
- **Non-intrusive**: Doesn't stop program execution
- **Kernel-verified**: Bounded execution, can't crash the system

```bash

# BCC tools (install: apt install bpfcc-tools; Debian and Ubuntu add a suffix: syscount-bpfcc)

# Trace syscalls with timing (like strace but faster)
sudo syscount -p PID              # Count syscalls
sudo opensnoop -p PID             # Trace file opens
sudo execsnoop                    # Trace new processes
sudo tcpconnect                   # Trace TCP connections
sudo funccount 'vfs_*'            # Count kernel function calls


# bpftrace (install: apt install bpftrace)

# One-liner tracing scripts
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
sudo bpftrace -e 'uprobe:/bin/bash:readline { printf("readline\n"); }'


# Trace function arguments in Go/other languages
sudo bpftrace -e 'uprobe:./myapp:main.handleRequest { printf("called\n"); }'
```

**eBPF Tool Hierarchy**:
| Level | Tool | Use Case |
|-------|------|----------|
| High | BCC tools | Pre-built tracing scripts |
| Medium | bpftrace | One-liner custom traces |
| Low | libbpf (C), cilium/ebpf (Go) | Custom eBPF programs |

**When to use eBPF over strace**:
- Production systems (strace adds 10-100x overhead)
- Long-running traces
- High-frequency syscalls
- When you can't afford to slow down the process

For off-CPU stacks (where threads sleep rather than run) and lock-queue diagnosis, see [references/blocking-diagnosis.md](references/blocking-diagnosis.md).


### Network Debugging
```bash

# Packet capture
tcpdump -i any port 8080


# Connection status
ss -tuln
netstat -tuln
```


## Language-Specific Debugging


### Python
```python

# Quick debug
import pdb; pdb.set_trace()


# Better: ipdb or pudb
import ipdb; ipdb.set_trace()


# Print with context
print(f"{var=}")  # Python 3.8+
```


### JavaScript/TypeScript
```javascript
// Browser/Node
debugger;

// Structured logging
console.log({ var1, var2, context: 'function_name' });
```


### Rust
```rust
// Debug print
dbg!(&variable);

// Backtrace on panic
RUST_BACKTRACE=1 cargo run
```
