# Work your queues

![Work Areas - Clerk on the Court dashboard](../../.gitbook/assets/court-work-areas-clerk.png)

## Goal

Clear the highest-priority Court work queues in a sensible daily order so intake, money, and enforcement stay current.

## Prerequisites

- Court Violations access
- Familiarity with what each queue means — see [Work queues](../work-queues.md)

## Steps

1. Open **Court Violations** → **Dashboard** and go to **Work Areas - Clerk**. Select a work area to open it, then expand **Overview** to see what that work area contains.
2. Work queues in this order unless your court administrator sets a different priority:

| Order | Queue (typical) | What to do |
|------:|-----------------|------------|
| 1 | **Payment - Accept New** | Accept or correct pending payments — [Take and accept a payment](take-and-accept-a-payment.md) |
| 2 | **New Case Review** | Activate or transfer/void — [Activate a new case](activate-a-new-case.md) |
| 3 | **Complaint Jurat Needed** | Execute the court jurat on cases already past New. If the queue shows **eligible** and **ADD TO WORK AREA**, confirm that prompt to add the new cases. Use the row action or **BATCH EXECUTE COMPLAINT JURAT**. This does not change the case state. See [Work queues](../work-queues.md#complaint-jurat-needed). |
| 4 | **FTA / show cause** | Show cause, warrant, bond, or return — [Handle FTA and court warrant](handle-fta-and-court-warrant.md) |
| 5 | **Missed payment / compliance** | Notices, show cause, accept payments |
| 6 | Program / collections / follow-up | Per court priority |

3. For each row: select the violation number to open the case drawer, or use the **Actions** (⋯) menu at the end of the row. Take the appropriate action (not only an edit dialog) and confirm the case's new state.
4. Use batch actions only when you understand the effect. Check the work area's **Overview** first to see which cases a batch action applies to. For example, **New Case Review** has **BATCH PRINT** and **BATCH PROCEED TO PRE-PLEA**, which apply to every case in that work area. Spot-check a few results. Many print and mark actions require a show-cause date on every row on the page first. Which form each queue prints is listed in [Documents and forms](../documents.md).

![Work area row Actions menu](../../.gitbook/assets/court-new-case-review-actions.png)

5. Choose **CLOSE & KEEP WORK AREA** to save the work area and return to it later, or **FINISH & CLEAR WORK AREA** when you are finished. Rows stay in the work area until you finish and clear it.

![Complaint Jurat Needed, including cases that are eligible to add to the work area](../../.gitbook/assets/court-complaint-jurat-needed.png)

## Expected result

- Pending payments are not aging overnight.
- New cases are activated onto the docket.
- Enforcement and compliance queues shrink to true exceptions.

## Related

- [Work queues](../work-queues.md)
- [Getting around](../getting-around.md)
- [Court clerk workshop](../../training/court-clerk-workshop.md)
- [Documents and forms](../documents.md)
