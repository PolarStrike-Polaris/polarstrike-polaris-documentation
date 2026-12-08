---
description: "Threat Intel lists the threat indicators Polaris investigations check every alert against, managed by Forecast or by your analysts in Polaris."
tags: [Polaris, Threat Intel]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Threat Intel

Threat indicators are addresses, domains, web addresses, file hashes, email addresses and other values known to be malicious. Every investigation checks its alert against them before the AI analyst starts: an alert that names a published indicator moves up the queue, and its investigation starts with the match as evidence. **Threat Intel** lists the indicators.

The indicators are managed in one of two places, chosen under **Threat intelligence** in [Settings](../settings/README.md#choose-where-indicators-and-investigations-come-from):

- **Forecast**, with its feeds, scoring and decay. Threat Intel is then read only.
- **Analysts, in Polaris**: your team adds, imports and revokes indicators here.

To open it, choose **Operations** in the bar under the top bar, then **Threat Intel**.

{% hint style="info" %}
Threat Intel holds what others know about threats. [Indicators](../indicators/README.md) holds what your own investigations proved. Both help investigations.
{% endhint %}

## Read indicators managed by Forecast

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel.webp" alt="The Threat Intel page managed by Forecast, with the Managed by Forecast banner, Open Forecast, the search box and the Type and Status filters"></picture><figcaption><p>Threat Intel managed by Forecast</p></figcaption></figure>

1. **Managed by Forecast** says that Forecast feeds, scores and ages the indicators, so this page only shows them.
2. **Open Forecast** opens Forecast, where you manage the indicators and their sources. See the [Forecast documentation](/docs/forecast/README.md).
3. **Search indicators** finds an indicator by its value, type, source or description.
4. **Type** keeps one or more kinds of indicator, for example **ip** or **domain**.
5. **Status** keeps the indicators in force, **Active (published)**, or the **Revoked** ones.

The table gives each indicator's **Type**, **Severity**, **Confidence** from 0 to 100, **Source**, **Status**, when it **Expires** and when it was **Added**.

## Manage indicators in Polaris

When analysts manage the indicators in Polaris, the page adds what they need to do it.

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-local-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-local.webp" alt="The Threat Intel page in local mode with Import CSV, Add indicator and indicators added by analysts, with their source, expiry and the Revoke button"></picture><figcaption><p>Threat Intel managed by analysts</p></figcaption></figure>

1. **Import CSV** adds many indicators at once from text. See [Add a threat indicator](add-an-indicator.md#import-many-indicators).
2. **Add indicator** adds one indicator. See [Add a threat indicator](add-an-indicator.md#add-one-indicator).
3. **Source** says whether an indicator was added by hand or imported.
4. **Expires** is when the indicator stops matching on its own. **Never** means it stays until someone revokes it.
5. **Revoke** stops an indicator from matching new and queued investigations at once, after you confirm. The row stays on the list, marked **Revoked**, as a record.

## Who can do what

| Action | Permission |
| --- | --- |
| See threat indicators | `polaris_alerts:read` |
| Add, import and revoke indicators | `polaris_connectors:manage` |
| Choose who manages the indicators | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No indicators yet** | Forecast has not published indicators for your tenant, or no analyst has added one. | In Forecast mode, check the sources in Forecast. Otherwise, add or import indicators. |
| **Import CSV** and **Add indicator** are missing | Forecast manages the indicators. | Manage them in Forecast, or choose **Analysts, in Polaris** under **Threat intelligence** in [Settings](../settings/README.md). |
| **Revoke failed** with a reason | The indicator could not be revoked, for example because Forecast now manages the indicators. | Read the reason and reload the page. |

## Next steps

- [Add a threat indicator](add-an-indicator.md)
- [Indicators](../indicators/README.md)
- [Working with other products](../working-with-other-products.md)
