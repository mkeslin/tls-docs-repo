# Journey: Court payment to accounting

![In-person citation payment Review & Pay step with payment summary](../../.gitbook/assets/court-in-person-payment-review-and-pay.png)

From a payment on a court case at the window or online through acceptance, deposit, and optional collections.

## When to use this journey

- Training clerks and cashiers with finance staff
- Go-live rehearsal for Court + Accounting (+ Collections when used)

## Path overview

```mermaid
flowchart LR
  A[Court case] --> B[Window or online payment]
  B --> C[Pending acceptance]
  C --> D[Accept payment]
  D --> E[Create and Post deposit plus allocation]
  E --> F[Payout / reconcile]
  A --> G{Referred?}
  G -->|Yes| H[Collections remittance]
  H --> I[Disbursement batch]
```

## Steps

### 1. Open the case

1. Work in [Court](../../court/README.md) — search or open from a [work queue](../../court/work-queues.md).
2. Confirm the defendant, balance, and payable state ([Case lifecycle](../../court/case-lifecycle.md)).

### 2. Take the payment

1. Confirm the header agency is the **court** agency.
2. Take the payment through your agency’s **in-person** (window) or **online** citation payment flow, when those are enabled. See [Court — Payments](../../court/payments.md).
3. The payment is **pending acceptance** until it is accepted.

A successful card payment is not the same as court acceptance.

### 3. Accept payment

1. Open the payment acceptance work queue (**Payment - Accept New** / **Batch Accept Payments**).
2. Review and accept.
3. Provide the **final receipt** after acceptance.

See [From Court payments](../../accounting/from-court-payments.md).

### 4. Payment plans (when not paying in full)

1. Set up the plan on the case ([Payment plans](../../court/payment-plans.md)).
2. Finance may inquire in [Accounting — Payment Plans](../../accounting/accounts-fees-and-plans.md).

### 5. Accounting close-out (finance)

![Accounting Dashboard Processing tab showing deposit and revenue allocation drafts ready to post](../../.gitbook/assets/accounting-dashboard-processing.png)

1. Open [Accounting](../../accounting/README.md) (court agency + access).
2. **Create & Post Batches** from the [dashboard](../../accounting/dashboard.md) or [Deposit batches](../../accounting/deposit-batches.md). That posts the deposit and its matching [revenue allocation](../../accounting/revenue-allocation.md) together. If allocation fails, the deposit is rolled back too.
3. For online card payments, use [Payment Ledger / Payouts](../../accounting/online-payments-and-payouts.md) and [Reconciliation](../../accounting/reconciliation-and-disputes.md).

Cashiers stop at taking and accepting the payment. Create & Post is finance work.

### 6. Collections (when referred)

1. [Refer](../../collections/refer-and-recall.md) from Court when eligible.
2. Confirm [Referred accounts](../../collections/referred-accounts.md).
3. [Payment entry](../../collections/payment-entry.md) or [Payment import](../../collections/payment-import.md).
4. [Disbursement Report / Batches](../../collections/disbursements.md) when paying the vendor.

Do not record the same money twice, once as a court payment and again as a collections remittance.

## Common failure points

| Symptom | What to check |
|---------|----------------|
| “Paid” but no receipt | Acceptance still pending |
| Create & Post shows no pending payment | Payment not accepted yet; wrong agency or date |
| Card payout missing | Check [Online payments and payouts](../../accounting/online-payments-and-payouts.md) |
| Collections ≠ Court | Referral status; remittance vs window payment |
| DPS/OCA blocked | Agency identifiers not configured ([Import/Export](../../import-export/README.md)) |

## Related

- [Court finance workshop](../../training/court-finance-workshop.md)
- [Law enforcement: stop to report](law-enforcement-stop-to-report.md)
- [Accounting](../../accounting/README.md) · [Collections](../../collections/README.md) · [Import/Export](../../import-export/README.md)
