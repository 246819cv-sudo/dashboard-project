# Security Specification - IT Realty Manager

## Data Invariants
1. A support Ticket must have a valid `requesterId` matching the authenticated user (unless an admin creates it).
2. A Ticket's status can only be moved to 'closed' or 'resolved' by an admin or the assigned technician.
3. Asset status can only be modified by admins or technicians.
4. Users cannot modify their own `role` in the `users` collection.
5. All IDs must be strictly validated (size and character set).

## The Dirty Dozen Payloads (Target: DENIED)

1. **Identity Spoofing**: Attempt to create a ticket with a different `requesterId`.
   ```json
   { "title": "Hack", "requesterId": "victim_uid", "status": "open", "priority": "high" }
   ```
2. **Privilege Escalation**: User tries to update their own role to 'admin'.
   ```json
   { "role": "admin" }
   ```
3. **Ghost Fields**: Adding a field not in the schema.
   ```json
   { "title": "Ghost", "priority": "high", "isHack": true }
   ```
4. **Invalid Type**: Setting `priority` to a boolean.
   ```json
   { "priority": true }
   ```
5. **State Shortcut**: Client tries to close a ticket that isn't assigned to them.
   ```json
   { "status": "closed" }
   ```
6. **Denial of Wallet**: Creating a massive string for the ticket description (e.g., > 50kb).
7. **Resource Poisoning**: Using a 1KB string as an ID.
8. **PII Leak**: Authenticated user trying to list all users' private info.
9. **Zero-Trust Bypass**: Writing without a valid email verification (if mandated).
10. **Terminal State Break**: Trying to change a closed ticket's title.
11. **Negative Stock**: Trying to set `quantity` to -100 in `warehouse_stock`.
12. **Orphaned Asset**: Creating an asset with a non-existent `warehouseId`.

## Test Scenarios
- [ ] Create User Profile: Denied if `role` is manually set by non-admin.
- [ ] Create Ticket: Denied if `requesterId` != auth.uid.
- [ ] Update Ticket: Denied if changing `requesterId` or `createdAt`.
- [ ] List Assets: Denied if not signed in.
- [ ] Delete Asset: Denied if not admin.
