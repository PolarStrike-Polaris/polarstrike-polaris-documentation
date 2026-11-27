---
description: "Export an investigation as a printable report in an incident-handling standard, or as OCSF or STIX 2.1 JSON."
tags: [Polaris, Investigations, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Export an investigation report

An investigation exports as a report for an incident record or as machine-readable JSON for another tool.

## Before you begin

- `polaris_investigations:read`: [Permissions](../reference/permissions.md).
- A concluded or reviewed investigation: [Review an AI verdict](../review-queue/review-a-verdict.md).

## Export

1. Open the investigation from **Operations** > **Investigations**.
2. Select **Export report**.
3. Choose the format:

| Group | Format |
| --- | --- |
| **Report standard (print / PDF)** | **Polaris standard**, **NIST SP 800-61 (Incident Handling)**, **SANS Incident Report**, **ISO/IEC 27035**, **MITRE ATT&CK mapping**, **VERIS (4A)** |
| **Machine-readable** | **OCSF (JSON)**, **STIX 2.1 (JSON)** |

4. For a report standard, the browser opens a print view; save it as PDF. For JSON, the file downloads and the Console shows the exported format.

The report includes the verdict, confidence, severity assessment, model, timeline, entities, techniques observed, the Detection Rules that fired, the evidence and the StrikeQL or SIEM queries executed, recommended actions and the covered alerts.

{% hint style="success" %}
The print view opens, or the Console confirms the JSON export.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Pop-up blocked: allow pop-ups to print the report.** | The browser blocked the print window. | Allow pop-ups for the Console origin. |
| **Export failed** | The export could not be built. | Read the code shown with the message and retry. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Indicators](../indicators/README.md)
- [ATT&CK Coverage](../attack-coverage/README.md)
