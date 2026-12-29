# Activate a new case

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![New case ready for activation](../images/court-violation-detail-new.png)

## Goal

Review a newly created court violation and move it to **Pre-plea** with a first appearance date so it can appear on the docket.

## Prerequisites

- Court Violations access with modify rights
- Case in **New** (often from citation → court or New Case Review)
- Correct **court** agency selected in the header

## Steps

1. Open **Court Violations**.
2. Open **Work queues** → **New case review**, or search for the violation number.
3. Open the case.
4. Confirm defendant name, offense, and citation link.
5. Set the first **appearance** date on the case before you continue. **Proceed to Pre-Plea** stays blocked with "Appearance date is required" until that date is saved. The dialog can change a date that is already on the case. It does not collect the first one.
6. Confirm the case can leave New. New Case Review marks each check on the row. **Proceed to Pre-Plea** stays blocked when:
   - The effective fine is $0. The fine is the filed complaint amount when one is set, otherwise the offense mapping. The message names the offense and tells you to set the fine on the mapping. A speeding table that finds a band above $0 is not this block. Child-safety and other fee lines are not part of the fine.
   - Both speeds are on a speeding case and no band matches (the alleged speed is not above the posted limit). The message names both speeds. Fix the speeds on the case. A missing speed is its own check, not the $0-fine check.
7. Choose **Proceed to Pre-Plea**. A batch skips a blocked row and moves the others. The result lists each skipped case.
8. Confirm the case left New Case Review and appears on **Calendar** for the appearance date.

## Sign the jurat in the Proceed to Pre-Plea dialog

**Proceed to Pre-Plea** opens **Proceed to Pre-Plea** for that court violation. Review the **Sworn Complaint** section before you save.

1. Open **View Complaint** if you need to read the complaint.
2. Read the notice under the certification.
   - "Signing the jurat will execute the jurat for both the Sworn Complaint and the Officer's Probable Cause Statement." means the officer has submitted the probable cause statement. **View Probable Cause Statement** is available next to **View Sworn Complaint**.
   - "Signing the jurat will execute the jurat for the Sworn Complaint." means only the complaint is signed.
3. Check "I certify that I am authorized to execute this jurat and authorize applying my signature and the court seal to this sworn complaint." when you are signing now.
4. Confirm the **Appearance Date**, add a **Note** if needed, and choose **Save**.

You can save and move the case to Pre-Plea without checking the certification. The complaint then stays unsigned. Cases that are already past **New** and still need the court jurat appear on **Complaint Jurat Needed**. See [Work queues](../work-queues.md).

![Proceed to Pre-Plea with the jurat certification and the notice that both documents will be signed](../../.gitbook/assets/court-proceed-to-preplea-sign-jurat.png)

If the case should not proceed in your court, use **Transfer** or **Void** per agency policy instead of activating.

## Speeds and stop facts

Citation import copies alleged speed, posted limit, workers present, construction zone, and school zone onto the case once. After that, the case keeps its own copy. Correcting them on the case does not change the citation. Program eligibility, the speeding fine, and **Proceed to Pre-Plea** read the case.

## Expected result

- Procedural state is **Pre-plea** (or your court’s active intake state).
- Appearance date is set.
- Case is available for plea, scheduling, and payment actions as rules allow.

## Related

- [Create and import cases](../create-and-import.md)
- [Citation to court](../../rms/citations/citation-to-court.md)
- [Work queues](../work-queues.md)
- [How-to: Run a docket day](run-a-docket-day.md)
