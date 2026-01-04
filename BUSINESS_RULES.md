# Archakan – Business Rules (MVP)

## Booking Rules
- Only one priest per booking
- One slot can be booked only once
- Offline pujas only in MVP
- Online pujas planned later
- One booking can have at most one ecommerce order
- Booking reassignment must be logged for audit

## Assignment Rules
- Auto-assignment uses:
  - Deity specialization
  - Availability
  - Rating
  - Experience
  - Location
- Admin can override any assignment
- Users can manually select priest

## Payment Rules
- Advance payment is mandatory
- Booking is confirmed only after payment
- Refunds handled manually initially

## Priest Rules
- Admin verification required
- Admin can enable/disable priests
- Performance tracked via ratings

## Reviews
- Star ratings are public
- Written feedback visible only to admin & priest
