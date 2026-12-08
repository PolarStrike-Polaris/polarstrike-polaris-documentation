---
description: "The Polaris Marketplace lists every connector you can add, native, built-in or built in your tenant, and is where you connect a SIEM or build your own connector."
tags: [Polaris, Marketplace, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Marketplace

The **Marketplace** lists every connector Polaris can use: the ones that ship with it, the built-in templates for common SIEMs, and those built in your tenant. Each card says whether it fetches alerts only or also writes decisions back, and whether you have already connected it. From here you connect a SIEM or build a connector of your own.

To open it, choose **Connect** in the bar under the top bar, then **Marketplace**, or select **Browse marketplace** on **SIEM Connectors**.

## Find a connector

<figure><picture><source srcset="../.gitbook/assets/polaris-marketplace-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-marketplace.webp" alt="The connector Marketplace with the categories, the search box, Build custom and the connector cards, one of them connected"></picture><figcaption><p>Marketplace</p></figcaption></figure>

1. **SIEM** is one of the categories that group the connectors: **PolarStrike** for the products beside Polaris, **SIEM** for the SIEM you already run, **Any source** for anything that answers over HTTP, and **Built here**, once your tenant has built a connector, for the connectors it built. **Connected** and **Not connected** above them sort the connectors by whether you use them.
2. **Search connectors** finds a connector by name, vendor or description.
3. **Build custom** opens the connector builder. See [Build a custom connector](build-a-custom-connector.md).
4. **1 connected** on a card says how many connectors you set up from it.
5. **Open** on a card opens the connector's page, where you connect it. See [Connect an external SIEM](../siem-connectors/connect-a-siem.md).

Each card says **Two-way** when Polaris writes decisions back to the SIEM, or **Reads alerts** when it only fetches them, and how the connector is made:

| Badge | Meaning |
| --- | --- |
| **Native** | Ships with Polaris and runs its own code: **PolarStrike Atlas** and **Splunk Enterprise Security**. |
| **Built-in** | A template that ships with Polaris for a common SIEM. |
| **Custom** | Built in your tenant with **Build custom**. |

**Browse and filter** narrows the cards by **Kind**, **Direction** and **Vendor**.

## Who can do what

| Action | Permission |
| --- | --- |
| Browse the Marketplace | `polaris_connectors:read` |
| Connect a SIEM or build a custom connector | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No packaged connector** | This release carries no connector. | Select **Build custom** to build one for any HTTP source. |
| No card matches your search | Nothing matches the search or the filters. | Select **Clear search and filters**. |
| **Connect** cannot be selected | Your role lacks `polaris_connectors:manage`. | Ask an administrator. |

## Next steps

- [Connect Atlas to Polaris](../siem-connectors/connect-atlas.md)
- [Connect an external SIEM](../siem-connectors/connect-a-siem.md)
- [Build a custom connector](build-a-custom-connector.md)
