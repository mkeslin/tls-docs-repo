# Reconciliation and disputes

Verify Thin Line settlement data against the card processor, and track chargebacks.

## Payment Reconciliation

![Payment Reconciliation Runs showing Verify Only mode and scheduled verification results](../.gitbook/assets/accounting-payment-reconciliation.png)

1. Open **Accounting** → **Payment Reconciliation**.
2. Review verify runs (daily job and/or **Run Now**).
3. Set lookback days as needed.
4. Check the **Run Mode**. **Payment Reconciliation** defaults to **VERIFY ONLY**, which is preferred for routine checks.

**Run Mode** offers **VERIFY ONLY** and **VERIFY & HEAL**. **VERIFY & HEAL** can modify settlement/ledger data to correct mismatches — use only with finance lead approval and a clear reason.

## Payout Reconciliation

![Payout Reconciliation Runs showing Verify & Heal mode, filters, and scheduled results](../.gitbook/assets/accounting-payout-reconciliation.png)

1. Open **Accounting** → **Payout Reconciliation**.
2. Run or review verifies against payout / settlement batches.
3. Check the **Run Mode**. **Payout Reconciliation** defaults to **VERIFY & HEAL**; switch to **VERIFY ONLY** if you want to check without correcting mismatches.
4. Use the same caution with **VERIFY & HEAL** — it may create or update batches.

## Charge Disputes

![Charge Disputes page with the Sync Charge Disputes from Stripe panel and dispute columns](../.gitbook/assets/accounting-charge-disputes.png)

1. Open **Accounting** → **Charge Disputes**.
2. Search synced chargeback / dispute rows.
3. Act on open disputes in the **Stripe Dashboard** (Thin Line syncs status; dispute response is not completed only inside RMS).
4. Use **Sync Now** with a lookback if a dispute is missing after it appeared in Stripe.

Expand a row when you need dispute details for Thin Line Support.

## Tips

- Reconcile on a fixed cadence so heal is rare.
- Escalate persistent mismatches to Thin Line with dates, payout ids, and whether **VERIFY & HEAL** was used.

## Related

- [Online payments and payouts](online-payments-and-payouts.md)
- [Support](../support/README.md)
