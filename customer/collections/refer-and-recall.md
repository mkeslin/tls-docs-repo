# Refer and recall

Move eligible court violations into (or out of) third-party collections from **Court**.

## When a case becomes eligible

Under Tex. Code Crim. Proc. Art. 103.0031, eligibility is based on a **source date** plus at least **60 days** (eligible on the **61st day** after that date), not on whether a CPF warrant exists. Day counting uses the **agency local calendar** (the court’s time zone), not UTC midnight.

| Case type | Source date |
|-----------|-------------|
| Unadjudicated (e.g. FTA / appearance path) | Required **appearance** date |
| Adjudicated / dismissal with money owed | **Compliance due** (paid-in-full) date — defaults to judgment + 5 business days; payment plans and community-service due dates can extend it |

Later-assessed fees can age on their own clock. Referring may place only the amounts that are already past their window; remaining principal can follow as additional referral items when eligible.

## Eligibility indicators

Open **Violations → Accounting → Collections**. On the **Collections** card you typically see:

| Chip | Meaning |
|------|---------|
| **ELIGIBLE** | May be referred |
| **IN COLLECTIONS** | Already referred |
| **NOT ELIGIBLE** | Not referable under current rules |

The card also shows eligibility **basis**, **source date**, and **eligibility date** when available. Common blockers: indigency rules that suppress TPC, principal/balance rules, **unpaid TPC already on the case** (a second TPC is not assessed until the existing unpaid TPC is reversed), missing appearance or compliance due dates — follow your court policy and on-screen warnings.

![Collections tab for an eligible court violation showing the ELIGIBLE status, prospective TPC fee, and Refer to Collections button](../.gitbook/assets/collections-case-eligible.png)

Collections activity (referred, recalled, supplemental, adjusted, satisfied, and related events) also appears on the case timeline when those events occur.

## Refer a case

1. Open **Violations → Accounting → Collections** for the court violation.
2. Confirm **ELIGIBLE** (or find the case in the **Collections - Eligible** / CV|13 work queue).
3. Choose **Refer to collections** (add a note when prompted).
4. Confirm the case shows **IN COLLECTIONS**.
5. Find it under [Referred accounts](referred-accounts.md).

![Refer to collections dialog showing a warning about the TPC fee, an optional note field, and Cancel and Refer buttons](../.gitbook/assets/collections-refer-dialog.png)

### Batch refer

Use the **Collections - Eligible** Court work queue and **Refer to Collections** / **Batch Refer to Collections** when referring many eligible cases at once.

![Collections - Eligible work queue listing 10 violations with selectable rows and the Batch Refer to Collections button](../.gitbook/assets/collections-eligible-work-queue.png)

### Refer additional amounts

The **Collections - Supplemental** work queue lists cases already in collections that have additional amounts ready to refer. To refer the additional amount for one case, open **Violations → Accounting → Collections** and choose **Refer additional**. To refer additional amounts for multiple cases, use **Batch Refer Additional** from the **Collections - Supplemental** queue.

## Recall a case

![Collections tab for a case in collections showing vendor details, referred amounts, Apply Collections Payment, and Recall from Collections](../.gitbook/assets/collections-case-referred.png)

1. Open **Violations → Accounting → Collections** for the violation that is **IN COLLECTIONS**.
2. Choose **Recall from collections**.
3. Enter the required **Reason**. You can also add an optional note.
4. Confirm status updates and that portfolio filters no longer show it as active referred (or show **RECALLED**).

![Recall from collections dialog showing the required Reason field, an optional note field, and Cancel and Recall buttons](../.gitbook/assets/collections-recall-dialog.png)

## Apply collections payment (Court)

**Apply collections payment** is available in version 6.7 under **Violations → Accounting → Collections** for users with Collections **modify** permission. Prefer the Collections module [Payment entry](payment-entry.md) / [Payment import](payment-import.md) for vendor remittance so portfolio and disbursements stay consistent — follow your agency SOP.

## Admin setup (context)

Only **Thin Line Support** can configure agency collections vendor name/contact and auto-refer days (minimum 60) under **Admin → Agency & Module Settings → General → Third-Party Collections**. The Collections module is enabled under **Modules**.

## Related

- [Referred accounts](referred-accounts.md)
- [Court — Work queues](../court/work-queues.md)
