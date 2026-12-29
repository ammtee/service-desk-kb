# KB-001: Account locked out or password reset

| | |
|---|---|
| Applies to | Active Directory accounts, Windows sign-in, Microsoft 365 |
| Category | Access |
| Default priority | P3 (P2 if a manager or a whole team is blocked) |
| Time to fix | 5 minutes |

## Symptoms

- "Your account has been locked out" at Windows sign-in
- Outlook or Teams keeps asking for the password
- The user forgot their password or it expired

## Before you touch the account

1. Verify the caller. Use the company's identity check (employee ID plus manager name, or a call back to the number in the directory). Never reset a password for someone just because they know the username.
2. Write the verification method in the ticket.

## Fix

1. Open Active Directory Users and Computers, find the user, open the Account tab. Or run:
   ```powershell
   Get-ADUser <user> -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt, PasswordLastSet
   ```
2. If only locked: tick "Unlock account". Ask the user to sign in now while you wait on the call.
3. If they need a new password: right-click, Reset Password, tick "User must change password at next logon" and "Unlock". Or use `Reset-UserPassword.ps1` from the [it-support-toolkit](https://github.com/ammtee/it-support-toolkit).
4. Give the temporary password by phone, not email or chat.
5. Stay on the line until they've signed in and set their own password.

## If it locks again within minutes

Something is still trying the old password. Usual suspects:

- Phone or tablet with the old password in its mail app
- Mapped drive or scheduled task saved with old credentials
- Credential Manager on another PC they use

Check `LastBadPasswordAttempt` and the lockout source on the domain controller (Event ID 4740 in the Security log shows the caller computer). Remove the saved password on that device.

## Escalate to L2 if

- Event 4740 shows a source you can't identify, or lockouts come from many machines (possible password spraying)
- The account is disabled (that's an HR or manager decision, not a service desk one)

## Close the ticket with

"Caller verified by <method>. Account unlocked / password reset with change at next logon. User confirmed sign-in at <time>."
