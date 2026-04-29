# MITRE ATT&CK Cheat Sheet

Use this quick reference to map simulated activity to common ATT&CK techniques.

## Initial access

- Phishing: `T1566`
- Drive-by compromise: `T1189`
- External remote services: `T1133`

## Execution

- PowerShell: `T1059.001`
- Windows Command Shell: `T1059.003`
- User execution: `T1204`

## Persistence

- Scheduled task: `T1053.005`
- Registry run keys/startup folder: `T1547.001`
- Local account: `T1136.001`

## Privilege escalation and defense evasion

- Exposed permissions: `T1068`
- System binaries and scripts: `T1218`
- Disable or modify tools: `T1562`

## Credential access

- OS credential dumping: `T1003`
- Input capture: `T1056`
- Valid accounts: `T1078`

## Discovery

- System information discovery: `T1082`
- Network service discovery: `T1046`
- Account discovery: `T1087`

## Lateral movement

- Remote services: `T1021`
- Remote desktop protocol: `T1021.001`
- SMB/Windows admin shares: `T1021.002`

## Collection and exfiltration

- Data from local system: `T1005`
- Archive collected data: `T1560`
- Exfiltration over C2 channel: `T1041`

## Example mapping hints

- Suspicious login followed by mailbox rule creation often maps to `T1078` plus `T1114`.
- PowerShell download cradle activity often maps to `T1059.001` plus `T1105`.
- A staged archive and outbound transfer often maps to `T1560` plus `T1041`.

