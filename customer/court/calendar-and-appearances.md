# Calendar and appearances

![Court calendar with docket activity](images/court-calendar.png)

Scheduling appearances, show-cause hearings, pre-trial, and trial dates.

Step-by-step for a busy day: [Run a docket day](how-tos/run-a-docket-day.md).

## Calendar

Open **Calendar** in Court Violations to see scheduled court activity. Use it to plan a docket day, confirm who is set to appear, and jump into individual cases.

A clerk can start from the dashboard work areas. A judge dashboard does not list today's hearings. Use the calendar for those. Date filters include **All** and **None**.

Hearing attendance can be recorded as **IN PERSON**, **BY TELEPHONE**, or **BY VIDEOCONFERENCE**.

## Docket-day flow

1. Open **Calendar** (or today’s agenda on the dashboard).
2. Filter or focus on the session you are calling.
3. Open each case from the calendar entry.
4. Record the outcome (appearance, plea, continuance, FTA, etc.).
5. If the court continues the case, use a **modify date** action so the next setting appears on the calendar and in queues.

## Date types you will use

| Date / setting | Typical use |
|----------------|-------------|
| **Appearance date** | First or continued appearance (especially Pre-plea) |
| **Show-cause date** | Hearing after FTA or failed compliance / program |
| **Second appearance date** (changes in 6.7.0) | FTA only: the date on the Initial Court Setting Notice, the defendant's last chance to appear before a warrant can be issued under Art. 45A.104(e), C.C.P. It replaces the show-cause date on FTA cases |
| **Pre-trial date** | Not-guilty track before trial |
| **Trial date** | Bench or jury trial setting |
| **Follow-up date** | Soft reminder / follow-up not always tied to a state change |
| **Compliance due date** | Post-judgment or program compliance deadline |

Exact fields appear in state actions and dialogs. **Enter follow-up date** is commonly available across states as a scheduling aid.

## Change a date without changing the path

<!-- scenario: court-preplea-modify-appearance -->

Many states allow a “modify date only” action, for example:

- **Modify appearance date** (stay in Pre-plea / **PRE-PLEA**)
- Modify show-cause date (stay on FTA or FTC track). **Changes in 6.7.0:** on FTA and FTA Warrant, this action is **Change second appearance date**. After you change the date while the case is in FTA, the **Initial Court Setting Notice** is offered.
- Modify pre-trial or trial date
- Modify compliance due date

Use these when the court continues a setting but the procedural path has not changed.

Setting notices (including **Order Setting Pretrial Hearing**) can print standing **virtual appearance** details when the court turns them on in Agency settings. See [Documents and forms](documents.md) and [Agency settings](../admin/agency-settings.md).

## Show cause

Show-cause dates are central after missed appearances or failed compliance. Setting or updating the show-cause date is often required before certain enforcement actions. Show-cause information also appears on court notices (FTA show cause, program missed-deadline show cause, CPF show cause). See [Documents and forms](documents.md).

**Changes in 6.7.0.** FTA no longer uses show-cause wording for the defendant. After a missed initial appearance, the notice is the **Initial Court Setting Notice**, and its date is the **second appearance date**. The **appearance date** stays the initial appearance date, and it can still be reset if the defendant asks before missing it. Show-cause wording stays for failed compliance, court programs, capias pro fine, and surety bonds.

## Tips

- After you schedule, confirm the case still appears where you expect (calendar + relevant work queue).
- Batch tools may exist for setting show-cause dates across multiple cases — use carefully and verify a sample.
- Time zones follow agency settings; confirm compliance due dates if your court spans unusual hours or DST changes.

## Related

- [How-to: Run a docket day](how-tos/run-a-docket-day.md)
- [Reports](reports.md) — **Pre-Trials** roster for the not-guilty / pre-trial caseload
- [Getting around](getting-around.md)
- [FTA, warrants, and bonds](fta-warrants-bonds.md)
- [Court programs](court-programs.md)
- [Documents and forms](documents.md)
