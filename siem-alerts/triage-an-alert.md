---
description: "Open a SIEM alert in Polaris, read its details, entities, ATT&CK techniques and source event, then investigate, close, suppress or reopen it."
tags: [Polaris, SIEM Alerts, Triage]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Triage an alert

The alert page shows one alert: what the SIEM sent, how severe it is, which users, hosts and addresses it names, and whether its status reached the SIEM. From here you open its investigation, or close, suppress or reopen it. Polaris writes every status change back to the SIEM.

To open an alert, select its title on [SIEM Alerts](README.md), or follow a link to it from an investigation or an entity.

## Read the alert and decide

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-page.webp" alt="An alert page with View investigation, Close and Suppress, the severity and write-back figures, the confirmed indicator banner and the Details section"></picture><figcaption><p>An alert</p></figcaption></figure>

1. **View investigation** opens the investigation Polaris runs for this alert. An alert with no investigation yet shows **Investigate** instead, which opens one and takes you to it.
2. **Close** closes the alert. Use it when the work on it is done.
3. **Suppress** puts the alert aside as noise. A closed or suppressed alert shows **Reopen** instead of both buttons, which sets it back to **New**.
4. **Severity, of 100** is the score Polaris ranks alerts by. Below it, the SIEM's own rating, for example **88 in the source**.
5. **Write-back** says whether the alert's last status reached the SIEM: **In sync** when it did, **Pending** while Polaris sends it, **Failed** when the SIEM refused it.
6. **Matches 1 confirmed indicator** appears in a red banner when the alert names a value that an earlier true positive investigation confirmed as malicious. Select the value to open its entity page.
7. **Rule**, in **Details**, names the rule. **Details** also gives the source, a link to the alert in the SIEM when the SIEM sends one (**Open the alert**, or **No link**), when it occurred, when Polaris fetched it and when the status was last written back.

After **Close**, **Suppress** or **Reopen**, the message **Alert updated (source SIEM synced)** confirms the change, and **Write-back** shows the result.

## Look at the evidence

<figure><picture><source srcset="../.gitbook/assets/polaris-alert-evidence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-alert-evidence.webp" alt="The Entities, MITRE ATT&CK and Source event sections of an alert, with a host, a user and an address to open"></picture><figcaption><p>Entities, techniques and the source event</p></figcaption></figure>

1. **Entities** lists the hosts, users, addresses, file hashes, web addresses and processes the alert names, with the part each plays, such as the affected host or the acting user. Select one to see every alert that names it. See [Entities](../entities/README.md).
2. **MITRE ATT&CK** lists the techniques the SIEM mapped the alert to.
3. **Source event** shows the alert exactly as the SIEM sent it. Use it when you need a field Polaris does not show elsewhere.

**No extracted entities** means the SIEM's alert names no user, host or other value Polaris can follow. Alerts from Atlas show it today, because the Atlas connector does not pass entities.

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
| **Update failed** | Polaris refused the status change. | Read the message. Reload the page if someone else changed the alert. |
| **Couldn't open investigation** | Polaris could not open the investigation. | Read the message, then try again. |
| **The alert could not be loaded.** | The alert does not exist in the realm you are working in, or was deleted when its retention ended. | Check the realm in the top bar. See **Retention and polling** in [Settings](../settings/README.md). |

## Next steps

- [Read an investigation](../investigations/read-an-investigation.md)
- [Entities](../entities/README.md)
- [States and verdicts](../reference/states.md#alert-statuses)
