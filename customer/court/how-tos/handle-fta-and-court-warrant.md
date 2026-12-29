# Handle FTA and court warrant

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![FTA case](../images/court-fta-warrants-bonds.png)

## Goal

Mark failure to appear, set show cause, and start the warrant / bond path your court uses for enforcement.

## Prerequisites

- Case that missed a required appearance
- Modify rights; warrant claims as required by your agency
- Understanding of whether LE or court staff issues the warrant in your process

## Steps — FTA

1. Open the case from the **calendar**, search, or an FTA work queue.
2. Choose **Mark failure to appear** (or the equivalent enabled action).
3. Set or confirm the **show-cause** date when prompted.
4. Confirm the case is on the **FTA** track and appears in the FTA / show-cause queue.

## Steps — warrant and bond

1. From the FTA case, use the enabled **issue / update warrant** action when your court issues from Court. The action stays disabled when the defendant was **under 17 at the offense**.
2. Confirm court-owned warrant fields; LE works service in [Warrants](../../rms/warrants/README.md) — see [Court-owned FTA and CPF](../../rms/warrants/court-owned-fta-cpf.md).
3. If bond is ordered, use **Enter bond** / **Modify bond** on the case, or find the bond under **Bond search**.

![Bond search](../images/court-bond-search.png)

4. When the defendant appears or bond is resolved, use the enabled return-from-FTA / resolve-bond actions and update dates.

## Review the probable cause statement

When the court issues warrants, the judge opens **Issue FTA Warrant** and reviews the checklist before saving.

1. Confirm **Sworn Complaint** is satisfied. Use **View Complaint** to read it.
2. Open **Review PC Statement**.
3. If the officer's statement is ready, check **Execute the probable cause statement jurat with this warrant** and choose **Execute PC Statement Jurat**. If the officer swore the statement on paper, check **The officer swore this probable cause statement on paper**, complete the affiant, sworn date, and oath administrator, and choose **Record PC Statement On Paper**.
4. If the statement needs a correction, choose **SEND BACK FOR REVISION**, enter **Revision reason for officer**, and choose **CONFIRM SEND BACK**. The officer gets the statement back on a dashboard task.
5. After the jurat is executed, the checklist shows the sworn probable cause statement as satisfied.

The judge cannot issue an FTA warrant unless the officer's probable cause statement is sworn or recorded as sworn on paper. A missing sworn complaint still blocks the warrant.

![Issue FTA Warrant checklist before the probable cause statement jurat is executed](../../.gitbook/assets/court-issue-fta-warrant-review.png)

## Expected result

- Case is on FTA (not stuck on an old appearance date).
- Show-cause date is set when required.
- Warrant and bond work are visible to the teams that must act next.

## Related

- [FTA, warrants, and bonds](../fta-warrants-bonds.md)
- [Journey: Court warrant to LE service](../../getting-started/journeys/court-warrant-to-le-service.md)
- [Working across agencies](../../getting-started/working-across-agencies.md)
- [Calendar and appearances](../calendar-and-appearances.md)
