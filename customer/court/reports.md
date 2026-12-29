# Reports

![Court Reports catalog](../.gitbook/assets/court-reports-catalog.png)

Court has operational rosters, periodic reporting previews, **Reporting Status**, and **Violation Health**.

1. **Operational rosters** — Court Violations → **Reports**. These are clerk lists you can filter and print.
2. **Periodic reporting** — preview cards on the same **Reports** page for OCA, DPS conviction, and State Quarterly totals, without creating an official submission.
3. **Reporting Status** — whether current reporting periods are on track or need attention.
4. **Violation Health** — court violations with data-quality or health issues.

For the full list of case PDFs (notices, judgments, warrants, program letters, labels) and **where each is printed**, see [Documents and forms](documents.md).

## Operational reports (Court Violations → Reports)

Open **Reports** in the Court Violations left navigation. The page subtitle is "Preset violation rosters for clerks."

| Report | What it lists |
|--------|---------------|
| **Open Violations** | Violations whose workflow is not closed |
| **Appeals** | Violations in procedural state **APPEALED** (post-judgment, closed workflow). Use this roster after **File Appeal**. These cases are not Active/Inactive pending |
| **Pre-Trials** | Violations in procedural state **PRE_TRIAL** (not guilty plea; awaiting trial) |
| **New Violations** | Violations filed in the selected filing date range (when the violation was opened in court) |
| **Disposed Violations** | Violations with a final disposition date in the selected range, and an optional terminal disposition state |
| **Court Programs** | Violations with disposition plans; filter by program status and program or condition type |
| **Payment Summary** | Violations with posted payments in the selected transaction date range |
| **Payment Plans** | Court violations on a payment plan; filter by plan status and plan start date |
| **Bonds** | Court violations with bonds; filter by bond type, status, amount, and bond dates |

Each roster supports **WORK** and **REPORT** display modes. **WORK** is the denser grid for day-to-day clerk follow-up. **REPORT** favors a print layout.

**Payment Summary** filters by **Transaction date**. Presets are **ALL**, **TODAY**, **WEEK**, **MONTH**, and **YEAR**, with **From** and **To** dates. Columns include **Violation #**, **Cited Date**, **Violator**, **Offense**, **Amount Paid**, **Payments**, **Last Payment**, and **Balance**.

**Payment Plans** columns include **Plan #**, **Plan Status**, **Start Date**, **Next Due Date**, and **Balance**. See [Payment plans](payment-plans.md).

These reports are operational insight. They do not replace OCA, DPS, or State Quarterly filings.

## Operational prints (summary)

Clerks print case documents from the case **DOCUMENTS** tab, work-area batch print, or automatic attachments. Common groups:

- Court violation overview / statement
- Notices (initial setting, pre-trial, show cause, missed-deadline show cause)
- Deferred disposition / court program, teen court, DSC, and installment agreement documents
- Receipts (final receipts after payment acceptance) — see [Payments](payments.md)
- Citation copies from a court violation (including batch citation detail prints from New Case Review)
- FTA / compliance **address labels** from work-area batch print (not from the case **DOCUMENTS** tab)

Use the document your court adopted in training. Templates can vary by agency configuration.

## Periodic reporting

**Periodic reporting** is on the **Reports** page, under the roster cards. The subtitle is "Check OCA, DPS, and state quarterly totals without official submissions." Each card is marked **PREVIEW**.

| Preview | What you choose |
|---------|-----------------|
| **OCA Report** | **Report Year** and **Report Month** |
| **DPS Conviction Report** | **Report Week (Sun-Sat)**. **Catch up multiple weeks** covers a run of weeks. The card notes: generate on Monday for the prior Sun–Sat week, due Tuesday |
| **State Quarterly Report** | **Report Year** and **Report Quarter** |

Choose **REFRESH** to update the preview, then **OPEN** to view it. Preview does not create an official submission. Filing and download still happen from [Import/Export](../import-export/README.md).

## Regulatory / state packs

Thin Line includes Texas-oriented reporting packs for municipal court operations. Availability depends on your agency setup and permissions.

| Report pack | Typical purpose |
|-------------|-----------------|
| **OCA** | Office of Court Administration style monthly court activity reporting |
| **DPS conviction** | Weekly (Sun–Sat) conviction reporting to DPS. Generate on Monday for the prior week; due Tuesday. **Catch up multiple weeks** files one report for a run of weeks (up to 26). Reporting Status counts that file for each week it covers |
| **State quarterly** | Quarterly state accounting / fee reporting |
| **Child safety seat and seat belt fines** | Comptroller form 40-138. Half of the base fines collected on Transportation Code 545.412 and 545.413(b). Filed from [Import/Export](../import-export/seat-belt-fine-report.md) |

These reports are for authorized court staff. Many packs are also launched from left-rail [Import/Export](../import-export/README.md) (**DPS Conviction**, **OCA**, **State Quarterly**). Agree one path per filing so staff do not produce conflicting files. Agency identifiers are configured during implementation.

## Reporting Status

Open **Reporting Status** in the Court Violations left navigation. The page tracks periodic court reporting obligations across the previous, current, and next periods.

When obligations need attention, a banner says how many, for example **4 obligations need attention in the current reporting period.**

Columns are **Obligation**, **Previous**, **Current**, and **Next**. Each period card shows the period, the due date, a timing badge (**PAST DUE**, **DUE**, or **UPCOMING**), and a progress badge such as **NOT STARTED**.

Obligations include:

- **DPS CONVICTION REPORT** (weekly)
- **OCA REPORT** (monthly)
- **STATE QUARTERLY REPORT** (quarterly)
- **CHILD SAFETY SEAT AND SEAT BELT FINES** (annual)
- **COLLECTIONS SUBMISSION** (monthly). Those cards also show **TRANSMIT** dates.

A finished period stays complete after its due date. A state quarterly report stays open until the remittance is posted.

![Reporting Status with previous, current, and next periods](../.gitbook/assets/court-reporting-status.png)

![Reporting Status scrolled to Collections Submission](../.gitbook/assets/court-reporting-status-collections.png)

## Violation Health

Open **Violation Health** in the Court Violations left navigation. It lists court violations with data-quality or health issues.

Filters include **Issue**, **Category**, **Age Category**, **Search**, **Procedural State**, and **Balance**, plus **Ignore closed with zero balance**. Columns are **Issue**, **Violation**, **Person**, **Procedural state**, **Citation date**, **Balance**, and **Actions**.

**REBUILD** refreshes the health list. If nothing is flagged, the page shows **0 records** and **No Records**.

![Violation Health with no records](../.gitbook/assets/court-violation-health.png)

## Tips

- Run a sample period in a non-production or carefully reviewed run before the first live filing deadline after go-live.
- If totals look wrong, verify payment **acceptance**, dismissed or voided cases, and date filters before assuming a report defect. Date ranges include the **entire last selected day** in the agency’s time zone.
- Online payment details may appear on defendant-facing notices when configured.

## Related

- [Documents and forms](documents.md)
- [Import/Export](../import-export/README.md)
- [Payments](payments.md)
- [Payment plans](payment-plans.md)
- [Work queues](work-queues.md)
- [Court overview](README.md)
