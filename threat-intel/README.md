---
description: "Intelligence holds the sources Polaris investigations ask about the addresses, domains, files and links they come across, and the values those sources and your analysts know as malicious."
tags: [Polaris, Intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Intelligence

**Intelligence** is where you decide what Polaris may ask beyond your own records: feeds of known malicious values, reputation services, DNS and registration records, certificates, vulnerability data and the internet. It also holds your own list of malicious values. You choose which cases may use each source, and how much its answers count.

To open it, choose **Operations** in the bar under the top bar, then **Intelligence**.

| You want to | Read |
| --- | --- |
| Know how investigations use intelligence | [How investigations use it](#how-investigations-use-it) |
| See whether your sources work | [See the sources](#see-the-sources) |
| Let investigations ask a feed or a service | [Add a source](add-a-source.md) |
| Look for a value, or remove one | [See the values](#see-the-values) |
| Add values of your own | [Add your own values](add-an-indicator.md) |

## How investigations use it

Nothing outside is asked until you add a source. After that:

- **Before a case starts**, Polaris compares what its alerts name with every value your feeds and your own list hold. A case that names a known bad value goes ahead of the others and starts with the match as evidence.
- **While a case runs**, Polaris asks your lookup services about the addresses, domains, files and links that matter to it. It asks only when the answer can tell two explanations apart.
- **When it weighs the answers**, a source counts as much as the **Reliability** you gave it. Several sources that say the same count more than one, and a verdict that rests on a single weak source stays unsure.

A lookup that was made a short while ago is not repeated: cases share the answer. Every lookup is a record of its case, with the source, the time and the answer.

{% hint style="info" %}
Intelligence holds what others say about a value. [Indicators](../indicators/README.md) holds what your own investigations confirmed. Investigations use both.
{% endhint %}

### With Forecast

When Forecast is part of your deployment, a row at the top of the page says so and counts the live indicators investigations use. Investigations then use its indicators with their scores and decay, its reports, and what it knows about actors, malware and campaigns, and may ask Forecast for an assessment. There is nothing to connect. Select **Open Forecast** to manage that intelligence. The sources on this page are used beside it.

Polaris also gives something back: when a case ends as a true positive, Forecast records a sighting of the indicators it confirmed.

## See the sources

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel.webp" alt="The Intelligence page on Sources with the Forecast row, Add source, the Sources and Values views and the list of feeds and lookup services with their status"></picture><figcaption><p>Sources</p></figcaption></figure>

1. **Forecast** shows **Part of this deployment** when it is, with the number of its live indicators. **Open Forecast** takes you there.
2. **Add source**, beside the filters, adds a feed or a service. See [Add a source](add-a-source.md).
3. **Sources** and **Values** switch between the sources and the values they hold.
4. **Kind** and **Status** keep the sources you look for. A **Feed** is read on a schedule and its values are kept here. A **Lookup** is asked when a case needs it.
5. A source opens with everything about it: what it answers, which cases use it, what it receives, and why it failed when it did.

| Status | What it means |
| --- | --- |
| **Working** | It answered the last time it was read or asked. |
| **Reading** | A feed is being read now. |
| **Nothing read yet** | A feed was added and has not been read for the first time. |
| **Failing** | The last reading or lookup failed. Open the source to read why. |
| **Off** | It is saved, but not read or asked. |

An open source offers **Read now** for a feed, **Edit**, **Turn off** or **Turn on**, and **Delete**. Deleting a feed also removes the values it brought in. What earlier cases found stays with those cases.

The page is live: a status changes as soon as a source answers or fails.

## See the values

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-local-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-local.webp" alt="The Intelligence page on Values with the search box, Import values, Add value, the Source and Type filters and the menu of a value with Remove"></picture><figcaption><p>Values</p></figcaption></figure>

1. **Import values** and **Add value**, beside the filters, add to your own list. See [Add your own values](add-an-indicator.md).
2. **Find an address, domain, link or hash** finds a value by any part of it. **Source** and **Type** keep the values of one source or one type.
3. **Counts until** is when the value stops counting. A feed's value with no end of its own counts for the days set on the feed, from when it was last seen there.
4. **Remove** appears when you select a value of your own list, and removes it after you confirm. To drop a value of a feed, turn the feed off or lower its reliability: the next reading would bring the value back.

Values are shown so that they cannot be opened by mistake, for example `evil[.]example`.

## Who can do what

| Action | Permission |
| --- | --- |
| See the sources and the values | `polaris_alerts:read` |
| Add, change, check and delete sources | `polaris_connectors:manage` |
| Add, import and remove values | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No sources yet** | Nothing was added. | Add a source. DNS, registration records and direct visits need no account. |
| A source is **Failing** | It could not be reached, refused the key or answered something else than expected. | Open it and read the reason. Correct it with **Edit**, then use **Check source**. |
| A feed shows 0 values | The file holds nothing Polaris recognizes, or everything in it has ended. | Select **Edit**, choose the **Format** instead of **Recognize it**, and use **Check source** to see what comes out. |
| **Nothing answers it yet** beside a lookup in **Settings** | No enabled source answers that lookup. | Add one that does. See [What each source answers](add-a-source.md#what-each-source-answers). |

## Next steps

- [Add a source](add-a-source.md)
- [Add your own values](add-an-indicator.md)
- [Choose how far Polaris looks](../settings/configure-the-ai-provider.md#choose-how-far-polaris-looks)
- [Working with other products](../working-with-other-products.md)
