# Court documents and forms

Court Violations generates Texas municipal-court style PDFs from the case. Templates can vary by agency letterhead, seal, and judge signature images.

State filings (OCA, DPS conviction, State Quarterly) are separate — see [Reports](reports.md).

**How to read the grid**

| Column | Meaning |
|--------|---------|
| **Used?** | Whether clerks use it in a live workflow (**Yes**), it is created automatically, it is Support-only, or it is **not** offered. |
| **How** | What happens: clerk print, batch print, auto-attach, kiosk signing, electronic warrant issuance, or retired. |
| **Where** | The screen or queue. **Documents** = case utility drawer → Documents grid (age rules may hide a row). **Sample court forms** = Thin Line Support only (same court forms, sample data; citation copies are not on that page). |

Many work-queue print actions stay disabled until every row on the page has a show-cause date.

## Printing from a case action

On a court that has not turned on Court V2, a form the defendant signs (the plea, a time-payment application, or an extension request) can be printed before you save. It does not block Save. Every other form prints after the save succeeds. The dialog lists those forms as a document table and opens the PDF in the viewer. The same forms stay on the row print menu for the state the case is in. The by-mail plea form is not offered from these dialogs. It remains on Documents.

The sworn complaint card opens the complaint in the viewer. When the court issues warrants, the officer's probable cause statement is stored as a PDF on the citation and on the case. Recording a sworn complaint with a PDF scan puts that scan on the timeline.

---

## Catalog

| Form | Used? | How | Where |
|------|-------|-----|-------|
| **Court violation summary** (Overview) | Yes | Clerk prints a case statement / cover sheet (not OCA). | Case **Print Overview**. Also on Sample court forms. |
| **Citation Details (Full)** | Yes | Clerk prints the full citation packet from the linked citation. Often auto-attached at intake when a citation PDF can be generated. | Case **Print Citation**; **New Case Review** → Batch Print → Citation Details (Full); Attachments tab when auto-saved. Needs a live citation — **not** on Sample court forms. |
| **Citation Details (Public)** | Yes | Clerk prints the public citation copy. | Case **Print Citation**. Needs a live citation — **not** on Sample court forms. |
| **Citation Details (Court copy)** | Yes | Clerk prints the court-copy citation. | Case **Print Citation**. Needs a live citation — **not** on Sample court forms. |
| **Envelope** | Yes | Clerk prints a mailing envelope for the defendant. | Documents; **New Case Review** → Batch Print → Envelopes; Sample court forms. |
| **FTA / missed-appearance address labels** | Yes | Batch-prints Avery-style address labels for mailing notices. Not a single-case Documents item. | **FTA — Missed Appearance**, **Program Failures — Show Cause Required**, **Compliance — Missed Deadline**, and **Compliance — Missed Payment** → Batch Print → Address labels (sheet). **Not** on Documents. |
| **Complaint** | Yes | Clerk can print a filled complaint. The **electronically sworn** layout is auto-attached when the court violation is created from a citation with an officer certification date. After officer sign, complaint text is **locked**. The court-signed copy keeps the defendant name and the charge language from that oath. A later catalog edit of the offense citation does not block **Proceed to Pre-Plea**. Cases already past **New** that still need a court jurat appear on **Complaint Jurat Needed** — use **Execute Complaint Jurat** (batch) to store the final court-signed PDF without changing case state. Empty / filled / e-signed layouts exist. When **Enable Court Complaint Filing** is on, **File Complaint** on Court Violation Search dockets a sworn complaint that did not start as a citation. The dialog can generate the cause number, and the offense and person are chosen on the cards. The appearance date is the offense date plus the court's appearance-day setting. Business days are weekdays and do not skip holidays. A case created from a citation still uses the citation's appearance date. The case stays New once the oath is on it. | Documents (filled); Attachments tab (e-signed auto-attach at intake); **Complaint Jurat Needed** work queue; Court Violation Search → **File Complaint**; Sample court forms (including e-signed reprint). No auto-attach until the citing officer certified the citation. |
| **Complaint (blank / empty body)** | Support / special | Empty-body complaint (header/footer from the case) for manual completion. | Sample court forms → complaint **Empty**. Not a separate Documents title. |
| **Initial Court Setting Notice** | Yes | Clerk prints the first-appearance / setting letter. When the court enables **virtual appearance** in Agency settings, the notice can include join URL / meeting ID / dial-in. **Changes in 6.7.0:** this same notice is the notice sent after a missed initial appearance on FTA, and it replaces the retired FTA show-cause notice. It is no longer a first-appearance notice: it is removed from the **Proceed to Pre-Plea** dialog and from the New and Pre-plea menus. It is offered only after a missed initial appearance: after **Mark failure to appear**, in the FTA print menu, and after changing the date while the case is in FTA. The FTA Warrant print menu does not offer it. | Documents; Sample court forms. |
| **Order Setting Pretrial Hearing** | Yes | Clerk prints the order that sets the pre-trial hearing after a not-guilty / pre-trial path. Can include the same virtual-appearance block when enabled. When the case has no time, the order uses **Pretrial Hearing Text** from Agency settings; a time on the case prints instead. Replaces the older Pre-Trial Setting Notice title in the clerk list. | Documents (not-guilty / pre-trial path); Sample court forms. |
| **Summons for Defendant** | Yes | Clerk prints a defendant summons filled from the case: defendant, address, appearance date, court hours, court address, offense, and the person who swore to the complaint. The signature block is the court seal and the judge's name. Blank fields stay blank. The officer's return is left blank for the officer who serves it. | Documents; Sample court forms. |
| **Jury Summons** | Yes | Clerk prints a jury summons. | Documents; Sample court forms. |
| **School/Work Excuse** | Yes | Clerk prints an excuse letter for school or work from a court setting. | Documents; Sample court forms. |
| **FTA 10 Day Notice** | Yes | Clerk prints a ten-day FTA notice (separate from the FTA show-cause letter used in the missed-appearance queue; in 6.7.0 that letter is replaced by the Initial Court Setting Notice). | Documents; Sample court forms. |
| **Late Notice Letter** | Yes | Clerk prints a late / missed-payment notice; also batched for the missed-payment queue. | Documents; **Compliance — Missed Payment** → Batch Print → Late Notice Letter; Sample court forms. |
| **Notice Following Plea by Mail** | Yes | Clerk prints the follow-up notice after a mailed plea. | Documents; Sample court forms. |
| **Plea Form (By Mail)** | Yes | Clerk prints the mail plea form; can be included in a kiosk signing packet. | Documents; kiosk document signing (from the case); Sample court forms. |
| **Plea Form (In Person)** | Yes | Clerk prints the in-person plea form; batch-prints for new cases; kiosk: defendant chooses plea, signs, and the signed PDF attaches to the case. | Documents; **New Case Review** → Batch Print → Plea - In Person; kiosk document signing; Sample court forms. |
| **Plea / no contest at payment** | Yes (automatic) | System attaches the plea PDF when payment records a no-contest (or equivalent) plea. Clerks do not pick this from Documents. | Attachments tab after online or window payment on that path. **Not** on Documents. |
| **Judgment** | Yes | Clerk prints the judgment; also batched for new-case review. The citation fine stays on the judgment after the case is paid. The e-sign judgment shows assessed fine and costs, and the remaining balance is what is still owed. | Documents; **New Case Review** → Batch Print → Judgments; Sample court forms. |
| **Judgment Not Guilty (Adult and Juvenile)** | Yes | Clerk prints the not-guilty / acquittal judgment. | Documents; Sample court forms. |
| **Judgment/Jury Waived Guilty** | Yes | Clerk prints the jury-waived guilty judgment. | Documents; Sample court forms. |
| **Judgment/Jury Verdict (Juvenile)** | Yes | Clerk prints the juvenile jury-verdict judgment. Hidden unless age at offense is under 17. | Documents (juvenile-at-offense only); Sample court forms. |
| **Judgment — Alcohol by Minor** | Yes | Clerk prints the alcohol-by-minor judgment. Hidden unless age at offense is under 21. | Documents (under 21 at offense); Sample court forms. |
| **Motion and Order to Dismiss** | Yes | Clerk prints the motion and order to dismiss. | Documents; Sample court forms. |
| **Dismissal: Compliance Dismissal** | Yes | Clerk prints the compliance-dismissal order (for example after program completion). It stays in the print menu in Pre-Plea, Post-Plea, Pre-Trial, Trial, and Verdict Returned while **Dismiss Case** is still available. | Documents; Sample court forms. |
| **Jail Credit Addendum** | Yes | Clerk prints jail-credit language. Hidden if under 17 at offense. | Documents (adult only); Sample court forms. |
| **Order of Commitment** | Yes | Clerk prints an order of commitment. Hidden if under 17 at offense. | Documents (adult only); Sample court forms. |
| **Chemically Dependent Person Order** | Yes | Clerk prints that order when the court uses it. | Documents; Sample court forms. |
| **Juvenile Continuing Obligation** | Yes | Clerk prints juvenile continuing-obligation language. | Documents; Sample court forms. |
| **DPS Correction Form** | Yes | Clerk prints a DPS correction form. | Documents; Sample court forms. |
| **Deferred Disposition Order** | Yes | Clerk prints the standard deferred-disposition order when granting that program. | Documents; Sample court forms. See [Court programs](court-programs.md). |
| **Deferred Disposition Order (Under 25)** | Yes | Clerk prints the under-25 deferred order. Hidden unless age at offense is under 25. | Documents (under 25 at offense); Sample court forms. |
| **Deferred Disposition: Extension** | Yes | Clerk prints a deferral extension. | Documents; Sample court forms. |
| **Deferred Disposition Show Cause** | Yes | Clerk prints the deferred show-cause letter. Also produced when **Missed Deadline Show Cause** resolves to a deferred condition. | Documents; also via **Program Failures — Show Cause Required** → Batch Print → Missed Deadline Show Cause (when the unmet condition is deferred); Sample court forms. |
| **Court Program Show Cause** | Yes | Clerk prints the generic (non-deferred / non-DSC) program show-cause letter. Also produced when **Missed Deadline Show Cause** resolves to a generic program condition. | Documents; also via **Program Failures — Show Cause Required** → Batch Print → Missed Deadline Show Cause (when the unmet condition is a generic program); Sample court forms. |
| **Missed Deadline Show Cause** | Yes | Clerk or batch print; the system picks **Deferred**, **DSC**, or **Court Program** show-cause text from the case’s past-due program conditions. | Documents; **Program Failures — Show Cause Required** → Batch Print → Missed Deadline Show Cause; Sample court forms. |
| **DSC Request Packet** | Yes | Clerk prints the driver safety course request packet. | Documents; Sample court forms. |
| **DSC Show Cause** | Yes | Clerk prints DSC show cause. Also produced when **Missed Deadline Show Cause** resolves to a DSC condition. | Documents; also via **Program Failures — Show Cause Required** batch (when the unmet condition is DSC); Sample court forms. |
| **DSC Final Judgment** | Yes | Clerk prints the DSC final judgment. | Documents; Sample court forms. |
| **DSC Court Order** | No (not in clerk list) | Factory exists internally; clerks do not see it on Documents. Use DSC Request Packet, DSC Show Cause, and DSC Final Judgment instead. | Not on Documents. |
| **Teen Court Request** | Yes | Clerk prints the teen-court request. | Documents; Sample court forms. |
| **Teen Court Order** | Yes | Clerk prints the teen-court order. | Documents; Sample court forms. |
| **Teen Court Jury Instructions** | Yes | Clerk prints teen-court jury instructions. | Documents; Sample court forms. |
| **Teen Court Community Service Referral** | Yes | Clerk prints the teen-court community-service referral. | Documents; Sample court forms. |
| **Application for Time Payment, Extension, Community Service, or Waiver** | Yes | Clerk prints the time-payment / extension / community-service / waiver application. | Documents; Sample court forms. See [Payment plans](payment-plans.md). |
| **Installment Agreement Order** | Yes | Clerk prints the installment-plan order. | Documents; Sample court forms. |
| **Community Service Order** | Yes | Clerk prints the 2026 community-service order (Article 45A.254). The defendant, fine and costs, judgment date, hours, and due date come from the case when they exist. The eight-hour credit is the court's hourly rate times eight, and it is never less than $150. Choices the case does not store stay blank. | Documents; Sample court forms. |
| **Show Cause** | Yes | Clerk prints the FTA / general show-cause notice; also batched as the FTA missed-appearance notice and as the violator letter on the surety queue. **Changes in 6.7.0:** the FTA show-cause notice is retired and replaced by the **Initial Court Setting Notice**. The **Surety Bond — Show Cause** batch no longer prints a violator letter; it prints only the **Bond Company Show Cause** letter to the surety. When Agency settings **Show Cause Hearing Text** is set, the letter uses that phrase; otherwise it keeps the citation business-hours line. | Documents; **FTA — Missed Appearance** → Batch Print → Show Cause Notice (in 6.7.0, **FTA — Missed Second Appearance** → Batch Print → **Print Initial Court Setting Notice**); **Surety Bond — Show Cause** → Batch Print → Violator Show Cause (removed in 6.7.0); Sample court forms. See [FTA, warrants, and bonds](fta-warrants-bonds.md). |
| **Show Cause Capias Pro Fine** | Yes | Clerk prints the CPF show-cause notice; also batched on compliance queues. Hidden if under 17 at offense. | Documents (adult only); **Compliance — Missed Deadline** and **Compliance — Missed Payment** → Batch Print → Show Cause Capias Pro Fine; Sample court forms. |
| **Bond Company Show Cause** | Yes | Clerk prints the surety / bond-company show-cause letter; also batched on the surety queue. **Changes in 6.7.0:** the letter uses the show cause date. On an FTA Warrant case with no show cause date, it uses the second appearance date. | Documents; **Surety Bond — Show Cause** → Batch Print → Bond Company Show Cause; Sample court forms. |
| **Arrest Warrant** | Yes | Clerk can print from the case (adult). **Issuance** is electronic: Issue Warrants attaches an **e-signed** PDF to the **warrant** (not batch-printed as blank paper). Empty / filled / e-signed layouts exist. Hidden if under 17 at offense. | Documents (adult only); **FTA — Missed Show Cause** (in 6.7.0, **FTA — Missed Second Appearance**) → **Issue Warrants** (e-signed PDF on the warrant); Sample court forms. |
| **Warrant: Capias Pro Fine** | Yes | Same pattern as arrest warrant, for post-judgment CPF. Hidden if under 17 at offense. | Documents (adult only); **Compliance — Missed Show Cause** → **Issue Warrants** (e-signed PDF on the warrant); Sample court forms. |
| **Affidavit for Probable Cause for Failure to Appear** | Yes | Clerk prints the court FTA probable-cause affidavit. | Documents; Sample court forms. |
| **Affidavit for Probable Cause for Failure to Appear (Citation)** | Yes | Clerk prints the citation-based FTA probable-cause affidavit. | Documents; Sample court forms. |
| **Clerk’s Affidavit for Capias Pro Fine** | Yes | Clerk prints the clerk CPF affidavit. Hidden if under 17 at offense. | Documents (adult only); Sample court forms. |
| **Violation of Promise to Appear** | Yes | Clerk prints the violation-of-promise-to-appear form. | Documents; Sample court forms. |
| **Warrant: Capias** (Chapter 23) | No | Retired. FTA uses **Arrest Warrant**. | Not offered in the clerk UI. |
| **Affidavit for Probable Cause** (generic) | No | Not offered. Use the FTA affidavits above. | Not offered in the clerk UI. |
| **Deferred Disposition Final Judgment** | Yes | Clerk prints the deferred-disposition final judgment. | Documents; Sample court forms. See [Court programs](court-programs.md). |

---

### Changes in 6.7.0: FTA notices

On FTA, the defendant no longer gets show-cause wording. Texas and TMCEC call the notice sent after a missed initial appearance **Notice – Initial Court Setting** (Art. 45A.104, C.C.P.).

- The old FTA show-cause notice is retired and replaced by the **Initial Court Setting Notice**.
- The **Initial Court Setting Notice** is the same Documents item as the existing notice of that name. It is no longer offered as a first-appearance notice: it is removed from the **Proceed to Pre-Plea** dialog and from the New and Pre-plea menus. It is offered only after a missed initial appearance: after **Mark failure to appear**, in the FTA print menu, and after changing the date while the case is in FTA. The FTA Warrant print menu does not offer it.
- The notice always prints the **second appearance date**. If no second appearance date is set, the date is left blank. It never falls back to the appearance date. That date is the defendant's last chance to appear before a warrant can be issued under Art. 45A.104(e).
- Agency settings **Show Cause Hearing Text** does not feed the Initial Court Setting Notice.
- On FTA, **Print Show Cause Notice** becomes **Print Initial Court Setting Notice**. The batch print on **FTA — Missed Second Appearance** uses the same label, and the dates must still be set first.
- The footer has **Dated: {date}** and the seal on the left. On the right it lists Judge {name}, Judge, Municipal Court, City, and County, Texas. There is no signature line. The clerk may print and mail it.
- A new **Notice – Failure to Appear for Jury Trial** is offered after you save the Modify State dialog for **Mark failure to appear (jury trial)**. It is not on the FTA print menu.
- The **Surety Bond — Show Cause** batch (FTA Warrant and CPF Warrant) prints only the **Bond Company Show Cause** letter to the surety. There is no violator letter anymore.
- Show-cause wording stays for **Bond Company Show Cause**, **Show Cause Capias Pro Fine**, and the deferred and court program show-cause letters.

## Tips

- Print from the **case** when you need one form; use **work-queue batch print** when you are mailing a queue of notices or labels.
- **Issue Warrants** is the issuance path — it creates the electronic warrant PDF. FTA / CPF show-cause queues do not batch-print warrant paper.
- If a form is missing from Documents, it is usually an age-at-offense rule (adult-only warrants/CPF, juvenile jury verdict, under-21 alcohol judgment, under-25 deferred).
- Online payment URL and related fields may appear on defendant-facing notices when configured.
- Virtual appearance text on setting notices comes from **Admin → Agency & Module Settings → General**. If the block is missing, the setting is off or the join URL / meeting ID is blank.

## Related

- [Reports](reports.md)
- [Work queues](work-queues.md)
- [Getting around](getting-around.md)
- [Pleas and judgment](pleas-and-judgment.md)
- [Court programs](court-programs.md)
- [FTA, warrants, and bonds](fta-warrants-bonds.md)
- [Payment plans](payment-plans.md)
- [Court overview](README.md)
