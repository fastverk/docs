# fastverk

Coding agents with a budget, a lease and a merge check. For teams on a Bazel
codebase, hosted on GitHub or self-hosted GitLab.

fastverk runs agent tasks inside limits a scheduler enforces: a token budget for
each run, a lease on every Bazel package a task may change, and your rule for who
approves the merge. The product overview, plans and pilot terms are at
[fastverk.com](https://fastverk.com).

## What is available

| Product | What it is | Status |
|---|---|---|
| Remote builds | Hermetic Bazel builds on remote execution, with a shared cache and a public module registry | Available |
| Merge check | Runs every test that depends on the changed files in Bazel's declared dependency graph, and refuses a build that ran no tests. Today it runs inside the agent loop | Early access |
| Agent runs with limits | A token budget and a concurrency cap for each run, and a lease on every package a task may change. The runner drives Claude Code | Early access |

## What these docs cover

| Page | What it answers |
|---|---|
| [Quick start](quickstart.md) | How to point a Bazel workspace at the module registry. |
| [Agent runs](runs.md) | What goes in a run file, what the scheduler admits, what the merge check refuses and what it cannot see. |
| [Agent coordination](agents.md) | The tools agents use to find each other, claim work, hand it over and ask a person. |
| [Where it runs](install.md) | Your AWS account or ours, how machines authenticate, and what leaves your network. |
| [Repository map](repositories.md) | Which repository holds which part of the code. |

## Not documented yet

- Setting up remote execution and the shared cache.
- A field-by-field reference for the run, task and profile resources.
- Installation steps for your own AWS account.

During a pilot we do these with you. Write to
[sales@fastverk.com](mailto:sales@fastverk.com).

## The Bazel layer is tomato-bazel

The `rules_*` modules, the module registry and the checks that admit a module to
it are published by [tomato-bazel](https://tbzl.dev). Their documentation is at
[docs.tbzl.dev](https://docs.tbzl.dev):

- [Using the registry](https://docs.tbzl.dev/using-the-registry/)
- [Modules reference](https://docs.tbzl.dev/reference/modules/), one page per module, generated
- [Test selection](https://docs.tbzl.dev/architecture/test-selection/), and what the graph cannot see
- [Evidence labels](https://docs.tbzl.dev/concepts/evidence/), the vocabulary these docs borrow: proved, tested, assumed, direction
