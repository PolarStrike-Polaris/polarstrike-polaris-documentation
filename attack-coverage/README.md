---
description: "ATT&CK Coverage lists the MITRE ATT&CK techniques your alerts map to, how often each fires and how many of those alerts investigations confirmed."
tags: [Polaris, ATT&CK Coverage]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# ATT&CK Coverage

**ATT&CK Coverage** lists the MITRE ATT&CK techniques that your alerts name, with how many alerts each technique raised and how many of them were confirmed true positives. Use it to see which adversary behaviour shows up in your environment, and which of it was real.

To open it, choose **Operations** in the bar under the top bar, then **ATT&CK Coverage**.

## Read the coverage

<figure><picture><source srcset="../.gitbook/assets/polaris-attack-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-attack.webp" alt="The ATT&CK Coverage page listing techniques by number and name, with their confirmed alerts, alert count, maximum severity and last sighting"></picture><figcaption><p>ATT&CK Coverage</p></figcaption></figure>

1. **Search techniques** finds a technique by its number or its name, for example T1059 or PowerShell.
2. **Confirmed** keeps techniques by their count of confirmed alerts, for example **None** for those never confirmed.
3. **Last seen** keeps the techniques whose latest alert arrived during the period you choose.
4. **T1059.001**, like every technique number, opens the technique's description on the MITRE ATT&CK website, in a new tab.
5. **1 confirmed** counts the alerts with this technique whose investigation ended **True positive**. **None** means none was confirmed so far.

**Name** gives the technique's name in ATT&CK, for example **Command and Scripting Interpreter: PowerShell**. **Alerts** counts every alert that names the technique, **Highest severity** gives the highest severity among them, and **Last seen** when the latest one arrived. The list opens with the most confirmed techniques first and holds up to 500 techniques.

A technique appears only when the connector passes the alert's ATT&CK techniques to Polaris. A technique your alerts never name is not listed, even if your Detection Rules could detect it.

## Who can do what

| Action | Permission |
| --- | --- |
| See ATT&CK coverage | `polaris_alerts:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No techniques yet** | No alert names an ATT&CK technique. | Check that your connector maps the techniques. Select **Open connectors**, or see [Build a custom connector](../marketplace/build-a-custom-connector.md). |

## Next steps

- [SIEM Alerts](../siem-alerts/README.md)
- [Indicators](../indicators/README.md)
- [Export an investigation report](../investigations/export-a-report.md)
