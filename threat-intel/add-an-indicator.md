---
description: "Add one threat indicator to Polaris, or import many from text, so that investigations check every alert against them at once."
tags: [Polaris, Threat Intel]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Add a threat indicator

When your analysts manage threat indicators in Polaris, you add them here: one at a time with its details, or many at once from text. An indicator matches from the moment it is added: new and queued investigations whose alert names it move up the queue and start with the match as evidence.

## Before you begin

- **Threat intelligence** in [Settings](../settings/README.md#choose-where-indicators-and-investigations-come-from) set to **Analysts, in Polaris**, or to **Automatic** without Forecast. When Forecast manages the indicators, add them in Forecast.
- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).

## Add one indicator

On **Threat Intel**, select **Add indicator**, then fill in the sheet.

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-add.webp" alt="The Add indicator sheet with the type, value, severity, confidence, description and expiry fields and the Publish indicator button"></picture><figcaption><p>Add indicator</p></figcaption></figure>

1. **Type**: what the value is, for example **ip**, **domain**, **url**, **hash** or **email**.
2. **Value**: the indicator itself, for example 203.0.113.9 or a file hash. Polaris checks that it fits the type.
3. **Severity**: how bad a match is, from **low** to **critical**.
4. **Confidence**: how sure you are that the value is malicious, from 0 to 100. The default is 50.
5. **Description (optional)**: where the indicator came from and what it means. Investigations read it with the match.
6. **Expires (optional)**: when the indicator stops matching on its own. Leave it empty to keep it until someone revokes it.
7. **Publish indicator** saves the indicator. The message **Indicator published: it matches new and queued investigations immediately** confirms it.

## Import many indicators

On **Threat Intel**, select **Import CSV**.

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-import-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-import.webp" alt="The Import indicators sheet with three indicators typed one a line and the Import button"></picture><figcaption><p>Import indicators</p></figcaption></figure>

1. **Indicators** takes one indicator a line: the type, then the value, then if you like the severity, the confidence and a description, separated by commas. For example:

   ```text
   ip,203.0.113.9,high,80,C2 beacon
   domain,update-check.example.net,medium,60,Phishing landing page
   hash,44d88612fea8a8f36de82e1278abb02f,high,90,Known loader
   ```

2. **Import** brings the indicators in. A message says how many indicators came in, for example **Imported 3 indicator(s)**, or how many were skipped and why.

A line without a severity gets **medium**, and without a confidence gets 50. Imported indicators never expire on their own. Leave out a line of column names, and keep commas out of descriptions: everything after a comma in the description is dropped.

## Who can do what

| Action | Permission |
| --- | --- |
| Add or import indicators | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Publish indicator** cannot be selected and names a field | The value is empty, does not fit the type, or the confidence is outside 0 to 100. | Correct the field the message names. |
| **Imported 2, skipped 1:** with the line numbers | Those lines lack a value, hold a value that does not fit its type, or repeat an indicator you already have. | Correct the lines named in the message and import them again. |
| **Add failed** or **Import failed** with a reason | Polaris refused the indicators, for example because Forecast now manages them. | Read the reason. In Forecast mode, add the indicators in Forecast. |

## Next steps

- [Threat Intel](README.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [Indicators](../indicators/README.md)
