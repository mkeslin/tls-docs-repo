# Documentation meta

How this repository is organized and maintained.

## Contents

| Document | Purpose |
|----------|---------|
| [Behavior contract flywheel](behavior-contract-flywheel.md) | Code / tests / GitBook alignment — scenario ids, assertion layers |
| [Pilot: Court PRE-PLEA scenarios](scenarios/court-preplea-pilot.md) | First vertical mapped end-to-end (docs + API + Playwright) |
| [Gap analysis: Court / Accounting / Collections](scenarios/gap-analysis-court-accounting-collections.md) | P0 journey inventory — what docs/tests lock vs missing |
| [Gap analysis: Jail](scenarios/gap-analysis-jail.md) | Jail Intake / JCC / JMS P0 inventory — accept + housing-move HTTP locks in place |
| [Repository alignment plan](repository-alignment-plan.md) | Audit findings, information architecture, migration plan |
| [Content inventory](content-inventory.md) | Inventory of existing pages and recommended actions |

## Near-term scope

- Build and maintain **`internal/`** (company, policies, procedures).
- Build and maintain **`customer/`** (training and support).
- Do **not** reorganize [`release-notes/`](../../release-notes/) (application-consumed).
- Do **not** reorganize [`guide/`](../../guide/) until a later migration is approved.

## Finalize a release

When preparing a product release, the Cursor rule [`.cursor/rules/finalize-release.mdc`](../../.cursor/rules/finalize-release.mdc) applies. Customer release notes (`release-notes/` + `release-notes.json`) and relevant `customer/` / `internal/` updates are **required gates**. Full checklist (tests, version bump): product monorepo `Docs/RELEASE-FINALIZATION.md`.

### Sync product decisions

Before the release is packaged, bring the [product decisions summary](../product/decisions/README.md) up to date with the release branch:

1. In the product repo, on the release branch being packaged, diff the `DECISIONS.md` files since the last-synced commit recorded at the top of [Product decisions overview](../product/decisions/README.md): `git diff <last-synced-commit>..HEAD -- "**/DECISIONS.md" "DECISIONS.md"`.
2. Fold any new or changed big-picture product decisions into the matching page under `internal/product/decisions/`. Skip pure engineering setup and security internals.
3. Update the last-synced branch, commit, and date on [Product decisions overview](../product/decisions/README.md), then commit and push `tls-docs-repo` `main`.

### Pull in new screen walks

Before packaging a release, check `C:\TLS2\_ScreenWalks\INDEX.md` for any new or updated **Current** walks (and their matching checklists in the product repo under `Docs/qa/screen-walks/`):

1. Update the matching `customer/` pages so step-by-step instructions and labels match the verified walk.
2. Copy curated screenshots from the active `screenshots\` folder into the matching `customer/.../images/` directory (keep internal-only details out; blur only real people/place names if any appear).
3. Commit and push `tls-docs-repo` `main`.

## Document types

| Type | Meaning |
|------|---------|
| Policy | A governing rule |
| SOP | A repeatable procedure |
| Guide | Explanatory instructions with judgment involved |
| Checklist | Verification steps |
| Template | Reusable starting material |
| Reference | Factual supporting information |

## Outstanding items (red text)

Mark incomplete work so it is visible in GitBook. Use `color:red` (real CSS). Do **not** use `color:$danger` — Git Sync does not resolve that editor token.

```html
<mark style="color:red;">**TODO:**</mark>
<mark style="color:red;">**Decision needed:**</mark>
<mark style="color:red;">**TODO / Decision needed:**</mark>
<mark style="color:red;">Placeholder</mark>
<mark style="color:red;">Draft</mark>
<mark style="color:red;">TBD</mark>
```

Color **only** the marker keyword, not the rest of the sentence or table cell (wrapping trailing text breaks Markdown tables).

Helper script (re-runnable): [`_tools/mark_outstanding.py`](../../_tools/mark_outstanding.py).  
Cursor rule (applies to `*.md`): [`.cursor/rules/outstanding-markers.mdc`](../../.cursor/rules/outstanding-markers.mdc).

## Improvement framework

Evaluate every process in this order:

1. Simplify
2. Standardize
3. Automate
4. Delegate
5. Scale
