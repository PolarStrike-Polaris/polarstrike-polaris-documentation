---
description: "SIEM Connectors lists the sources Polaris brings alerts in from, with their health and poll history, and lets you test, poll, pause, edit and delete them."
tags: [Polaris, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# SIEM Connectors

A connector brings the alerts of one SIEM into Polaris and, for most SIEMs, writes your decisions back to it. Polaris asks each active connector for new alerts on its poll interval, remembers where it stopped, and records the outcome of every poll. **SIEM Connectors** lists the connectors you have, with their health.

To open it, choose **Connect** in the bar under the top bar, then **SIEM Connectors**. To add a connector, start from the [Marketplace](../marketplace/README.md).

| You want to | Read |
| --- | --- |
| See your connectors and their health | [See your connectors](#see-your-connectors) |
| Check a connector and its settings | [Open a connector](#open-a-connector) |
| See every poll and what it brought in | [Read the poll history](#read-the-poll-history) |
| Test, poll, pause, resume or delete a connector | [Test, poll, pause or delete a connector](#test-poll-pause-or-delete-a-connector) |
| Bring in Atlas alerts | [Connect Atlas to Polaris](connect-atlas.md) |
| Bring in alerts from another SIEM | [Connect an external SIEM](connect-a-siem.md) |

## See your connectors

<figure><picture><source srcset="../.gitbook/assets/polaris-connectors-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connectors.webp" alt="The SIEM Connectors page with the search box, the Kind, State and Health filters, Browse marketplace and the Atlas connector with its health and the alerts it fetched"></picture><figcaption><p>SIEM Connectors</p></figcaption></figure>

1. **Search connectors** finds a connector by name or kind.
2. **Kind** keeps the connectors of one SIEM, for example **Atlas**.
3. **State** keeps **Active** or **Paused** connectors. A paused connector neither fetches alerts nor writes decisions back.
4. **Health** keeps connectors by the outcome of their last poll, for example **Ok**.
5. **Browse marketplace** opens the [Marketplace](../marketplace/README.md), where you add a connector.
6. **PolarStrike Atlas (local Control Plane)**, like every connector name, opens the connector. See [Open a connector](#open-a-connector).

**Alerts fetched** counts every alert the connector has brought in since it was created. To poll several connectors at once, tick them and select **Poll 2 now**, where the number is how many active connectors you ticked.

## Open a connector

<figure><picture><source srcset="../.gitbook/assets/polaris-connector-drawer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connector-drawer.webp" alt="The panel of the Atlas connector with its health, its configuration, and the More actions and Edit buttons"></picture><figcaption><p>A connector</p></figcaption></figure>

1. **Health** gives the outcome and time of the last poll, whether polling is active and how many alerts the connector fetched. When the last poll failed, its error appears in red under these figures.
2. **Configuration** gives the address Polaris calls, the poll interval, whether the certificate is checked, whether a private address is allowed and whether a credential is stored. The credential itself never shows.
3. **More actions** holds the commands for the connector. See [Test, poll, pause or delete a connector](#test-poll-pause-or-delete-a-connector).
4. **Edit** opens the connector's settings, the same as when you connected it. See [Connect an external SIEM](connect-a-siem.md#fill-in-the-connection). Select **Save changes** to keep a change.

## Read the poll history

Scroll down the connector's panel to its **Poll history**.

<figure><picture><source srcset="../.gitbook/assets/polaris-connector-polls-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connector-polls.webp" alt="The Poll history of the Atlas connector with the search box, the Status and When filters and one row for each poll with its time, its status and the new alerts it brought in"></picture><figcaption><p>Poll history</p></figcaption></figure>

1. **Poll history** lists the connector's polls, newest first.
2. **Search polls** finds a poll by its outcome or its error.
3. **Status** keeps the polls with one outcome, for example only the failed ones.
4. **When** keeps the polls of a time range.
5. **When**, **Status**, **New alerts** and **Error** describe each poll, one row a poll. **None** under **Error** means the poll went through.

## Test, poll, pause or delete a connector

<figure><picture><source srcset="../.gitbook/assets/polaris-connector-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-connector-actions.webp" alt="The More actions menu of a connector with Test connection, Poll now, Pause and Delete"></picture><figcaption><p>More actions</p></figcaption></figure>

1. **Test connection** asks the SIEM a small question with the stored credential and says whether it answered, for example **Connection OK**. It brings in nothing.
2. **Poll now** fetches new alerts at once instead of waiting for the interval. A message says how many alerts came in.
3. **Pause** stops polling and write-back. A paused connector offers **Resume** in its place, which starts them again from where they stopped.
4. **Delete** removes the connector after you confirm. The alerts it already brought in stay; polling and write-back stop. It cannot be undone.

Each poll fetches up to 200 alerts. A SIEM with more waiting alerts is drained over the following polls.

## Who can do what

| Action | Permission |
| --- | --- |
| See connectors, their health and poll history | `polaris_connectors:read` |
| Edit, test, poll, pause, resume and delete connectors | `polaris_connectors:manage` |

Without `polaris_connectors:manage`, the buttons stay visible but cannot be selected; point at one to read why.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No connector** | No connector is set up yet. | Select **Browse marketplace** and connect your SIEM. |
| **Health** shows an error and the error appears under the figures | The last poll failed, for example because the SIEM refused the credential or could not be reached. | Read the error, fix the credential or the address with **Edit**, then use **Test connection**. |
| **Connection failed** after **Test connection** | The SIEM did not answer, or refused the credential. | Check **Base URL**, the credential and **Allow private-network target**, then test again. |
| **Poll failed** | The SIEM answered the poll with an error. | Read the error in **Poll history**. |
| **Could not refresh the connector list** | The Control Plane did not answer the last refresh. | Select **Retry**. The list below is the last one received. |

## Next steps

- [Connect Atlas to Polaris](connect-atlas.md)
- [Connect an external SIEM](connect-a-siem.md)
- [SIEM Alerts](../siem-alerts/README.md)
