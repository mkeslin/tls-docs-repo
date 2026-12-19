# Product decisions overview

**Document type:** Reference
**Audience:** Internal — support, implementation, sales, product, and engineering
**Last synced:** `release/6.7.0` at `91f41bf797` (full hash `91f41bf797d1ac3be86280c2460c61a0b2c4f970`), synced 2026-12-19

To see which decision notes changed since the last sync, run this in the product repo on the current release branch:

```bash
git diff 91f41bf797..HEAD -- "**/DECISIONS.md" "DECISIONS.md"
```

This section summarizes the big-picture product decisions recorded in the product repo's `DECISIONS.md` files. It is a summary, not a copy: the decision notes next to the code stay the detailed record, and they win if anything here disagrees with them. Each page names the decision notes it draws on.

Court V2 decisions are kept separately in the [Court V2 decisions log](../../court/v2/decisions-log.md). Court V2 is parked, so that log is not changed here.

## Pages

| Page | What it covers |
|------|----------------|
| [Court decisions](court.md) | Court V1.5 in 6.7.0: failure to appear and the second appearance date, court notices and forms, warrants and probable cause, new-case checks, clerk and judge work, OCA and court reporting |
| [Criminal trespass decisions](criminal-trespass.md) | The trespass notice lifecycle, serving, copies and prints, wording, the TRESPASSED badge, mobile trespass, and conversion |
| [Citations, reports, and platform decisions](platform.md) | Citation probable cause, the report engine and the Razor/QuestPDF switch, CAD call sheets and notes, accounting deposits, TLETS operator roles, offense catalog and court mapping rules, attachment previews, and demo data |

## Where product decisions are recorded

| Source | Role |
|--------|------|
| `DECISIONS.md` files in the product repo, next to the code they explain | Detailed decision record, newest first, with the reason and the tests that check it |
| This section | Big-picture summary for staff who do not work in the code |
| [Court V2 decisions log](../../court/v2/decisions-log.md) | Locked Court V2 decisions |
| [Backlog & design](../../backlog/README.md) | Work items (`BL-###`), implementation plans, and design documents |

## Left out on purpose

Some decision notes are engineering or process rules rather than product behavior: local development setup, worktree ports, test configuration, dependency-injection rules, commit checks, and data-handling rules for developers. They stay in the product repo. Security internals are not summarized here.

## Keeping this current

This section is checked at each release. When packaging a release, diff the `DECISIONS.md` files on the release branch since the last-synced commit above, fold any new or changed big-picture product decisions into the matching page, and update the last-synced branch, commit, and date. See [Finalize a release](../../documentation/README.md#finalize-a-release). Do not paste decision entries in full.
