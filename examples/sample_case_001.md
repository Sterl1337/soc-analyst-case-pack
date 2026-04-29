# Sample Case 001: Phishing to Account Takeover Attempt

## Summary

A user reported a suspicious invoice email that linked to a credential-harvest page. No successful login was confirmed, but the message was treated as malicious.

## Key Evidence

- Theme: overdue invoice and urgent payment review
- Link host did not match sender domain
- Message language pushed urgency and credential verification

## Analyst Decision

- Classified as malicious phishing
- Recommended password reset and session review for the user
- Blocked the sending pattern and landing domain in downstream controls
