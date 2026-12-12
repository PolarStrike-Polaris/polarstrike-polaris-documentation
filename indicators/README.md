---
description: "Confirmed Indicators lists the addresses, domains, web addresses, files and hashes that true positive investigations found, with the open alerts that still name them."
tags: [Polaris, Indicators]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Indicators

**Confirmed Indicators** lists what your own investigations proved malicious: every IP address, domain, web address, file name, email address and file hash named by an alert whose investigation ended **True positive**. Polaris builds the list from the alerts by itself, so there is nothing to add or edit here. Use it to see whether a confirmed threat is still showing up.

To open it, choose **Operations** in the bar under the top bar, then **Indicators**.

## Read the confirmed indicators

<figure><picture><source srcset="../.gitbook/assets/polaris-indicators-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-indicators.webp" alt="The Confirmed Indicators page listing addresses, a file hash, a domain and a web address that investigations confirmed, with the investigations that confirmed them and their open alerts"></picture><figcaption><p>Confirmed Indicators</p></figcaption></figure>

1. **Search indicators** finds an indicator by its value.
2. **192.0.2.77**, like every indicator, opens its entity page, with every alert that names it and what appears alongside it. See [Entities](../entities/README.md).
3. **3 investigations**, under **Confirmed by**, counts the true positive investigations that named the indicator.
4. **1 open**, under **Open alerts**, counts the alerts naming it that are still **New** or **Triaging**. A red count means the threat is showing up again in your environment. **None** means no open alert names it.

The other columns:

| Column | What it shows |
| --- | --- |
| **Type** | What the value is, for example an IP address, a domain or a file hash. |
| **Highest severity** | The highest severity among the confirming alerts. The list opens sorted by it, highest first. |
| **Last seen** | When the latest confirming alert was raised in the SIEM. |

An indicator stays on the list as long as an alert that names it belongs to a true positive investigation. It leaves the list when that verdict changes, for example after a reviewer changes it.

{% hint style="info" %}
Confirmed indicators also help later investigations: an alert that names one moves up the queue, and its investigation starts with the match as evidence. A user or a host is never an indicator; you find those on [Entities](../entities/README.md).
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See confirmed indicators | `polaris_investigations:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No indicators confirmed** | No investigation has ended **True positive** with an address, domain, web address, file or hash in its alerts. | Nothing to do. Select **Open investigations** to see the verdicts so far. |
| A true positive investigation adds nothing to the list | The connector does not pass the alert's addresses, files or hashes to Polaris. | Check what the connector brings in. See [SIEM Connectors](../siem-connectors/README.md). |

## Next steps

- [Entities](../entities/README.md)
- [Intelligence](../threat-intel/README.md)
- [Review a verdict](../review-queue/review-a-verdict.md)
