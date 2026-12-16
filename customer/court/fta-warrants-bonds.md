# FTA, warrants, and bonds

![FTA case with bond](images/court-fta-warrants-bonds.png)

Failure to appear, warrant-related paths, and bond handling on court violations.

Step-by-step: [Handle FTA and court warrant](how-tos/handle-fta-and-court-warrant.md).

## Failure to appear (FTA)

When a defendant misses a required appearance:

1. Open the court violation (often from the calendar or an FTA queue).
2. Choose **Mark failure to appear** (or the equivalent enabled action).
3. Set or confirm **show-cause** information when prompted. **Mark failure to appear** keeps the show-cause date you enter. **Clear FTA** still applies the agency default date.

**Changes in 6.7.0.** On FTA, the date in step 3 is the **second appearance date**. It replaces the show-cause date on FTA cases. It is the date printed on the **Initial Court Setting Notice**, and it is the defendant's last chance to appear before a warrant can be issued under Art. 45A.104(e), C.C.P. The **appearance date** stays the initial appearance date, and it can still be reset if the defendant asks before missing it. The FTA Missed Appearance card says the defendant must appear to enter a plea.
4. The case moves onto the **FTA** track (workflow often treats this as an inactive / enforcement bucket until resolved).

From FTA, common next steps include issuing an **FTA warrant**, scheduling or updating show cause, or returning the case when the defendant appears / bond is resolved — according to the actions enabled for that state.

**Changes in 6.7.0.** On FTA and FTA Warrant, **Modify show cause date** becomes **Change second appearance date**.

## Warrants

**Court issues warrants** is on Agency settings → General → Court Settings. Version 6.7.0 turns it off for every court. Leave it off when this court does not issue warrants. Turn it on when this court issues failure-to-appear and capias pro fine warrants.

While the switch is off, new warrant actions stay hidden. **FTA — Missed Show Cause** and **Compliance — Missed Show Cause** stay in navigation so clerks can still work the hearings. The queue titles do not say a warrant is required. A warrant that was already issued can still be recalled, served, cleared, and resolved.

While the switch is on, Court Violations coordinates with the **[Warrants](../rms/warrants/README.md)** module for FTA and related enforcement.

Typical path when the court issues warrants:

1. From the FTA case (often **FTA — Missed Show Cause**), use **Issue Warrants**. Issuing the warrant stays with the judge. **Issue Warrants** is disabled when the defendant was under 17 at the offense (those cases also stay off the warrant-issuance work queues). The judge confirms the case before save, including a case that already meets every other requirement.
2. Confirm the warrant number and court-owned fields on the warrant record. An **e-signed arrest warrant PDF** is attached to the warrant automatically (CPF paths attach the **Capias Pro Fine** warrant PDF).
3. Law enforcement works service from the Warrants module — see [Court-owned FTA and CPF](../rms/warrants/court-owned-fta-cpf.md).

FTA **show-cause notices** and **address labels** print from **FTA — Missed Appearance** batch print (set show-cause dates first). **Changes in 6.7.0:** the FTA show-cause notice is retired. The notice sent after a missed initial appearance is the **Initial Court Setting Notice** (Texas and TMCEC, Art. 45A.104, C.C.P.), and on FTA **Print Show Cause Notice** becomes **Print Initial Court Setting Notice**. <mark style="color:red;">**TODO:**</mark> Confirm the 6.7.0 batch print menu name on **FTA — Missed Appearance**, and whether the batch print still needs the dates set first. A new **Notice – Failure to Appear for Jury Trial** prints from the save dialog, not from the FTA print menu. Case-level affidavits and related forms are on the case Documents grid — see [Documents and forms](documents.md).

Post-judgment non-compliance may follow a **CPF** (capias pro fine) track, including CPF warrant and CPF failed-to-comply states. Treat those as enforcement paths after conviction / compliance failure, not as a first-appearance FTA.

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

**Changes in 6.7.0.** On FTA, the second appearance date on the Initial Court Setting Notice replaces the show-cause date.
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
