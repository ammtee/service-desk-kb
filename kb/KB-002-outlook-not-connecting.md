# KB-002: Outlook not connecting or stuck on "Trying to connect"

| | |
|---|---|
| Applies to | Outlook for Microsoft 365 on Windows |
| Category | Email |
| Default priority | P3 |

## Quick checks (2 minutes)

1. Does Outlook on the web (outlook.office.com) work? If yes, the mailbox is fine and the problem is on the PC. If no, go to step 5.
2. Bottom of the Outlook window: "Working offline"? Send/Receive tab, click Work Offline to turn it off.
3. Is the internet fine otherwise? If not, use KB-005 first.
4. File, Account Settings: is it the right account?

## Fixes on the PC, in order

1. Close Outlook fully (check Task Manager for OUTLOOK.EXE) and open it again.
2. Clear saved credentials: Control Panel, Credential Manager, Windows Credentials, remove entries starting with `MicrosoftOffice16_Data` and `msteams`. Reopen Outlook and sign in.
3. Run the Microsoft Support and Recovery Assistant (SaRA) Outlook scenario, or `outlook.exe /safe` to rule out a bad add-in. If safe mode works, disable add-ins one by one.
4. New profile: Control Panel, Mail, Show Profiles, Add. Set "Always use this profile" to the new one. The old OST is rebuilt from the server, nothing is lost for a cloud mailbox.

## Mailbox side (step 5)

- Does the user have a licence with Exchange Online? `Get-M365UserReport.ps1` shows this.
- Is the account blocked from sign-in in Entra ID?
- Check service health in the Microsoft 365 admin centre. If Exchange has an incident, link the ticket to it and update the user.

## Escalate to L2 if

The mailbox doesn't work on the web either and the licence and account look fine.
