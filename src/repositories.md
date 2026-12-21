# Repository map

Which repository holds which part of the code. Issues and pull requests go to
the repository that holds the code.

| Part | Repository |
|---|---|
| `rules_*` modules | [`tomato-bazel/rules`](https://github.com/tomato-bazel/rules), one directory per module. Documented at [docs.tbzl.dev](https://docs.tbzl.dev) |
| Module registry | [`tomato-bazel/bazel-registry`](https://github.com/tomato-bazel/bazel-registry) |
| Gateway and adapter implementations | [`fastverk/platform`](https://github.com/fastverk/platform) |
| Desktop app and its runtime | [`fastverk/desktop`](https://github.com/fastverk/desktop) |
| Lean and RDF tooling | [`fastverk/spec`](https://github.com/fastverk/spec) |
| Brand: the mark, the palette and this site's theme | [`fastverk/brand`](https://github.com/fastverk/brand) |
| These docs | [`fastverk/docs`](https://github.com/fastverk/docs) |

The console, the control plane and its plugins are developed in a private
repository.

## A repository is not a Bazel module

Several repositories were merged into the ones above. Module names and versions
did not change: a `bazel_dep(name = "…", version = "…")` written before the
merge still resolves.

- A module's published identity is the `MODULE.bazel` in its directory.
- Tags are per module: `<directory>/vX.Y.Z`, for example `rules_jena/v0.3.3`.
- The older single-module repositories are retired: no new work lands there.
  Their history, tags and published versions remain.
