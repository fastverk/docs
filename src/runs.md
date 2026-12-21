# Agent runs

What you write, what the scheduler does with it, what the pull request is
checked against, and where a person decides. Agent runs and the merge check are
in early access.

This page describes behaviour. A field-by-field reference for the resources is
not written yet.

## The run file

A run is a Kubernetes resource: an objective, a token budget, a cap on how many
agents work at once, and a list of tasks. Each task names the Bazel packages it
may change. It lives in git, so you can diff it and read it later.

The field names below are real. The values are an example.

```yaml
kind: FanoutRun
spec:
  objective: Make every control 44px tall
  concurrency: 2
  budget:
    # the run stops admitting work before it would overrun
    maxTokens: 3000000
    # reserved at admission until the real spend replaces it
    estTokensPerTask: 400000
  # the tools the agent gets, and the approval rule it follows
  profileRef: review-required
  tasks:
    - key: header-actions
      inputs: { repo: acme/web-app, forge: github, ref: main }
      blastRadius:
        # the only package this task may change
        packages: [//web]
    - key: file-links
      inputs: { repo: acme/web-app, forge: github, ref: main }
      blastRadius:
        packages: [//web]
      dependsOn: [header-actions]
```

## Admission

The scheduler admits a task only when four things hold:

1. the tasks it depends on have merged;
2. the packages it wants are free;
3. the budget has room for its estimate;
4. the run is under its concurrency cap.

The estimate stays reserved until the agent reports what it spent. So a run
stops taking on work before it overruns, not after. Pausing a run admits nothing
new; tasks already running finish.

Status of the second task above and its run, with example values:

| Field | Value |
|---|---|
| `status.scheduling.state` | `Admitted` |
| `status.scheduling.leasedKeys` | `blast:web-app://web` |
| `run.status.tokensSpent` | 418,212 of 3,000,000 |
| `run.status.counts` | merged 1, running 1, queued 0, blocked 0, failed 0 |
| `run.spec.paused` | `false` |

## Leases

Before a task is admitted, the scheduler takes a lease on every package the task
declared. Leases are all-or-nothing, they expire if the agent dies, and they are
released when the change merges. A second task that wants a leased package
waits.

A change to a toolchain, `MODULE.bazel` or `.bazelrc` can reach anything in the
repository, so it leases the whole repository and runs alone.

These leases are taken by the scheduler. The `claim` tool described in
[Agent coordination](agents.md) is a lease an agent takes for itself, on a key
of its choosing, and nothing enforces it.

## The merge check

The agent opens a pull request and the check runs. It resolves the change
against Bazel's dependency graph at that commit and runs every test that
depends, directly or indirectly, on a changed file. The result is posted as a
native check on GitHub or self-hosted GitLab.

The check refuses when:

- a changed source file has no test downstream of it;
- the build ran no tests. A neutral or skipped result is recorded as canceled,
  not as a pass;
- the graph fails to load, or is stale at that commit.

A change to a `BUILD` file, a toolchain or the module configuration runs every
test.

Limits. The check sees what Bazel declares. Files loaded at run time and network
calls are outside the graph. Today the check runs inside the agent loop; running
it on every push is not built. The tomato-bazel docs cover
[test selection](https://docs.tbzl.dev/architecture/test-selection/) and
[blast radius](https://docs.tbzl.dev/concepts/blast-radius/) in more depth.

## A person

The run's profile decides whether a change waits for approval or merges when the
check passes.

A write is shown as a preview first and happens only on a later turn, after you
approve it. When an agent needs an answer it checkpoints its work, suspends and
waits; the question outlives the process. Your verdict and the agent's finding
are recorded separately, and neither overwrites the other. The mechanics are in
[Agent coordination](agents.md), under `escalate`, `checkpoint` and `resume`.

## What stands behind each statement

The labels are tomato-bazel's
[evidence labels](https://docs.tbzl.dev/concepts/evidence/).

| Statement | Label | Scope |
|---|---|---|
| A funded tree of delegated work cannot spend more than its top-level grant | proved | A model of delegation, in Lean 4. The production scheduler is not generated from the proof. See [fastverk.com/proofs](https://fastverk.com/proofs) |
| The scheduler applies the budget, the concurrency cap and the leases at admission | tested | The scheduler's own test suite |
| The merge check runs the tests a change reaches | tested | Dependencies Bazel declares |
| Bazel's declared graph is the whole graph | assumed | Files loaded at run time and network calls are not declared |
| The merge check on every push | direction | Not built |
| A dollar ceiling for a run | direction | Budgets are in tokens |
| Agent backends other than Claude Code | direction | Not built |
