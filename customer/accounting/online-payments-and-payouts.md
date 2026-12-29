# Online payments and payouts

Track card/online payments (Stripe) from intent through bank payout.

## Payment Ledger

![Payment Ledger Search showing payment, processing fee, Stripe fee, platform fee, and court amount columns](../.gitbook/assets/accounting-payment-ledger.png)

1. Open **Accounting** → **Payment Ledger**.
2. Search online payments (amount, fees, transaction set, payment intent, dates).
3. Use results when researching a specific online payment or fee.

Ledger rows are typically created automatically when online payments flow through the system.

## Payout Batch

![Payout Batch Search with Sync Stripe Payouts and Sync Transfer Reversals panels](../.gitbook/assets/accounting-payout-batches.png)

1. Open **Accounting** → **Payout Batch**.
2. Search payout batches that represent Stripe payouts to the agency bank.
3. Use **Create Payout Batches** when your process requires creating from ledger activity.
4. Under **Sync Stripe Payouts**, set **Lookback Days** (1–90) and choose **Sync Payouts** when payouts did not appear or their status needs refreshing.
5. Under **Sync Transfer Reversals**, set **Lookback Days** (1–90) and choose **Sync Reversals** to check for reversals and flag affected payout batches.

Use the **ISSUES ONLY** filter to show only payout batches with problems, such as failed or canceled payouts and reversals.

## Tips

- Sync is a recovery tool — if payouts normally appear overnight, review online payout delivery with Thin Line Support when sync is constantly required.
- Pair payout research with [Reconciliation and disputes](reconciliation-and-disputes.md).

## Related

- [Deposit batches](deposit-batches.md)
- [Court — Payments](../court/payments.md)
