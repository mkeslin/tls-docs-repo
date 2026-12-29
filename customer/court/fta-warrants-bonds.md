# FTA, warrants, and bonds

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![FTA case with bond](images/court-fta-warrants-bonds.png)

Failure to appear, warrant-related paths, and bond handling on court violations.

Step-by-step: [Handle FTA and court warrant](how-tos/handle-fta-and-court-warrant.md).

## Failure to appear (FTA)

When a defendant misses a required appearance:

1. Open the court violation (often from the calendar or an FTA queue).
2. Choose **Mark failure to appear** (or the equivalent enabled action).
3. Set or confirm **show-cause** information when prompted. **Mark failure to appear** keeps the show-cause date you enter. **Clear FTA** still applies the agency default date.
4. The case moves onto the **FTA** track (workflow often treats this as an inactive / enforcement bucket until resolved).

The **FTA — Missed Appearance** work area shows a **Second Appearance Date** column. Batch actions on that work area include **BATCH SET SECOND APPEARANCE DATE**, **BATCH PRINT**, and **BATCH MARK "FAILURE TO APPEAR"**.

![FTA — Missed Appearance work area with the Second Appearance Date column](../.gitbook/assets/court-fta-missed-appearance-second-appearance.png)

From FTA, common next steps include issuing an **FTA warrant**, scheduling or updating show cause, or returning the case when the defendant appears / bond is resolved — according to the actions enabled for that state.

## Warrants

**Court issues warrants** is on Agency settings → General → Court Settings. Version 6.7.0 turns it off for every court. Leave it off when this court does not issue warrants. Turn it on when this court issues failure-to-appear and capias pro fine warrants.

While the switch is off, new warrant actions stay hidden. **FTA — Missed Show Cause** and **Compliance — Missed Show Cause** stay in navigation so clerks can still work the hearings. The queue titles do not say a warrant is required. A warrant that was already issued can still be recalled, served, cleared, and resolved.

While the switch is on, Court Violations coordinates with the **[Warrants](../rms/warrants/README.md)** module for FTA and related enforcement.

Typical path when the court issues warrants:

1. From the FTA case (often **FTA — Missed Show Cause**), use **Issue Warrants**. Issuing the warrant stays with the judge. **Issue Warrants** is disabled when the defendant was under 17 at the offense (those cases also stay off the warrant-issuance work queues). The judge confirms the case before save, including a case that already meets every other requirement.
2. Confirm the warrant number and court-owned fields on the warrant record. An **e-signed arrest warrant PDF** is attached to the warrant automatically (CPF paths attach the **Capias Pro Fine** warrant PDF).
3. Law enforcement works service from the Warrants module — see [Court-owned FTA and CPF](../rms/warrants/court-owned-fta-cpf.md).

FTA **show-cause notices** and **address labels** print from **FTA — Missed Appearance** batch print (set show-cause dates first). Case-level affidavits and related forms are on the case Documents grid — see [Documents and forms](documents.md).

Post-judgment non-compliance may follow a **CPF** (capias pro fine) track, including CPF warrant and CPF failed-to-comply states. Treat those as enforcement paths after conviction / compliance failure, not as a first-appearance FTA.

### Probable cause, sworn complaints, and warrant review

- **FTA warrants need a sworn probable cause statement.** The judge cannot issue an FTA warrant unless the officer's probable cause statement is sworn (the jurat copy is on file) or recorded as sworn on paper.
- **CPF warrants** never require the officer's probable cause statement, and issuing a CPF warrant is not blocked by the sworn complaint check.
- **Warrant review.** The judge must check every case before saving. When items are missing or unverified, checking the box acts as an acknowledgment override, except a missing sworn complaint still blocks an FTA warrant. A single-case warrant opens with **Add Warrant Fee** on.
- **Findings and orders.** **Findings and Order for Arrest Warrant** (e-signed by the judge at issue) and **Findings and Order for Capias Pro Fine** (judge picks the finding at issue) replace the older FTA and clerk CPF affidavits.


### Reviewing the probable cause statement before an FTA warrant

**Issue FTA Warrant** lists the requirements for the citation. The dialog says to review each case before you sign, and to check each case before you save.

The **Sworn Complaint** row shows whether the complaint is satisfied, with **View Complaint**. The **Sworn Probable Cause Statement** row shows the officer's statement status. Before the jurat is executed, that row can read "Submitted by officer — jurat not yet executed." **Review PC Statement** opens **Sworn Probable Cause Statement**.

In that dialog the judge can:

- Check **Execute the probable cause statement jurat with this warrant**, then choose **Execute PC Statement Jurat**.
- Record a paper statement with **The officer swore this probable cause statement on paper**, including **Affiant (Officer)**, **Sworn Date**, and **Oath Administered By**, then **Record PC Statement On Paper**.
- Choose **SEND BACK FOR REVISION**, enter the **Revision reason for officer**, and choose **CONFIRM SEND BACK**.

After the jurat is executed, the statement dialog says "Satisfied — PC statement jurat executed," and the checklist row reads "Sworn Probable Cause Statement: Satisfied — PC statement jurat executed."

A missing sworn complaint still blocks an FTA warrant. The acknowledgment checkbox is "I acknowledge the missing/unverified items and override to issue this warrant." **Add Warrant Fee** is on the same dialog.

![Issue FTA Warrant checklist with the sworn complaint and probable cause statement rows](../.gitbook/assets/court-issue-fta-warrant-review.png)

![Sworn Probable Cause Statement dialog with a revision reason ready to send back](../.gitbook/assets/court-issue-fta-warrant-send-back.png)

![Execute PC Statement Jurat checked on the sworn probable cause statement](../.gitbook/assets/court-execute-pc-statement-jurat.png)

![Issue FTA Warrant checklist after the probable cause statement jurat is executed](../.gitbook/assets/court-issue-fta-warrant-pc-satisfied.png)

Cross-agency handoff: [Journey — Court warrant to LE service](../getting-started/journeys/court-warrant-to-le-service.md).

## Bonds

![Bond search](images/court-bond-search.png)

Bond actions are available on most active states (typically not on brand-new unactivated cases):

| Action | Purpose |
|--------|---------|
| **Enter bond** | Record a new bond on the case |
| **Modify bond** | Update an existing bond |
| **Resolve bond** | Close out the bond per court outcome |

Use **Bond search** (Court Violations → Search bonds) when you need to find bonds across cases. Surety bond show-cause work often appears in a dedicated work queue; that queue can **batch print** the bond-company show-cause letter and the violator show-cause letter. Bond search (and work queues) can optionally **highlight rows** while you scan a long list.

When you enter or resolve a bond that has a **surety person**, that person is used as the **default depositor** — change it only when the deposit belongs to someone else.

Bond rules can **block** other transitions until the bond situation is consistent with the next court action. If a plea or disposition action is disabled, check for an outstanding bond requirement.

## Returning from FTA

Typical resolution patterns (availability depends on state):

- Defendant appears at show cause → record appearance and return to the appropriate pre-plea / post-plea state
- Bond hearing / bond posted → use bond actions and enabled FTA-resolution actions
- Warrant recalled / case resumed → follow the enabled transition and update dates

## Related

- [How-to: Handle FTA and court warrant](how-tos/handle-fta-and-court-warrant.md)
- [Warrants](../rms/warrants/README.md)
- [Journey — Court warrant to LE service](../getting-started/journeys/court-warrant-to-le-service.md)
- [Working across agencies](../getting-started/working-across-agencies.md)
- [Case lifecycle](case-lifecycle.md)
- [Calendar and appearances](calendar-and-appearances.md)
- [Work queues](work-queues.md)
- [Documents and forms](documents.md)
