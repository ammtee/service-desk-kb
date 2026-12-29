# KB-007: Leaver offboarding checklist

Only start on an approved HR or manager request with a leaving date.

## On the last day (or the time HR gives)

- [ ] Group memberships exported and attached to the ticket
- [ ] AD account disabled, password reset, removed from groups, moved to Disabled Users (`Disable-LeaverAccount.ps1`)
- [ ] Sign-in sessions revoked in Entra ID (Revoke sessions on the user page)
- [ ] Mailbox converted to shared, or forwarded/delegated to the manager, as HR requested
- [ ] OneDrive access given to the manager for file handover
- [ ] Removed from MFA, VPN and any app that doesn't use AD sign-in (list them in the ticket)
- [ ] Laptop, phone, badge and accessories collected; asset register updated
- [ ] Device wiped or re-imaged before reuse

## Don't

- Delete the account on the last day. Keep it disabled for the retention period (often 30 to 90 days), then delete on a separate ticket.
- Give anyone the leaver's password to "check something". Use delegation instead.
