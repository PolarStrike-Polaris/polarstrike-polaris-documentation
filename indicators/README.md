---
description: "Read the Confirmed Indicators ledger: observables that true-positive investigations adjudicated malicious, with their open alert exposure."
tags: [Polaris, Indicators]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Indicators

Indicators is the SOC's learned threat picture. It lists the network and file observables that Polaris investigations concluded as `true_positive`, aggregated live from the alert store with the number of open alerts that still name them. The list is read-only and derived: there is nothing to edit here.

In the Polaris navigation, select **Operations** > **Indicators** (`/console/polaris/indicators`). The page title is **Confirmed Indicators**.

<figure><picture><source srcset="../.gitbook/assets/polaris-indicators-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-indicators.png" alt="Confirmed Indicators ledger with kind, indicator, maximum severity, confirming investigations, open matches and last seen"></picture><figcaption><p>The Confirmed signal ledger.</p></figcaption></figure>

## What the view shows

| Column | Content |
| --- | --- |
| **Kind** | The observable kind, for example IP, host, hash or URL |
| **Indicator** | The value; select it to open its [entity page](../entities/README.md) |
| **Max severity** | The highest severity among the alerts naming it |
| **Confirmed by** | The true-positive investigations that confirmed it |
| **Open matches** | Open alerts that still name it |
| **Last seen** | The latest alert naming it |

**Open Forecast sources** opens the Forecast source list (`/console/forecast/sources`) for teams that manage cross-product threat intel in Forecast. Promoting confirmed indicators into cross-product threat intel is done in Forecast, see [Working with other products](../working-with-other-products.md).

## States and badges

| Message | Meaning |
| --- | --- |
| **No indicators confirmed** | No investigation has concluded `true_positive` with an observable yet. True-positive investigations promote their malicious observables into this ledger. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View indicators | `polaris_investigations:read` (**Polaris Investigations Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Related

- [Threat Intel](../threat-intel/README.md)
- [Entities](../entities/README.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
