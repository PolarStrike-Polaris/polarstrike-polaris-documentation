---
description: "Read ATT&CK Coverage: technique-level alert activity and adversary behavior confirmed by investigations across the connected environment."
tags: [Polaris, MITRE ATT&CK]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# ATT&CK Coverage

ATT&CK Coverage aggregates the MITRE ATT&CK techniques mapped on your alerts. For each technique it shows how many alerts carried it and how many investigations confirmed it as true positive, so you can see which adversary behavior is active and which is confirmed.

In the Polaris navigation, select **Operations** > **ATT&CK Coverage** (`/console/polaris/mitre`).

<figure><picture><source srcset="../.gitbook/assets/polaris-attack-coverage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-attack-coverage.png" alt="ATT&CK Coverage table with techniques, confirmed counts, alert counts, maximum severity and last seen"></picture><figcaption><p>Techniques mapped on the Atlas alerts.</p></figcaption></figure>

## What the view shows

| Column | Content |
| --- | --- |
| **Technique** | The ATT&CK technique id, for example `T1110` (Brute Force) or `T1110.001` (Password Guessing) |
| **Confirmed** | Investigations that concluded `true_positive` on an alert with this technique |
| **Alerts** | Alerts that carried the technique |
| **Max severity** | The highest normalized severity among those alerts |
| **Last seen** | The latest alert with the technique |

Techniques come from each connector's MITRE field mapping. The Atlas connector reads the `mitre_techniques` of the Atlas Detection Rule that raised the alert: for example the Windows pack rules **Brute force against a single account** (`T1110.001`), **Successful logon after repeated failures** (`T1110`) and **Several accounts locked out at once** (`T1110`).

## States and badges

| Message | Meaning |
| --- | --- |
| **Coverage matrix is waiting for mapped activity** | No alert carries a mapped technique yet. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View coverage | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Related

- [SIEM Alerts](../siem-alerts/README.md)
- [Export an investigation report](../investigations/export-a-report.md)
- [Build a custom connector](../marketplace/build-a-custom-connector.md)
