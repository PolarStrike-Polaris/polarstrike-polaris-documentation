---
description: "Open a SIEM alert in Polaris, read its details, entities, ATT&CK techniques, what matched and the source event, then investigate, close, suppress or reopen it."
tags: [Polaris, SIEM Alerts, Triage]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Triage an alert

The alert page shows one alert: what the SIEM sent, how severe it is, which users, hosts and addresses it names, and whether its status reached the SIEM. From here you open its investigation, or close, suppress or reopen it. Polaris writes every status change back to the SIEM.

To open an alert, select its title on [SIEM Alerts](README.md), or follow a link to it from an investigation or an entity.

## Read the alert and decide

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-page.webp" alt="An alert page with View investigation, Close and Suppress, the severity, the confirmed indicator banner and the Details section"></picture><figcaption><p>An alert</p></figcaption></figure>

1. **View investigation** opens the investigation Polaris runs for this alert. An alert with no investigation yet shows **Investigate** instead, which opens one and takes you to it. An alert identical to one that was just decided shows the investigation it joined.
2. **Close** closes the alert. Use it when the work on it is done.
3. **Suppress** puts the alert aside as noise. A closed or suppressed alert shows **Reopen** instead of both buttons, which sets it back to **New**.
4. The severity beside the title is the score from 0 to 100 that Polaris ranks alerts by. **Severity in the source**, in **Details**, is the SIEM's own rating.
5. **Write-back**, in **Details**, says whether the alert's last status reached the SIEM: **In sync** when it did, **Pending** while Polaris sends it, **Failed** when the SIEM refused it.
6. **Matches 1 confirmed indicator** appears in a red banner when the alert names a value that an earlier true positive investigation confirmed as malicious. Select the value to open its entity page.
7. **Rule**, in **Details**, names the rule. **Details** also gives **Open the alert**, a link to the alert in the SIEM when the SIEM sends one, when Polaris fetched the alert and when its status was last written back.

After **Close**, **Suppress** or **Reopen**, a message confirms the change, and **Write-back** shows whether it reached the SIEM.

## Look at the evidence

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-evidence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-evidence.webp" alt="The Entities, MITRE ATT&CK and Source event sections of an alert, with a host, a user and an address to open, each technique by its name and the event as JSON"></picture><figcaption><p>Entities, techniques and the source event</p></figcaption></figure>

1. **Entities** lists the hosts, users, addresses, file hashes, web addresses and processes the alert names, with the part each plays, such as the affected host or the acting user. Select one to see every alert that names it. See [Entities](../entities/README.md).
2. **MITRE ATT&CK** names each tactic and technique the SIEM mapped the alert to, for example **Command and Scripting Interpreter: PowerShell** for T1059.001. Select a technique to read it on the MITRE ATT&CK website, in a new tab.
3. **Source event** shows the alert exactly as the SIEM sent it, as JSON. Use it when you need a field Polaris does not show elsewhere.

**No extracted entities** means the alert names no user, host or other value Polaris can follow. For an Atlas alert, they come from the group, the entity or the row the Detection Rule fired on, so a rule that only counts events names none.

## See what matched

**What matched** shows what the source reported about the match. For an alert from an Atlas Detection Rule, that is the events the rule found and the records the alert keeps.

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-matched-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-matched.webp" alt="The What matched section of an Atlas alert, with the count, the window, the rule's query, Search every match and the records the alert keeps"></picture><figcaption><p>What matched</p></figcaption></figure>

1. **Matched** counts the events the Detection Rule found.
2. **Window** gives the time the rule searched, and how long it was.
3. **Records kept** says how many of those events the alert holds. **A sample** means it holds some of them, not all.
4. The rule's query, as it ran.
5. **Search every match**, beside the search, opens Discover with the query and the window, so you see every event and not only the ones kept.
6. Select a record to open it in Discover.

### What matched for other SIEMs

An alert from another SIEM shows **What matched** too, filled from what that SIEM sends with the alert.

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-matched-siem-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-matched-siem.webp" alt="The What matched section of a Google Chronicle alert, with the detection window, the rule's type, version, risk score and labels, and the events the detection joined"></picture><figcaption><p>What matched for a Google Chronicle alert</p></figcaption></figure>

1. **Window** gives the time the detection covers, and how long it was.
2. **Labels** are the ones the rule's author gave it, such as its tactic and techniques.
3. Each event the detection joined, newest first. Select one to read all of it, as Google Chronicle sent it.

Each SIEM sends something different:

| SIEM | What matched shows |
| --- | --- |
| **Splunk Enterprise Security** | The window the correlation search read, the security domain and the drill-down search, in SPL. |
| **Elastic Security** | The rule type, the rule's query in its language (KQL, Lucene, EQL or ES\|QL) and its Indexes. A threshold rule adds the count and what it grouped by. The event the rule matched is one row. |
| **Microsoft Sentinel** | The number of alerts in the incident, its first and last activity, the products that raised them, the analytic rules and the labels. |
| **IBM QRadar** | The events and flows, the offense's first and last activity, what the offense is indexed on (for example **Username: l.becker**), its magnitude, credibility and relevance, its rules, categories and log sources. |
| **Google Chronicle** | The detection window, the rule type, version and risk score, the rule's labels and the events the detection joined. |
| **Sumo Logic Cloud SIEM** | The signals of the insight, the time from the first signal to the last and the entity. |

A SIEM that sends none of these shows no **What matched**, only its **Source event**.

## Who can do what

| Action | Permission |
| --- | --- |
| Open an alert | `polaris_alerts:read` |
| Close, suppress or reopen it | `polaris_alerts:manage` |
| Investigate it | `polaris_investigations:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Write-back** shows **Failed** | The SIEM refused the status or could not be reached. | Open the connector on [SIEM Connectors](../siem-connectors/README.md), check its health and select **Test connection**. Once it works, set the alert's status again so Polaris sends it. |
| A red message after you change the status or select **Investigate** | Polaris refused it, for example because someone else changed the alert. | Read the message, reload the page and try again. |
| **The alert could not be loaded.** | The alert does not exist in the realm you are working in, or was deleted when its retention ended. | Check the realm in the top bar. See **Retention and polling** in [Settings](../settings/README.md). |

## Next steps

- [Read an investigation](../investigations/read-an-investigation.md)
- [Entities](../entities/README.md)
- [States and verdicts](../reference/states.md#alert-statuses)
