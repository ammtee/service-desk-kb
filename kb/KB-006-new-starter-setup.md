# KB-006: New starter setup checklist

Request type, not an incident. Raise one request per person, linked to the HR ticket.

## Before day one

- [ ] HR request has name, department, job title, manager, start date and location
- [ ] AD account created in the department OU (`New-ADUsersFromCsv.ps1`), change password at first logon
- [ ] Added to department groups and shared mailbox/drive groups the manager approved (approval attached)
- [ ] Microsoft 365 licence assigned, mailbox appears in the address book
- [ ] Laptop imaged or enrolled in Intune, compliant, named to the naming standard
- [ ] Asset register updated: serial, model, assigned user, date (`Get-PCInventory.ps1`)
- [ ] Phone/extension and printer access if needed

## Day one (30 minutes with the user)

- [ ] First sign-in, set their own password
- [ ] MFA registered on their phone (Microsoft Authenticator)
- [ ] Outlook, Teams and OneDrive open and signed in
- [ ] Shared drives and printers working
- [ ] Show them how to raise a ticket and the service desk number
- [ ] User signs the equipment handover form

## Close the request with

What was set up, the laptop serial number, and the groups added.
