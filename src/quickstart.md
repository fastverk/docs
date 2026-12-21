# Quick start

Point a Bazel workspace at the module registry and build. This takes three
edits and needs no account.

## 1. Add the registry

In `.bazelrc`, ahead of the Bazel Central Registry:

```
common --registry=https://registry.tbzl.dev/
common --registry=https://bcr.bazel.build/
```

Bazel consults registries left to right, so a module present in both resolves
from `registry.tbzl.dev` first.

## 2. Depend on a module

In `MODULE.bazel`:

```python
bazel_dep(name = "rules_uv", version = "0.7.4")
```

Versions move. The [modules reference](https://docs.tbzl.dev/reference/modules/)
lists the current version of every module, with its rules and setup.

## 3. Build

```sh
bazel build //...
```

A fresh checkout resolves every module from the registry. There are no git
submodules and no `local_path_override`. To work on a module locally, override
it for one invocation:

```sh
bazel build //... --override_module=<name>=path/to/<name>
```

## Next

- [Using the registry](https://docs.tbzl.dev/using-the-registry/) explains how
  versions are pinned and served.
- Remote execution and the shared cache are not documented yet. The free tier
  starts with a [sign-in](https://app.fastverk.com/account).
- [Agent runs](runs.md) describes what happens once agents work on the
  repository.
