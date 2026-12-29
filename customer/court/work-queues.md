# Work queues

![Work Areas - Clerk on the Court dashboard](../.gitbook/assets/court-work-areas-clerk.png)

Exception-driven lists of court violations that need clerk or judge attention.

Step-by-step: [Work your queues](how-tos/work-your-queues.md).

## Why use queues

Search is for finding a known case. **Work queues** answer: “What should we work next?” Counts on the dashboard help you prioritize the day.

## Open a work area

Open **Dashboard** and go to **Work Areas - Clerk**. Select the arrow on a card to open that work area. A card marked **In progress** has a saved work area that you can resume.

The clerk dashboard groups work areas as follows:

| Group | Work areas |
|-------|------------|
| **Intake & New Cases** | **New Case Review**, **Complaint Jurat Needed** |
| **FTA** | **FTA - Missed Appearance**, **FTA - Missed Second Appearance** |
| **Compliance** | **Compliance - Missed Payment**, **Compliance - Missed Deadline**, **Compliance - Missed Show Cause** |
| **Court Program** | **Program - Missed Show Cause** |
| **Surety Bonds** | **Surety Bond - Show Cause** |
| **Payment & Fees** | **Payment Plan - Fee Eligible**, **Collections - Eligible**, **Collections - Supplemental**, **Payment - Accept New** |
| **Follow-Up** | **Follow-Up - Past Due** |

![Additional clerk work areas on the dashboard](../.gitbook/assets/court-dashboard-more-work-areas.png)

## Day-one triage (recommended order)

For a typical clerk morning, clear in this order unless your court administrator sets a different priority:

1. **Payment - Accept New** — so receipts and deposits stay current
2. **New Case Review** — move today’s intake to Pre-plea so cases hit the docket
3. **Complaint Jurat Needed** — execute court jurat on backfill cases already past New (when your court uses officer e-sign complaints)
4. **FTA / show cause** — hearings, and warrants only when the court issues them
5. **Missed payment / compliance** — notices and show-cause
6. Everything else (program queues, collections eligible, follow-ups)

## Common queues

Names in your environment may vary slightly; these are the usual work areas:

| Queue (typical) | What it usually means | Typical next step |
|-----------------|----------------------|-------------------|
| **New Case Review** | Newly created cases not yet in Pre-plea | Set the appearance date on the case; fix a $0 fine or a speed that is not above the limit; **Proceed to Pre-Plea**; transfer/void if needed |
| **FTA - Missed Appearance**, **FTA - Missed Second Appearance**, show cause | Failure to appear work | Set show cause; warrant path only when **Court issues warrants** is on; record appearance. Clerks can work both missed show-cause queues |
| **Program Failures — Show Cause Required** | Pre-judgment court program failed or past due (balance / unmet conditions) | Issue show cause before judgment; notice or fail/revoke per court order |
| **Program Show Cause — Court Action Required** | Program show-cause hearing passed or unresolved | Record appearance or judicial disposition |
| **Surety Bond - Show Cause** | Bond-related show cause | Bond hearing / resolve bond actions |
| **Program — ready to close** | Program appears complete | Verify conditions; complete program / dismiss |
| **Follow-Up - Past Due** | Follow-up date passed | Contact, reschedule, or clear follow-up |
| **Compliance - Missed Payment** | Installment or payment compliance missed | Notice; Failure to Comply / show cause; accept payments |
| **Payment Plan - Fee Eligible** | Time-payment fee assessment candidate | Assess fee per policy |
| **Collections - Eligible** | Past the statutory collections window (appearance or compliance / paid-in-full due + 60 days) with a balance, not yet referred | Refer per agency process (see [Collections](../collections/README.md) / [Refer and recall](../collections/refer-and-recall.md)) |
| **Complaint Jurat Needed** | Officer-signed complaint on file, case already past New, court jurat not yet executed | Batch **Execute Complaint Jurat** (does not change case state) |
| **Payment - Accept New** | Payments awaiting court acceptance | Accept (or correct) pending payments |

## Complaint Jurat Needed

**Complaint Jurat Needed** lists cases that already have an officer-signed complaint, are already past **New**, and still need the court jurat. Executing the jurat stores the court-signed complaint. It does not change the case state.

If more cases have become eligible since the work area was saved, the queue shows a count such as **2 eligible** and **ADD TO WORK AREA**. Confirm that prompt to add them. They do not join the saved session on their own.

Use the row action for one case, or **BATCH EXECUTE COMPLAINT JURAT** for the work area.

On a single case, **Execute Complaint Jurat** shows the same certification used on **Proceed to Pre-Plea**. When the officer's probable cause statement is submitted, the notice says signing the jurat will execute it for both the Sworn Complaint and the Officer's Probable Cause Statement, and **View Probable Cause Statement** is available. **EXECUTE COMPLAINT JURAT** stays unavailable until the certification is checked.

The batch dialog lists the cases in the work area. Its notice says: "For each case marked below, signing the jurat will execute the jurat for both the Sworn Complaint and the Officer's Probable Cause Statement. For the other cases, it will execute the jurat for the Sworn Complaint." A marked row shows **Officer's Probable Cause Statement will also be signed**.

A row stays in the work area until you choose **FINISH & CLEAR WORK AREA**. **CLOSE & KEEP WORK AREA** leaves the session in place.

![Complaint Jurat Needed with eligible cases waiting to be added to the work area](../.gitbook/assets/court-complaint-jurat-needed.png)

![Execute Complaint Jurat for one case, with the notice that both documents will be signed](../.gitbook/assets/court-execute-complaint-jurat.png)

![Batch Execute Complaint Jurat, with rows marked that the officer's probable cause statement will also be signed](../.gitbook/assets/court-batch-execute-complaint-jurat.png)

## How to work a queue

![New Case Review work area with the Overview expanded](../.gitbook/assets/court-new-case-review-overview.png)

1. Open **Dashboard** → **Work Areas - Clerk** and select a work area. The work area opens full width.
2. Expand **Overview** to see which cases belong in the work area and what its actions do.
3. For one case, select its violation number to open the case drawer, or open the **Actions** (⋯) menu at the end of the row. In **New Case Review**, this menu has **Print Envelope**, **Print Judgment**, **Print Plea Form**, **Print Citation Details (Full)**, and **Proceed to Pre-Plea**.
4. Use batch actions only when you understand the effect. Available batch buttons depend on the work area. **New Case Review** has **BATCH PRINT** and **BATCH PROCEED TO PRE-PLEA**. **FTA - Missed Appearance** has **BATCH SET SECOND APPEARANCE DATE**, **BATCH PRINT**, and **BATCH MARK "FAILURE TO APPEAR"**. In **New Case Review**, batch actions apply to every case in the work area, whether or not its checkbox is selected. A batch proceed skips a blocked row and lists it. Spot-check results.
5. When you are done for now and want to return to the same work area, choose **CLOSE & KEEP WORK AREA**. When you have finished the work area, choose **FINISH & CLEAR WORK AREA**.

![New Case Review row Actions menu](../.gitbook/assets/court-new-case-review-actions.png)

A row stays in its work area until you choose **FINISH & CLEAR WORK AREA**. A work-area button that has already succeeded turns gray (including complaint jurat, mark failure to comply, refer to collections, complete a court program, and mark a bond as batched), while print stays available. Messages use the same wording for one row and a batch.

**Clear FTC** is clerk work. Waiving the fines or costs on that action is judge-only. The message is "Only a judge can waive fines or costs (CCP Art. 45A.257)."

**Court issues warrants** is off for every court after the 6.7.0 update until an administrator turns it on. The missed show-cause queues stay either way. New warrants stay hidden while the switch is off. See [FTA, warrants, and bonds](fta-warrants-bonds.md).

### Batch print (when the queue supports it)

Use the work area's **BATCH PRINT** menu to print notices and related documents. Expand **Overview** to see which cases the work area prints. Queue-to-form mapping:

| Queue | Batch print |
|-------|-------------|
| **New Case Review** | Envelopes, judgments, **Plea Form**, citation details (full) |
| **FTA - Missed Appearance** | Initial Court Setting Notice, address labels |
| **Program Failures — Show Cause Required** (and related program missed-deadline queues) | Missed Deadline Show Cause (deferred, DSC, or generic program letter from past-due conditions), address labels |
| **Compliance — Missed Deadline** | Show Cause Capias Pro Fine, address labels |
| **Compliance — Missed Payment** | Show Cause Capias Pro Fine, address labels |
| **Surety Bond — Show Cause** | Bond company show cause, violator show cause |

FTA / CPF **show-cause** queues issue **electronic warrants** instead of batch-printing warrant paper. The warrant PDF attaches on the warrant when you **Issue Warrants**. Cases where the defendant was **under 17 at the offense** (or is flagged juvenile) do not appear in those warrant-issuance queues, and **Issue Warrants** is disabled.

Many mark / print actions stay disabled until every row on the current page has a show-cause date set.

Full catalog: [Documents and forms](documents.md).

## Tips

- Clear **payment acceptance** daily so receipts and deposits stay current.
- Do not ignore **ready to close** and **health** signals — they prevent stuck balances, open plans on disposed cases, paid post-plea cases that still need judgment or disposition, and Closed cases that somehow still owe money.
- On **Court Violation Health** search, use **Ignore closed with zero balance** when you want to hide clean Closed cases and focus on open problems (including Closed cases that still show a balance).
- Use optional **row highlight** on work queues when scanning dense result lists.
- Work queues can **keep selected items** when you refresh or navigate away and return.
- When your agency uses **OmniBase**, open the **OmniBase** tab in the work queue utility drawer to review submissions and hold status.
- If a case will not leave a queue after you act, the action may have been dialog-only (edit without state change) or a guard blocked the transition.

## Related

- [How-to: Work your queues](how-tos/work-your-queues.md)
- [Getting around](getting-around.md)
- [Create and import cases](create-and-import.md)
- [Payments](payments.md)
- [FTA, warrants, and bonds](fta-warrants-bonds.md)
- [Documents and forms](documents.md)
