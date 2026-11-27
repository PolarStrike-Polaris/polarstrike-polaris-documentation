---
description: "Understand SIEM Connectors: the configured alert sources Polaris polls, their health and poll history, and how triage decisions return to the SIEM."
tags: [Polaris, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# SIEM Connectors

A SIEM connector brings alerts from one SIEM into Polaris and returns triage decisions to it. Polaris polls each enabled connector on its interval, checkpoints where it stopped, records every poll, and health-checks the source. Paused connectors stop polling and writing back.

In the Polaris navigation, select **Connect** > **SIEM Connectors** (`/console/polaris/connectors`).

<figure><picture><source srcset="../.gitbook/assets/polaris-siem-connectors-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-siem-connectors.png" alt="SIEM Connectors list with the Atlas connector, its kind, state, health and alerts fetched"></picture><figcaption><p>The Atlas connector configured on the local stack.</p></figcaption></figure>

## Connector kinds

| Kind | Display name | Authentication | Notes |
| --- | --- | --- | --- |
| `atlas` | PolarStrike Atlas | Bearer API key | Polls `/atlas/v1/alerts` on the Control Plane; writes status back |
| `splunk` | Splunk Enterprise Security | Bearer (Splunk token) | Pulls ES notable events; default search `` search `notable` \| fields * `` |
| `elastic` | Elastic Security | `Authorization: ApiKey` header | Pulls detection-engine signals; sets signal status back |
| `qradar` | IBM QRadar | `SEC` header | Pulls offenses; closes or annotates them on triage |
| `sentinel` | Microsoft Sentinel | Bearer | Pulls incidents from the Sentinel management API |
| `chronicle` | Google Chronicle | Bearer (OAuth) | Starting template: set the regional base URL |
| `sumologic` | Sumo Logic Cloud SIEM | Basic (access id and key) | Starting template: set the API endpoint |
| `generic-http` | Generic HTTP / JSON SIEM | Bearer | Template to clone in the connector builder |

Tenant-defined kinds appear as **Custom** in the [Marketplace](../marketplace/README.md).

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Connector**, **Kind**, **State**, **Health**, **Alerts fetched** |
| First-run guide | **Choose source**, **Authorize**, **Verify intake**, with **Browse marketplace** |
| Connector drawer | **Test connection**, **Poll now**, **Edit**, **Pause**, **Resume**, **Delete**; sections **Health** (**Status**, **Last poll**, **Alerts fetched (total)**, **Last error**), **Configuration** (**Endpoint**, **Poll interval**, **Verify TLS**, **Private-network target**, **Credentials**), **Fetch cursor**, **Poll history** (**When**, **Status**, **New alerts**, **Detail**), **Lifecycle** |

## States and badges

| State | Meaning |
| --- | --- |
| Enabled | Polls on its interval and writes triage status back. |
| Paused | Stops polling and writing back until **Resume**. |
| **Connection OK** / **Connection failed** | Result of **Test connection** against the connector's probe request. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View connectors | `polaris_connectors:read` (**Polaris Connectors Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create, edit, test, poll, pause, resume, delete | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Connect Atlas to Polaris](connect-atlas.md)
- [Connect an external SIEM](connect-a-siem.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | 400 | **Credentials** is not a `secret:` reference. | Store the token in Secrets and enter its reference. |
| `CONNECTOR_KIND_UNSUPPORTED` | 400 | The kind is not compiled, built in or defined as a custom connector. | Choose a kind from the Marketplace. |
| `CONNECTOR_URL_SCHEME_INVALID` | 400 | The base URL does not use `http` or `https`. | Correct the URL. |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | 400 | The base URL is private or loopback and private targets are not allowed. | Turn on **Allow private-network target** for a trusted on-network SIEM. |
| `VALIDATION_001` | 400 | `kind`, `name` or `config.base_url` is missing or invalid. | Fill in the field. |

## Related

- [Marketplace](../marketplace/README.md)
- [SIEM Alerts](../siem-alerts/README.md)
- [Working with other products](../working-with-other-products.md)
