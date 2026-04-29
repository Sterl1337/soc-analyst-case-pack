# SOC Analyst Case Pack

Portfolio repository of SOC analyst templates, triage notes, lightweight playbooks, and simulated case documentation.

## Important

Everything in this repository is a simulated training artifact. Case details, hostnames, users, timestamps, indicators, and conclusions are fabricated or sanitized for safe portfolio use.

## What this project proves

- alert triage structure
- incident documentation discipline
- severity assessment
- ATT&CK mapping familiarity
- concise analyst communication

## Repository layout

```text
soc-analyst-case-pack/
  README.md
  templates/
    alert_triage_template.md
    incident_report_template.md
    phishing_analysis_template.md
    suspicious_login_template.md
    malware_triage_template.md
  playbooks/
    failed_login_investigation.md
    suspicious_powershell_investigation.md
    phishing_email_review.md
    endpoint_alert_triage.md
  severity_matrix/
    severity_rubric.md
  mitre/
    attack_mapping_cheatsheet.md
  diagrams/
    triage_workflow.mmd
  examples/
    sample_case_001.md
    sample_case_002.md
```

## How to use it

1. Start with an example case in `examples/`.
2. Capture observations in the appropriate template.
3. Apply the severity rubric to justify priority and escalation.
4. Use the playbooks to outline the investigation path and response sequence.
5. Map the activity to ATT&CK techniques with the cheat sheet.

## Portfolio guidance

- Separate facts from assumptions.
- Keep simulated content clearly labeled.
- Prefer short, evidence-based writing over long narrative summaries.
- Use the same structure repeatedly so reviewers can see consistency.

## Notes

The original supporting materials remain in the repository under parallel folders such as `cases/`, `cheat-sheets/`, and `rubric/`. The canonical recruiter-facing paths are the ones listed above.
