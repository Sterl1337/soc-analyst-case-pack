# Case 01 - Phishing to Account Takeover

## Simulation note

This is a simulated training case created for portfolio and practice use only.

## Scenario

An employee receives an email that imitates a shared document notification. The link opens a branded sign-in page that captures credentials and triggers an MFA push sequence.

## Observables

- Sender domain: `shared-docs-notify.example`
- Landing domain: `login-secure-view.example`
- User account: `maria.chen@example.local`
- Source IP: `198.51.100.42`
- Timestamps: simulated within a 45-minute window

## Evidence summary

- User reported repeated MFA prompts after clicking the link.
- Sign-in logs showed a new device and an unfamiliar geography.
- Mailbox rules were created shortly after the first successful sign-in.
- A forwarding rule sent messages to an external address.

## Likely ATT&CK mapping

- `T1566` phishing
- `T1078` valid accounts
- `T1114` email collection
- `T1112` modify registry or settings equivalent, if persistence is observed through mail rules

## Severity

High. Credential exposure is plausible and mailbox abuse is confirmed.

## Recommended response

- Reset the password and revoke active sessions.
- Remove malicious inbox rules and forwarding settings.
- Search for messages sent during the compromise window.
- Notify the user and monitor for repeated access attempts.

## Analyst note

The case is intentionally realistic but fully simulated. It demonstrates how a small user-reported event can expand into identity compromise when mailbox and sign-in telemetry are correlated.

