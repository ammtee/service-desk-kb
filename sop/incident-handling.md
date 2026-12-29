# SOP: Handling an incident at L1

Based on ITIL 4 incident management. An incident is anything that stops or degrades normal service. A request ("I need access to X", "new laptop") follows the request process instead.

## 1. Log

Every contact gets a ticket, even if fixed in 2 minutes. Record:

- Who (name, department, contact number, location)
- What they see, in their words, and any error message or screenshot
- When it started and what changed
- How many people are affected

## 2. Categorise and prioritise

Priority comes from impact and urgency, not from how loud the caller is.

| | Urgency high (can't work, no workaround) | Urgency medium (workaround exists) | Urgency low |
|---|---|---|---|
| Impact high (department, site, or critical service) | P1 | P2 | P3 |
| Impact medium (small team or a VIP) | P2 | P3 | P4 |
| Impact low (one user) | P3 | P4 | P4 |

Example targets (these depend on the contract):

| Priority | Respond | Resolve |
|---|---|---|
| P1 | 15 min | 4 hours |
| P2 | 30 min | 8 hours |
| P3 | 4 hours | 3 working days |
| P4 | 1 working day | 5 working days |

## 3. Investigate and fix

1. Search the KB and recent tickets for the same symptom.
2. Follow the KB article. Write each step and its result in the ticket as you go.
3. Use remote support only with the user's permission, and tell them when you're connected and disconnected.

## 4. Escalate (when, and how)

Escalate when the fix needs access L1 doesn't have, the KB steps are done and it still fails, or the SLA will be missed. Use `templates/escalation-note.md`. A good escalation means L2 doesn't have to call the user again to ask the same questions.

P1 or "many users affected": tell the team lead immediately, don't wait to finish troubleshooting.

## 5. Keep the user informed

Update the user at least as often as the response target for the priority, even if the update is "still with the network team, next update at 2 pm".

## 6. Resolve and close

- Confirm with the user that it works. Don't close on "should be fine now".
- Resolution notes: cause, what fixed it, and how the user confirmed.
- If it's the third time this month, flag it for problem management (`templates/root-cause-analysis.md`).
- If there was no KB article, write one.
