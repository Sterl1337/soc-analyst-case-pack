# Sample Case 002: Suspicious PowerShell on Endpoint

## Summary

An endpoint alert showed `WINWORD.EXE` launching `powershell.exe` with encoded content shortly after a document open event.

## Key Evidence

- Unusual parent-child chain
- Encoded PowerShell argument
- No approved automation or admin task aligned with the event

## Analyst Decision

- Classified as suspicious execution behavior
- Recommended host isolation and deeper artifact review
- Escalated for incident validation
