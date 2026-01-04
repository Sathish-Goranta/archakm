# Archakan – Transaction & Accounting Rules

## Definitions
- Payment: External gateway event (Razorpay)
- Transaction: Internal accounting ledger entry

## Transaction Types
- CUSTOMER_PAYMENT
- PLATFORM_COMMISSION
- PRIEST_PAYOUT
- REFUND
- ADJUSTMENT

## Rules
- Every successful payment creates a Transaction
- Transactions are immutable
- Payouts are weekly
- Refunds create negative business impact but positive ledger entry
- Reports must be derived from Transactions, not Payments
- Transactions are append-only; no updates or deletes allowed
