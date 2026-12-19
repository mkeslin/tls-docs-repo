# Court decisions

**Document type:** Reference
**Audience:** Internal — support, implementation, sales, product
**Last audited:** 2026-12-19, against `release/6.7.0`

Big-picture summary of the Court V1.5 decisions in 6.7.0. Sources: the decision notes in the product repo under `ThinLine.API/ThinLine.Business.Objects/Court/`, `ThinLine.API/ThinLine.Reporting/.../Court/CourtViolations/`, `ThinLine.API/ThinLine.Data.Store/`, and `ThinLine.UI/DECISIONS.md`. Court V2 decisions stay in the [Court V2 decisions log](../../court/v2/decisions-log.md).

## Failure to appear: second appearance date and Initial Court Setting Notice

- **FTA Show Cause is retired.** The Initial Court Setting Notice (Art. 45A.104, Code of Criminal Procedure) takes its place after a missed appearance. It is offered only after a missed initial appearance: after Mark failure to appear, after changing the date while the case is in FTA, on the FTA print menu, and from FTA – Missed Appearance (row and batch). It is no longer offered after Proceed to pre-plea or on the New and Pre-Plea print menus.
- **A second appearance date replaces the show cause date on FTA cases.** It is the date in the notice and the defendant's last chance to appear before a warrant can issue (Art. 45A.104(e)). Every FTA and FTA Warrant path uses it instead of the show cause date, including "Change second appearance date", which replaces "Modify show cause date" on FTA and FTA Warrant.
- **FTA warrant.** An FTA warrant cannot issue until the second appearance date is set and has passed. This applies to the row action, the batch, and the API.
- **Missed jury trial.** Mark failure to appear for jury trial offers a new "Notice – Failure to Appear for Jury Trial" instead of FTA Show Cause. It gives the new date to appear, warns that missing it may lead to a warrant, and says the defendant may be charged the cost of summoning jurors.
- **Queue and work area names.** "FTA – Missed Show Cause" became "FTA – Missed Second Appearance" (the code is unchanged). The program queue is titled "Program - Missed Show Cause". "Compliance – Missed Show Cause" is unchanged. The dashboard groups enforcement work areas by track: FTA, Compliance, and Court program.
- **Mark failure to appear** (from Pre-Plea, or for jury trial from Trial) is refused while the case still has a final disposition date.

## Warrants, probable cause, and sworn complaints

- **Court issues warrants starts off.** Agency settings → General → Court Settings. 6.7.0 turns it off for every court. When it is on, a citation filed in that court needs the officer's probable cause statement, and the court can create FTA and CPF warrants. When it is off, the officer certifies the complaint only and new warrant actions are hidden. Warrants already issued can still be recalled, served, cleared, and resolved.
- **Probable cause statement.** When a citation is issued with probable cause statements, the system saves one sworn PDF per offense and copies it to the court case at import. Each offense is sworn on its own, using a 43-entry Class C catalog to prefill the statement. The statement is a sworn affidavit, and the default officer oath no longer says "under penalty of perjury".
- **FTA warrant needs a sworn probable cause statement.** The judge cannot issue an FTA warrant unless the officer's statement is sworn (the jurat copy is on file) or recorded as sworn on paper. CPF warrants never need the officer's probable cause.
- **CPF warrant and the sworn complaint.** Issuing a CPF warrant is no longer blocked by the sworn complaint check. FTA warrant issue and the trial and FTA actions stay gated.
- **Warrant review.** The judge must check every case before saving. If items are missing or unverified, the checkbox becomes an acknowledgment that overrides them, but a missing sworn complaint still blocks an FTA warrant. A single-case warrant opens with Add Warrant Fee on.
- **Complaint jurat.** The jurat checkbox says the clerk is authorized to execute the jurat and to apply their signature and the court seal. Proceed to pre-plea shows the same sworn complaint card, and checking it there is optional.

## Court forms and documents

- **One Plea Form.** A single Plea Form replaces Plea Form (By Mail) and Plea Form (In Person) everywhere they were offered.
- **Retired forms leave the screens.** Retired forms stay in the system for old records, but they no longer appear in print menus, dialogs, Case Documents, or sample forms. Retired so far: FTA Show Cause, Plea Form (By Mail), Plea Form (In Person), Late Notice Letter, FTA 10 Day Notice, and several older judgment forms (24, 25, and 59–65).
- **Findings and orders replace affidavits.** "Findings and Order for Arrest Warrant" replaces the FTA affidavit, and the judge e-signs it when the FTA warrant issues. "Findings and Order for Capias Pro Fine" replaces the Clerk's Affidavit for Capias Pro Fine, and the judge picks the finding at issue.
- **Show Cause Capias Pro Fine** follows the approved CPF notice wording and is no longer offered on the New and Pre-Plea print menus.
- **Chapter 45A citations.** Printed court documents cite the recodified Chapter 45A articles instead of the repealed Chapter 45 numbers, following the TMCEC 2026 Forms Book. Judgment forms follow the TMCEC 2026 models.
- **Forms filled from the case.** Summons for Defendant, the community service order, and the vacate, new trial, and teen court final orders print the facts the case already has and leave standard blanks for the rest. The Jury Summons uses the official TMCEC 2026 model.
- **Document Court Hours is required** for a court agency. A notice that prints the court hours will not print until the hours are set.
- **Save first, then print.** On a court without Court V2, a form the defendant signs (plea, time-payment application, extension request) can be printed before Save. Every other form prints after the save succeeds. Nothing records whether a form was printed.

## New cases

- **Appearance date required.** A new case with no appearance date cannot start Proceed to pre-plea.
- **A $0 fine blocks Proceed to pre-plea** and is marked on New Case Review. A missing speed is its own check.
- **The case keeps what was issued.** Citation import copies the alleged speed, posted limit, workers present, construction zone, and school zone onto the case once. The clerk can correct them on the case, and the citation keeps what the officer issued. Fines, program eligibility, and court documents read the case. The clerk can save these facts even when Court V2 is off.
- **Default fines.** Global Class C default mappings that are still $0, or still at the $200 default, get a Texas-trend base fine. Fines a court already changed and agency-specific mappings are left alone.

## Working a case

- **Clerks work the missed show-cause queues.** Clerks can work both FTA – Missed Second Appearance (formerly FTA – Missed Show Cause) and Compliance – Missed Show Cause. Issuing an FTA or CPF warrant stays judge-only.
- **Clear FTC fee waiver is judge-only.** A clerk can run Clear FTC, but only a judge can waive the fines or costs on it (Art. 45A.257).
- **CPF / FTC is not dismissed in place.** Clear the failure to comply first, then vacate the judgment or grant a new trial.
- **Pleas at trial.** A guilty or no contest plea at trial can take the ability-to-pay answer in the same dialog. Changing a plea at trial to guilty or no contest is a conviction with the judge-signed judgment.
- **V1.5 Enter plea** does not need a tablet or paper signature for a not guilty plea while Court V2 is off.
- **Work areas.** A row stays in its work area until Finish and clear. The main action turns gray once it has succeeded. Messages use the same wording for one row and a batch.
- **The prosecutor's state menu is read-only.**
- **Roles.** The judge role also gets the clerk's master record, collections, and court civil permissions. Clerks and judges can open the court reports (DPS conviction, OCA, State Quarterly, seat belt fine).
- **Dashboard.** The judge dashboard shows "Work Areas - Judge" and "Work Areas - Clerk". The clerk card starts collapsed for a judge. Full support sees both cards. Dashboard and Calendar are no longer marked beta.

## Reporting and accounting

- **OCA criminal month.** A month keeps the activity that happened in it. A case that returns from compliance or closed stays on the inactive docket lines. Vacating a judgment or moving to deferred removes dispositions only from the month of the reversal forward.
- **Reporting status** uses one set of colors: upcoming, due, past due, failed, and complete.
- **Seat belt fine report (form 40-138)** reports half of the collected base fine on the covered seat belt offenses. The local Child Safety Fine is not included.

## Related

- [Product decisions overview](README.md)
- [Court (internal)](../../court/README.md)
- [Agency & module settings](../../sops/deliver/configuration/agency-settings.md)
