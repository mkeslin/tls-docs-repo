# Working across agencies

![Header showing the current agency name, with the user menu open to the Agency selector](../.gitbook/assets/gs-working-across-agencies-header.png)

How **agency context** differs from **product mode** (RMS / CAD / JAIL), how to switch agencies, and how to recover when lists look empty or actions are missing.

Use this page if your login can open more than one agency (for example a police department and its court, shared dispatch, or a jail facility). If you work in only one agency, the header always shows that agency and you can skip the rest.

## Agency vs product mode

| Concept | Where it lives | What it controls |
|---------|----------------|------------------|
| **Agency** | Header name / logo; **Agency** in the user menu | Which agency’s records, codes, and queues you create and search in |
| **Product mode** | Header **RMS** / **CAD** / **JAIL** | Which shell and tools you see (records vs live dispatch vs Command Center) |

Switching to **CAD** does **not** change your agency. Switching agency does **not** open Jail for you if that agency is not a jail facility.

Always confirm **both** the mode and the agency name before you create a record.

## Switch agency

1. Open the **user menu** (your avatar, upper right).
2. Use the **Agency** selector and choose the agency you need.
3. Thin Line takes you to **Dashboard** home and reloads your session with the permissions for the agency you chose.
4. Confirm the agency name in the header, then open Search, Add, Accept, Accounting, or the live CAD board.

![Agency dropdown open in the user menu, listing two agencies available to the user](../.gitbook/assets/gs-agency-switcher-open.png)

Your administrator and Thin Line implementation team decide which agencies your user can open. Seeing another agency’s records or master records without switching is set up by Thin Line Support — see [Agency settings](../admin/agency-settings.md).

## Which agency for which task

| Task | Agency you usually need |
|------|-------------------------|
| Add / search LE incident, citation, warrant, evidence | Arresting / records **PD** (or the LE agency that owns the record) |
| Court violation, plea, payment, deposit | **Court** agency |
| Accounting dashboard / deposits | **Court** agency with accounting |
| Accept into Custody / housing / meds | **Jail facility** agency |
| Create Incident from a CAD call | Agency that has a **unit on the call** |
| Dashboard Tasks | Filter by agency when you have more than one — see [Dashboard](dashboard.md#tasks-across-modules-and-agencies). In version 6.6.7, Tasks opens on your active agency; see [Tasks in version 6.6.7](dashboard.md#tasks) |

## Wrong agency — common symptoms

| What you see | Likely cause | What to try |
|--------------|--------------|-------------|
| Empty Search / “no records” for a number you know | Wrong agency in header | Switch agency; search again |
| Empty CAD board or Jail Command Center | Wrong dispatch / facility agency | Switch; confirm with supervisor which agency owns the board |
| No **Accounting** / deposit tools | Not on a court agency (or missing permissions) | Switch to court agency; ask admin for permissions |
| No **Accept into Custody** | Not on jail facility agency, or booking not ready | Switch to facility; finish [intake](../jail/intake-steps.md) |
| **Create Incident** disabled on CAD | No unit from **your** target agency on the call | Assign that agency’s unit first — [Related incidents](../cad/related-incidents-and-citations.md) |
| “I see the number in a note but cannot open the record” | Record owned by another agency; no access or wrong header | Switch agency; if still blocked, ask admin whether sharing is enabled |

If you already **created** a record under the wrong agency, do **not** create a duplicate under the correct one without supervisor policy. Escalate — Support or your admin may need to correct ownership.

## Opening or linking another agency’s record

- **CAD → Link Existing** — choose agency + incident/citation number ([Related incidents and citations](../cad/related-incidents-and-citations.md)).
- **Module Search** — only returns what your current agency context (and sharing rules) allow.
- **Deep links / Tasks** — opening a task may land you in the owning module; still confirm the header agency matches the record.
- **Masters** — treated as that agency’s indexes unless Support configured sharing ([Master records](master-records/README.md)). Prefer search-before-add in the agency you are working.

## Workflows that cross agencies or modules

| Workflow | Why agency matters |
|---------|-------------------|
| [CAD call to incident](journeys/cad-call-to-incident.md) | Units and Create Incident are per agency on the call |
| [Arrest to jail booking](journeys/arrest-to-jail-booking.md) | PD incident vs jail **facility** agency for Accept |
| [Court warrant to LE service](journeys/court-warrant-to-le-service.md) | Court issues; LE serves in WAR — often two agencies |
| [Citation to court](../rms/citations/citation-to-court.md) | LE issues citation; clerks work court agency |
| [Court payment to accounting](journeys/court-payment-to-accounting.md) | Court / finance on court agency |

## What Support owns

Ask Thin Line Support (via your admin) for:

- Which agencies a user may access
- Shared masters or cross-agency record visibility
- Multi-agency CAD board design
- Moving or correcting a record created under the wrong agency

Day-to-day users should **switch agency and re-search** before assuming the system is broken.

## Related

- [Navigating Thin Line](application-shell.md)
- [Dashboard](dashboard.md)
- [Related incidents, citations, and multi-agency calls](../cad/related-incidents-and-citations.md)
- [Troubleshooting — Wrong agency or empty lists](../support/troubleshooting.md#wrong-agency-or-empty-lists)
- [Common workflows](journeys/README.md)
