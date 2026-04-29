# Suspicious Login Playbook

## Purpose

Use this playbook when an account shows unusual geography, device, or access timing.

## Fast triage

1. Compare the source IP, device, and user agent to prior sessions.
2. Check whether MFA was satisfied, bypassed, or repeatedly challenged.
3. Review recent password resets, recovery events, and token grants.
4. Determine whether access touched sensitive systems or data.

## Containment

- Disable the account if compromise is credible.
- Revoke refresh tokens and sessions.
- Reset the password and confirm MFA enrollment.
- Block the source if activity is clearly hostile.

## Recovery

- Confirm the user regains access from a trusted device.
- Review mailbox rules, file sharing, and permission changes.
- Validate that no unauthorized application consent exists.

