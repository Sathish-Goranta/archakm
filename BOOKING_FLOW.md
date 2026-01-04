# Archakan – Booking Flow

## Booking States

REQUESTED
  ↓ (payment success)
CONFIRMED
  ↓ (puja completed)
COMPLETED

REQUESTED / CONFIRMED
  ↓ (cancelled)
CANCELLED

## Rules
- Slot is locked at REQUESTED
- Slot is released on CANCELLED
- CONFIRMED requires advance payment
- Admin can reassign priest before CONFIRMED
- Advance payment must create both Payment and Transaction records
- Status must not move to CONFIRMED unless Transaction is recorded
