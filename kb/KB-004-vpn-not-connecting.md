# KB-004: VPN won't connect

| | |
|---|---|
| Applies to | Remote users on the company VPN client |
| Category | Network / remote access |
| Default priority | P3 (P2 if the user can't work at all) |

## Ask first

- What exact error? A screenshot saves a lot of time.
- Did it work before? What changed (new Wi-Fi, password change, Windows update)?
- Is the internet itself working at home? Open any website.

## Fixes

1. Internet works but VPN doesn't: try a different network (mobile hotspot). If the hotspot works, the home or hotel network blocks the VPN ports.
2. Authentication failed: password recently changed? The VPN may use the AD password. Check the account isn't locked (KB-001). Check the MFA prompt is reaching their phone.
3. Restart the VPN client service, or the PC.
4. Check the PC's date and time are correct. Certificate checks fail if the clock is wrong.
5. Reinstall the VPN client from the software portal.

## Connected but can't reach anything

- `ipconfig` should show a VPN adapter with an internal IP.
- `nslookup <internal-server>`: if names don't resolve but IPs work, it's DNS over the VPN. Escalate.
- If the user's home network uses the same range as the office (for example both 192.168.1.0/24), routing breaks. Note it in the ticket and escalate.

## Escalate to network team (L2) if

Several users report it at once, or the error points to the VPN gateway or certificate.
