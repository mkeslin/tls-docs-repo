# Draft to Issued

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

Citation workflow status and how a ticket becomes official.

![Citation Workflow menu (DRAFT)](images/citation-workflow-menu.png)

## Workflow statuses (common)

| Status | Meaning |
|--------|---------|
| **DRAFT** | Desktop citation still being completed |
| **ISSUED** | Citing officer has certified / issued the citation |
| **SYNCED** | Mobile citation waiting for RMS import (see [Import SYNCED](mobile-citations/import-synced.md)) |
| **MOBILE-DRAFT** / **MOBILE-ISSUED** | Mobile-side statuses before or as part of sync |

Exact labels come from your agency’s workflow codes (`_WFC`).

## Mark as Issued

When the citation is complete:

1. Open the citation detail.
2. Open the **Workflow** button (shows current status, e.g. **DRAFT**).
3. Choose **Mark as Issued** (wording may match your `_WFC` transition description).
4. The citation is checked for missing or invalid information. If the check fails, fix the problems listed in **Citation Validation** and choose **Mark as Issued** again. The certification prompt does not open until the citation passes.
5. If you are the **citing officer**, confirm the certify / issue prompt, such as **Officer Certification**. Confirming issues the citation.
6. Status becomes **ISSUED**. The citation stays locked afterward, except the racial profiling questions. A user who can modify citations can still correct those questions. The person recorded at issue stays locked. The court copy of the citation stays read-only.

![Issued citation with View-Only and Issued labels, print and attachment controls in the toolbar, and link and history icons](../../.gitbook/assets/rms-citation-issued-header.png)

Issuing typically enables official printouts and allows court handoff paths that require an issued citation.

Before issuing, make sure the person, offenses, and required racial profiling and location data meet your agency’s checklist. Starting with version 6.6.7, these checks run before the certification prompt, so you can fix problems before certifying the citation.

### Citing officer rule

Only the **citing officer** can complete the certify-and-issue confirmation in the usual path. Other users with modify rights may still see Workflow options, but issue can fail with a message that only the citing officer may issue. Coordinate with the officer of record (or use Reset for Edit / supervisor process per policy).

## Reset for Edit

Some agencies allow **Reset for Edit** to return an **ISSUED** citation to **DRAFT** so corrections can be made.

Typical limits (confirm in your build):

- Often available for **paper / application** citations
- Often **not** available the same way when court processing is already enabled or when court rules block reset
- Permissions may restrict who can reset

If Reset for Edit is unavailable, follow your supervisor process — do not create a duplicate citation number to “fix” an issued ticket without policy approval.

## There is no LE “void citation” button

Voiding a case in **Court** voids the **court violation**, not the LE citation workflow. Coordinate with court staff when a ticket should not proceed in court — see [Citation to court](citation-to-court.md) and [Court — pleas and judgment](../../court/pleas-and-judgment.md).

## Related

- [Print and attachments](print-and-attachments.md)
- [Citation to court](citation-to-court.md)
- [Mobile citations](mobile-citations/README.md)
