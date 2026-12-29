# Service desk knowledge base

Knowledge-base articles, SOPs and templates for an L1 service desk. I wrote them to practise the way ITIL 4 incident and request management works, and to have something concrete to show for the "documentation" part of service desk jobs.

They're written for a typical Windows, Active Directory and Microsoft 365 office. The fixes are standard L1 steps, and I'm testing them in my home lab as I build it. They don't come from a past employer.

## Articles

| KB | Ticket |
|---|---|
| [KB-001](kb/KB-001-account-locked-password-reset.md) | Account locked out / password reset |
| [KB-002](kb/KB-002-outlook-not-connecting.md) | Outlook stuck on "Trying to connect" |
| [KB-003](kb/KB-003-print-job-stuck.md) | Print job stuck / printer offline |
| [KB-004](kb/KB-004-vpn-not-connecting.md) | VPN won't connect |
| [KB-005](kb/KB-005-no-internet-dns.md) | No internet / some sites don't open |
| [KB-006](kb/KB-006-new-starter-setup.md) | New starter setup checklist |
| [KB-007](kb/KB-007-leaver-offboarding.md) | Leaver offboarding checklist |
| [KB-008](kb/KB-008-teams-audio-camera.md) | Teams mic, speaker or camera |

## Process

- [SOP: handling an incident at L1](sop/incident-handling.md): log, prioritise with an impact and urgency matrix, fix, escalate, keep the user updated, close
- [Ticket work notes template](templates/ticket-notes.md)
- [Escalation note template](templates/escalation-note.md): what L2 needs so they don't have to call the user again
- [Root cause analysis template](templates/root-cause-analysis.md), with a [practice example from my lab](examples/rca-home-lab-dhcp-scope.md)

## How I write an article

Every article answers the same questions in the same order: what the user sees, what to check first, the fix steps in order, when to escalate, and what to write when closing the ticket. An analyst on their first week should be able to follow it without asking anyone.

The scripts the articles mention are in my [it-support-toolkit](https://github.com/ammtee/it-support-toolkit).
