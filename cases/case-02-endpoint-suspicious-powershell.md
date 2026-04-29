# Case 02 - Endpoint Suspicious PowerShell

## Simulation note

This is a simulated training case created for portfolio and practice use only.

## Scenario

An endpoint telemetry alert flags an unusual PowerShell process launched from a user-writable directory. The command downloads a second-stage script and creates a scheduled task for persistence.

## Observables

- Hostname: `FIN-WKS-044`
- User account: `alex.roberts`
- Process path: `powershell.exe`
- Parent process: `winword.exe`
- File location: `C:\\Users\\alex.roberts\\AppData\\Local\\Temp\\invoice-update.ps1`
- Network destination: `203.0.113.77`

## Evidence summary

- Word started PowerShell with encoded content.
- The script downloaded a payload from a staging URL.
- A scheduled task named `UpdateServiceHost` appeared shortly after execution.
- The host made repeated outbound connections during the same session.

## Likely ATT&CK mapping

- `T1059.001` PowerShell
- `T1204` user execution
- `T1105` ingress tool transfer
- `T1053.005` scheduled task
- `T1041` exfiltration over command and control, if outbound transfer is confirmed

## Severity

Critical if the host is production-facing or if credential theft, lateral movement, or exfiltration is confirmed. Otherwise High.

## Recommended response

- Isolate the endpoint.
- Preserve the script, task definition, and relevant logs.
- Reset credentials used on the host if exposed.
- Hunt for the same script path, task name, or destination IP across the fleet.

## Analyst note

The case demonstrates a common sequence: user execution, script staging, and persistence. It is simulated end-to-end and is intended to show how evidence drives severity and containment decisions.

