# Phishing Response Playbook

## Purpose

Use this playbook when a user reports a suspicious message, credential prompt, or verification flow.

## Fast triage

1. Identify the sender, subject, and landing URL.
2. Check for credential submission, OAuth consent, or MFA fatigue indicators.
3. Confirm whether other users received the same lure.
4. Preserve the message header, message body, and URL artifact.

## Containment

- Reset affected credentials if compromise is likely.
- Revoke active sessions and tokens.
- Block the domain, URL, or sender pattern if confirmed malicious.
- Search for additional recipients and related messages.

## Eradication and recovery

- Remove malicious inbox rules or forwarding settings.
- Review sign-in logs for impossible travel or atypical device fingerprints.
- Confirm MFA status and re-enroll if needed.
- Validate that user access is restored cleanly.

## Escalation cues

- Successful credential capture
- OAuth consent granted to a suspicious app
- Evidence of mailbox rule abuse
- Lateral movement from the compromised account

