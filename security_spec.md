# Security Specification — Vaibhav Portfolio Backend

## 1. Data Invariants
1. **Default-Deny Gate**: Any path not explicitly matched is denied for both read and write.
2. **Admin Identity Integrity**: Admin access requires `request.auth != null`, `request.auth.token.email_verified == true`, and either the runtime owner email or a trusted document in `/admins/{uid}`.
3. **PII Isolation**: Visitor `name`, `email`, and `projectBrief` live exclusively in `/bookings/{bookingId}` and `/contactMessages/{messageId}` — strictly readable only by admins. Public slot lookup reads PII-free `/bookingSlots/{slotKey}`.
4. **Atomic Double-Booking Prevention**: Every public booking creation must write `/bookings/{slotKey}` and `/bookingSlots/{slotKey}` together (enforced with `existsAfter` / deterministic `slotKey` doc ID).
5. **Initial State Integrity**: Public booking creates must have `status == 'pending'`. Public contact creates must have `read == false` and `archived == false`.
6. **Temporal Integrity**: `createdAt` and `updatedAt` must equal `request.time`. `createdAt` is immutable on update.
7. **Strict Keys & Sizes**: Every entity enforces `hasAll`, `hasOnly`, type guards, `.size()` bounds on every string and array, and ID regex `^[a-zA-Z0-9_\-]+$`.
8. **Published Content Boundary**: Public `get` and `list` on `/projects` and `/apps` require `resource.data.published == true`.
9. **Terminal State Protection**: Cancelled bookings cannot be overwritten by non-admins; only admins can confirm or cancel bookings.
10. **No Client Role Escalation**: Non-admins cannot create, update, or delete `/admins/{uid}` documents or set `role`.

## 2. Dirty Dozen Attack Payloads (Expected: PERMISSION_DENIED)
1. Unauthenticated read of `/contactMessages/msg1`
2. Unauthenticated list of `/bookings`
3. Public contact create with `read: true` or `archived: true`
4. Public contact create with extra shadow field `{ isAdmin: true }`
5. Public booking create with `status: 'confirmed'`
6. Public booking create without paired `/bookingSlots/{slotKey}` lock document
7. Duplicate booking create targeting an already-reserved `slotKey`
8. Spoofed admin write with matching email and `email_verified: false`
9. Non-admin update on `/projects/proj-1` attempting to publish draft
10. Malformed/oversized document ID poisoning (`150+` chars or `$` characters)
11. Unauthenticated read of unpublished `/projects/draft-1` (`published: false`)
12. Fake client-supplied timestamp (`createdAt: '2020-01-01T00:00:00Z'`) on create
