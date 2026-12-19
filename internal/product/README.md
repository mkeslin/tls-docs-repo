# Product

Internal product documentation: module ownership, roadmap notes, and decision records that are not customer-facing.

## Purpose

Give staff a single place for product intent and boundaries.

## Work items, plans, and design

Canonical product backlog, implementation plans, and design documents live under **[Backlog & design](../backlog/README.md)**:

- [Prioritized backlog](../backlog/prioritized.md) — stable **`BL-###`** IDs across CAD, Jail, Court, Accounting, RMS, and other modules
- [Plans](../backlog/plans/README.md) — implementation plans
- [Design documents](../backlog/design/README.md) — longer-lived design / ADR-style docs
- [How we capture work](../backlog/how-we-capture-work.md) — CSV dumps and agent workflow

## Product decisions

Big-picture summaries of the product decisions recorded in the product repo's DECISIONS.md files:

- [Product decisions overview](decisions/README.md) — what these pages cover and where decisions are recorded
- [Court decisions](decisions/court.md) — Court V1.5 in 6.7.0: failure to appear, notices and forms, warrants, new cases, clerk and judge work, reporting
- [Criminal trespass decisions](decisions/criminal-trespass.md) — notice lifecycle, serving, copies and prints, wording, mobile
- [Citations, reports, and platform decisions](decisions/platform.md) — probable cause, report engine, CAD, accounting, TLETS roles, catalog and mapping rules, demo data

Court V2 decisions: [Court V2 decisions log](../court/v2/decisions-log.md).

## Contents (module ownership)

<mark style="color:red;">**TODO:**</mark>

- Module / capability index for Thin Line Platform (RMS, CAD, court, jail, mobile, admin)
- What is documented in the `ThinLineSoftware` monorepo vs. this docs repo (beyond backlog)

<mark style="color:red;">**Decision needed:**</mark> Boundary between this folder and technical docs in the application monorepo (`AGENTS.md`, API/UI architecture docs).

## Related

- [Vision and principles](../strategy/vision-and-principles.md)
- [Technical](../technical/README.md)
- Customer product guides (external): [`../../customer/`](../../customer/README.md)
