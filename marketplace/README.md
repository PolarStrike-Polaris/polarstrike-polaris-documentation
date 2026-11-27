---
description: "Browse the native, built-in and custom SIEM connector kinds in the Polaris Marketplace and open a kind's catalog page."
tags: [Polaris, Marketplace, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Marketplace

The Marketplace lists every SIEM connector kind you can configure: native connectors compiled into Polaris, built-in definitions, and custom connectors your tenant defined. Each kind has a catalog page that explains what it pulls and writes back, and a **Connect** button.

In the Polaris navigation, select **Connect** > **Marketplace** (`/console/polaris/connectors/marketplace`).

<figure><picture><source srcset="../.gitbook/assets/polaris-marketplace-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-marketplace.png" alt="Marketplace with native, built-in and custom SIEM connector cards"></picture><figcaption><p>Connector kinds available in the Marketplace.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Groups | **Native** (`atlas`, `splunk`, executed by compiled modules), **Built-in** (`elastic`, `qradar`, `sentinel`, `chronicle`, `sumologic`, `generic-http`), **Custom** (your tenant's definitions) |
| Search | **Search connectors…** |
| **Build custom** | Opens **Build a custom connector** to define any HTTP or JSON alert source |
| Catalog page (`/console/polaris/connectors/catalog/<kind>`) | **What this connector does** with **Pulls alerts** and **Two-way sync**, the authentication, fetch, mapping and write-back contract, **Connect**; for custom kinds also **Edit definition** and **Delete** |

## States and badges

| Badge | Meaning |
| --- | --- |
| **Native connector** | Executed by a compiled module (`atlas`, `splunk`). |
| **Built-in** | A shipped declarative definition. |
| **Custom connector** | Defined in your tenant with the connector builder. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Browse the catalog | `polaris_connectors:read` (**Polaris Connectors Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Connect, build, edit or delete a custom definition | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Build a custom connector](build-a-custom-connector.md)
- [Connect an external SIEM](../siem-connectors/connect-a-siem.md)

## Related

- [SIEM Connectors](../siem-connectors/README.md)
- [Connect Atlas to Polaris](../siem-connectors/connect-atlas.md)
- [Entities](../entities/README.md)
