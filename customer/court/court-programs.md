# Court programs

![Manage Court Program dialog for a deferred disposition](../.gitbook/assets/court-manage-court-program-deferred-disposition.png)

Deferred disposition and related diversion-style **court programs**.

Step-by-step: [Grant a court program](how-tos/grant-a-court-program.md).

## What a court program is

A **court program** is a supervised compliance path granted instead of (or before) a final conviction outcome. The court places the defendant on a program, such as deferred disposition, a driver safety course, or teen court, with a due date. Conditions, due dates, and completion rules drive whether the case can close successfully.

## Grant a program

1. Find the case in **Violations** or a Dashboard work area. The case should be in **POST-PLEA PRE-JUDGMENT** (after a guilty or no contest plea).
2. In the case row, choose **POST-PLEA PRE-JUDGMENT** in the **Procedural State** column, then choose **Grant Court Program**.
3. Choose a **Plan Type**, such as **PRE-JUDGMENT DIVERSION**.
4. Choose a **Program Type**. This list shows **No data available** until you choose a **Plan Type**. For **PRE-JUDGMENT DIVERSION**, the options include:
   - **DEFERRED DISPOSITION**
   - **DRIVER SAFETY COURSE**
   - **TEEN COURT**
   - **TOBACCO AWARENESS**
   - **ALCOHOL AWARENESS CLASS**
5. Enter the **Due Date**.
6. Turn on **Add Compliance Order Fee** if the court orders that fee, and add a **Note** if needed.
7. Choose **SAVE**. The case moves to **COURT PROGRAM**.

![Grant Court Program dialog with Program Type options](../.gitbook/assets/court-grant-court-program-type.png)

## Manage an active program

In **Violations** or the case's work area, choose the clipboard icon next to **COURT PROGRAM** in the case row. Its tooltip is **Manage Court Program**.

![Case in COURT PROGRAM with the Manage Court Program clipboard icon](../.gitbook/assets/court-manage-court-program-icon.png)

**Manage Court Program** shows when the plan started, its expected end, and any note. The programs table lists **Program Type**, **Status**, **Due Date**, **Requirements**, **Certificate #**, **Evidence Required**, **Satisfied On**, and **Actions**. Choose **ADD PROGRAM** to add another program to the plan.

A condition hides **Certificate #** until **Evidence required** is on. Satisfying that condition then requires a certificate number.

![Manage Court Program dialog for a driver safety course showing completion warnings](../.gitbook/assets/court-manage-court-program-driver-safety-course.png)

Community service on a convicted case can be completed when the hours do not pay the fine. The case stays in compliance with the remaining balance. A compliance due date that is today or already past moves forward about five business days. A later date a clerk already set stays.

## Successful completion

Open the case row's **Manage Court Program** clipboard icon. For each program, use the **Actions** column to record the outcome: **SATISFY**, **WAIVE**, or **FAIL**.

When the defendant meets program requirements:

- Resolve any warnings at the top of **Manage Court Program**. All programs must be satisfied or waived, and any balance due must be paid, before the court program can be completed.
- Confirm documents and fees match your court’s practice.
- Choose **COMPLETE - DISMISS** at the top of the dialog.

Completed programs often end in **Dismissed**.

## Failure and show cause

If the defendant does not comply:

1. Open **Manage Court Program** and choose **MARK AS FAILED** — typically sets a show-cause path. To fail an individual program, choose **FAIL** on that program's row.
2. Case moves to a **failed to comply** program state.
3. At show cause, record appearance and return to post-plea, reschedule show cause, move to FTA if they miss again, or revoke the program.

**Program Failures — Show Cause Required** batch print uses **Missed Deadline Show Cause**: the system chooses the deferred, driver safety course, or generic **court program** letter from the case’s past-due conditions. You can also print those letters (and deferred / DSC / teen-court orders, plus **Deferred Disposition Final Judgment**) from the case drawer's **DOCUMENTS** tab — see [Documents and forms](documents.md).

## Revoke without the full FTC path

Choose **REVOKE COURT PROGRAM** at the top of **Manage Court Program**. This returns the case toward **Post-plea, pre-judgment** when the program should end without completing the failure-to-comply show-cause sequence. Use the path that matches the court’s order.

**Clear FTC** can return a convicted case to **Convicted** while the post-judgment compliance order is still open. That open order does not block the return.

## Tips

- Watch **Program Failures — Show Cause Required** and **Program Show Cause — Court Action Required** for missed deadlines and unresolved show-cause.
- Keep condition due dates accurate — queues and health checks use them.
- Payment plans and program conditions are related but separate; clear both when closing.

## Related

- [How-to: Grant a court program](how-tos/grant-a-court-program.md)
- [Pleas and judgment](pleas-and-judgment.md)
- [Calendar and appearances](calendar-and-appearances.md)
- [Work queues](work-queues.md)
- [Documents and forms](documents.md)
