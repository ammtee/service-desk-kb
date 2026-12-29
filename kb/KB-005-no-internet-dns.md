# KB-005: No internet or "some websites don't open"

| | |
|---|---|
| Applies to | Windows PCs on the office network |
| Category | Network |
| Default priority | P3, raise to P2/P1 if many users are affected |

Work up the layers and stop at the first thing that fails. `Test-NetworkHealth.ps1` does these checks in one go.

| Step | Command | Fails means |
|---|---|---|
| 1. IP address | `ipconfig /all` | 169.254.x.x = DHCP didn't answer. No IP = cable/Wi-Fi/adapter. |
| 2. Gateway | `ping <default gateway>` | Local network: cable, switch port, VLAN, Wi-Fi. |
| 3. Internet by IP | `ping 8.8.8.8` | Router, firewall or ISP. |
| 4. DNS | `nslookup www.microsoft.com` | DNS server unreachable or wrong. |
| 5. Web | open a site, or `Test-NetConnection www.microsoft.com -Port 443` | Proxy, firewall or web filter. |

## Common fixes

- `ipconfig /release` then `ipconfig /renew` for DHCP problems
- `ipconfig /flushdns` when one site resolves to an old address
- Forget and rejoin the Wi-Fi
- Check a proxy isn't set: `netsh winhttp show proxy` and Internet Options, Connections, LAN settings
- Disable and enable the adapter

## Check scope before you dig

Ask "is anyone near you having the same problem?" If yes, this is likely a major incident. Tell the team lead straight away instead of fixing PCs one by one.

## Escalate to L2 if

DHCP scope looks full (many 169.254 addresses), DNS server is down, or a whole floor or VLAN is affected.
