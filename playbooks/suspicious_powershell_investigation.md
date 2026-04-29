# Suspicious PowerShell Investigation

## Objective

Validate whether a PowerShell event reflects administrative work, automation, or malicious execution.

## Minimum Checks

1. Review parent-child process context.
2. Inspect the full command line for encoded or obfuscated content.
3. Check for network retrieval, script download, or hidden window execution.
4. Correlate with host, user, and recent alerts.
5. Escalate if execution aligns with persistence, credential access, or payload delivery behavior.
