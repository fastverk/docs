# fastverk/docs

The **docs.fastverk.com** site: user documentation for fastverk, as a Bazel-built
[mdBook](https://github.com/tomato-bazel/rules_mdbook) themed with the brand
(`@brand//mdbook:theme`, from [`fastverk/brand`](https://github.com/fastverk/brand)).

```
bazel build //:site     # -> bazel-bin/site.tar.gz (rendered HTML)
```

## What is here

Six handwritten guides in `src/`, grouped the way `SUMMARY.md` lists them:

| Page | File | What it answers |
|---|---|---|
| Overview | `intro.md` | What fastverk is, what is available, what is not documented yet |
| Quick start | `quickstart.md` | How to point a Bazel workspace at the module registry |
| Agent runs | `runs.md` | The run file, admission, leases, the merge check and its limits |
| Agent coordination | `agents.md` | The tool reference for the coordination server |
| Where it runs | `install.md` | Your AWS account or ours, machine identity, what leaves the network |
| Repository map | `repositories.md` | Which repository holds which part of the code |

## What is not here, and why

- **The `rules_*` reference and the module catalogue.** tomato-bazel publishes both
  at [docs.tbzl.dev](https://docs.tbzl.dev/reference/modules/), generated for every
  module. This site links there and no longer harvests a copy, so `tools/` is gone
  and nothing in `src/` is generated.
- **The repository migration record** (import maps, retirement mechanics,
  reconciliation notes). Each repository's own `LEDGER.md` holds its provenance.
  `repositories.md` says only where things live now.
- **Private repository names, and modules owned by other organisations.**

## Rules for a page

The lines, the three products and their statuses come from
[`BRAND.md` in `fastverk/site`](https://github.com/fastverk/site/blob/main/BRAND.md).
The overview repeats them; change them there first.

- Say what is not built or not documented, on the page where a reader would look for it.
- Label a claim with tomato-bazel's
  [evidence labels](https://docs.tbzl.dev/concepts/evidence/) when it matters:
  proved, tested, assumed, direction. Give the scope next to the label.
- Link only to what an anonymous visitor can open.
- A version number in an example goes stale. Link the modules reference beside it.
- The registry is `https://registry.tbzl.dev/`.

## Old URLs

Every page an earlier version published redirects, through `[output.html.redirect]`
in `book.toml`: the folded guides to the page that replaced them, and the ten
`/reference/rules_*.html` pages and the catalogue to docs.tbzl.dev.

## Publishing

`.github/workflows/docs.yml` builds the book and deploys to GitHub Pages (custom
domain `docs.fastverk.com`) on every push to `main` that touches the book. It also
runs nightly and on `repository_dispatch: docs-rebuild`; those two triggers date
from the harvested catalogue and now only re-publish the same pages.

To check a change without Bazel, a plain `mdbook build` works if you drop the
`additional-css` line (the theme is staged by the Bazel build, not committed).
