# Severity Rubric

Use this rubric to assign a consistent severity to simulated training cases.

## Severity levels

### Low

- Single user impact
- No evidence of credential exposure
- No confirmed data access
- Containment is informational or preventative

### Medium

- Limited operational impact
- Suspicious activity with incomplete confirmation
- Potential credential or endpoint risk
- Response requires same-day attention

### High

- Confirmed compromise or strong compromise indicators
- Multiple assets or users involved
- Sensitive systems, identities, or data may be affected
- Immediate containment and escalation are warranted

### Critical

- Active attacker behavior or rapid spread
- Confirmed data loss, exfiltration, or broad identity compromise
- Business-critical systems impacted
- Incident commander or executive escalation is required

## Scoring guide

- User impact: 0-3
- Identity risk: 0-3
- Data exposure risk: 0-3
- Spread potential: 0-3
- Business criticality: 0-3

## Suggested interpretation

- 0-4: Low
- 5-7: Medium
- 8-11: High
- 12-15: Critical

## Notes

- Always prefer evidence over assumption.
- Treat confirmed credential theft as at least High.
- Treat confirmed exfiltration, ransomware, or domain compromise as Critical.

