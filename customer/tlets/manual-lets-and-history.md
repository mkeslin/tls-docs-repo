# Manual LETS queries and history

Some LETS inquiries are run outside the direct TLETS query form, such as a criminal history check. Dispatchers can record those inquiries on a CAD call sheet so the agency keeps an audit trail. Manual LETS logging is part of Thin Line's generally available (GA) TLETS integration. This logging is separate from running a [direct LETS query](direct-lets-queries.md).

## Log a manual LETS query

1. Open the CAD call sheet.
2. On the person card, select the **LETS Query** icon. The icon appears when LETS queries are enabled for the agency and you can modify LETS queries.
3. The **LETS Query** dialog opens. **Query Type** is **Computerized Criminal History** and cannot be changed here.
4. Confirm **Agency**.
5. Select a **Query Reason**. It is required. For example, choose **ARREST**. Saving without a reason fails.
6. Add a **Note** if needed.
7. Check **Requesting Officer**. It starts as the call's primary officer, which may not be you. Change it if the inquiry was requested by someone else.
8. Confirm **Query Date & Time**, then select **Save**.

![LETS Query dialog defaulting to Computerized Criminal History](images/call-sheet-lets-query-dialog.png)

The saved entry is attached to the person and the call. It does not send a direct TLETS inquiry.

## Search CAD Records → LETS Queries

1. Open **CAD Records → LETS Queries**. This requires CAD Records access and LETS query access.
2. Search with **Type**, **Agency**, **Person Name (last first)**, **Reason**, **Requesting Officer**, **Created By**, and **Created Date**.
3. Review the results: **Type**, **Agency**, **Person**, **DOB**, **Reason**, **Note**, **Officer**, **Date & Time**, and **Dispatcher**.

![CAD Records LETS Queries](images/cad-records-lets-queries.png)

**CAD Records → LETS Queries** is the agency audit search. It includes manual LETS queries logged on call sheets and direct queries run from TLETS. The TLETS **History** tab is the operator's own query history inside the TLETS slideout, with expandable **Query** and **Response** details. See [Direct LETS queries](direct-lets-queries.md#history-tab).

Follow CJIS and agency policy when viewing or sharing query records.

## Related

- [LETS Queries (CAD Records)](../cad/records/lets-queries.md)
- [Direct LETS queries](direct-lets-queries.md)
- [TAC administration](tac-admin.md)
- [TLETS overview](README.md)
