# Practice RCA: clients getting 169.254.x.x addresses

A practice write-up of a scenario from my [Windows AD home lab](https://github.com/ammtee/windows-ad-homelab) (exercise 4: a DHCP scope that runs out of addresses). I wrote it to practise the template the way I'd write one for a real incident. It's not from a workplace, and I'll update the details with real output once I've run the exercise.

## Summary

After more test VMs are added, new clients can't get on the network. They get 169.254.x.x (APIPA) addresses. Existing clients keep working until their lease runs out.

## Timeline

| Step | Event |
|---|---|
| 1 | New Windows 11 VM shows "No internet". `ipconfig` gives 169.254.12.40 |
| 2 | `Test-NetworkHealth.ps1`: first failure at "Adapter / IP", so DHCP |
| 3 | Other VMs fine, so the network itself works |
| 4 | DHCP console: scope 192.168.50.100 to .110 shows 100% in use |
| 5 | Expand the scope to .100 to .200, client renews and gets .111 |

## Root cause (5 whys)

1. Why no network? The client had no valid IP.
2. Why? The DHCP server didn't offer one.
3. Why? The scope had no free addresses.
4. Why? The scope was built with only 11 addresses and an 8 day lease, so deleted VMs still hold addresses.
5. Why wasn't it noticed? Nothing warns when the scope is nearly full.

## Fix

Short term: expand the scope and delete leases for VMs that no longer exist.
Permanent: size the scope for the lab, cut the lease time to 1 day, and add a scheduled task that checks `Get-DhcpServerv4ScopeStatistics` and writes a warning to the event log above 80% use.

## Lesson for the service desk

Several users with 169.254 addresses at the same time is a DHCP or network problem, not a PC problem. Escalate it as one incident instead of fixing PCs one by one.
