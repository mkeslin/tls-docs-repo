# TLETS onboarding and agency application

Thin Line's TLETS integration is **generally available (GA)**. Agencies that want to run TCIC / NCIC (TLETS) driver license and vehicle registration inquiries from inside Thin Line work with Thin Line and Texas DPS to complete the agency application, then set up operators and devices.

This page replaces the earlier TLETS interface application stub. It describes the agency steps only. It does not include Thin Line internal implementation material.

## Before you start

- Your agency remains responsible for its ORI, its TLETS users, and its own CJIS policies.
- Designate a **Terminal Agency Coordinator (TAC)** who will manage operators and devices in Thin Line.
- Contact your Thin Line implementation contact to start the application.

## Onboarding steps

1. **Agency and DPS paperwork.** Work with Thin Line to complete the agency application for in-app TLETS queries. Your agency supplies the agency-owned information DPS requires, reviews the documents Thin Line prepares, and signs what the agency must sign. Forward the completed packet through your agency's DPS / CJIS coordinator as directed.
2. **TAC designation.** Name the TAC and make sure that person can be assigned the TLETS terminal agency coordinator role in Thin Line.
3. **Thin Line activation.** After approval and configuration, Thin Line Support turns on direct TLETS queries for the agency. Agency administrators see that setting as read-only.
4. **Operator setup.** The TAC opens **Admin → TLETS → Operators**, enters each operator's **DPS User ID**, checks **TLETS queries**, and saves. See [TAC administration](tac-admin.md).
5. **Device setup.** Each operator registers the browser they use with **Register This Device**. The TAC approves the pending device on **Admin → TLETS → Devices**. See [Direct LETS queries](direct-lets-queries.md#register-this-browser).
6. **Confirm a query.** After the device is active, the operator runs a driver or vehicle inquiry and confirms the result and **History**.

## After go-live

- The TAC continues to approve new devices and update operator access.
- Use [CAD Records → LETS Queries](../cad/records/lets-queries.md) for agency audit searches.
- Contact [Thin Line Support](../support/README.md) if direct queries are not available after activation.

## Related

- [TLETS overview](README.md)
- [TAC administration](tac-admin.md)
- [Direct LETS queries](direct-lets-queries.md)
- [Implementation](../implementation/README.md)
