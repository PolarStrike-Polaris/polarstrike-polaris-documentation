---
description: "Export an investigation as a printable report in an incident-handling standard, or as OCSF or STIX 2.1 JSON for another tool."
tags: [Polaris, Investigations, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Export an investigation report

An investigation exports as a report for your incident record, laid out after the standard your team follows, or as a machine-readable file for another security tool. Every report carries the verdict, the summary, the alerts, the full timeline and every query the investigation ran, with what each one matched.

## Choose a format

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-export.webp" alt="The Export report menu of an investigation with the report standards for print or PDF and the OCSF and STIX 2.1 files"></picture><figcaption><p>The Export report menu</p></figcaption></figure>

1. **Export report**, at the top right of the investigation page, opens the menu.
2. **Report standard (print / PDF)** lists the report layouts. Choose one and the report opens in a new browser window with the print dialog. Choose **Save as PDF** there to keep a file.
3. **Machine-readable** lists the files for other tools. Choose one and the file downloads at once.

The formats:

| Format | Use it for |
| --- | --- |
| **Polaris standard** | A plain record of the investigation. |
| **NIST SP 800-61 (Incident Handling)** | An incident record laid out as detection and analysis, containment and recovery, and post-incident activity. |
| **SANS Incident Report** | A summary, timeline, technical findings, indicators and remediation, in the SANS order. |
| **ISO/IEC 27035** | Identification, assessment and decision, evidence, responses and lessons learnt. |
| **MITRE ATT&CK mapping** | A report organized around the techniques the alerts map to. |
| **VERIS (4A)** | A record organized by actor, action, asset and attribute. |
| **OCSF (JSON)** | A file in the Open Cybersecurity Schema Framework, for a SIEM or data lake. |
| **STIX 2.1 (JSON)** | A STIX bundle, for a threat intelligence platform. |

When a file downloads, the message **Exported OCSF** or **Exported STIX** confirms it.

## Who can do what

| Action | Permission |
| --- | --- |
| Export a report | `polaris_investigations:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Pop-up blocked: allow pop-ups to print the report.** | The browser blocked the report window. | Allow pop-ups for the Console's address, then choose the format again. |
| **Export failed** with a reason | Polaris could not build the report. | Read the reason, reload the page and try again. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Indicators](../indicators/README.md)
- [ATT&CK Coverage](../attack-coverage/README.md)
