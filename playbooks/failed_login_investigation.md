# Failed Login Investigation

## Objective

Determine whether repeated failed logins are the result of user error, password spraying, brute force, or scripted credential testing.

## Minimum Checks

1. Count failed attempts by user and source IP.
2. Compare against recent successful logins for the same account.
3. Review MFA prompts, lockouts, and device telemetry.
4. Check whether other accounts were targeted from the same source.
5. Decide whether to close as benign, contact the user, or escalate.
