---
description: "Add one value to your own list in Polaris, or import many, so that every investigation recognizes it at once."
tags: [Polaris, Intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Add your own values

Your own list holds the addresses, domains, links, file hashes and email addresses your team knows to be malicious: from a warning of a partner, a report or an incident. Investigations recognize a value as soon as it is added, in new cases and in running ones.

Your own list belongs to Polaris. When Forecast is part of your deployment, add values there when other products should use them too.

## Before you begin

- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).

## Add one value

On **Intelligence**, choose **Values**, then select **Add value**.

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-add.webp" alt="The Add value sheet with the value, severity, confidence, what it is, tags and counts until fields and the Add value button"></picture><figcaption><p>Add value</p></figcaption></figure>

1. **Value**: an address, a range such as `192.0.2.0/24`, a domain, a link, a file hash or an email address. Polaris recognizes the type, also when the value is written safely, such as `evil[.]example`.
2. **Severity**: how bad a match is.
3. **Confidence**: how sure you are that the value is malicious, from 0 to 100.
4. **What it is**: where the value comes from and what it means. Polaris reads this when the value appears in a case.
5. **Tags**: words that help you find it, separated by commas.
6. **Counts until**: when the value stops counting. Leave it empty to keep it until you remove it.
7. **Add value** saves it.

A domain also matches its subdomains, and a range matches every address inside it.

## Import many values

On **Values**, select **Import values**.

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-import-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-import.webp" alt="The Import values sheet with values typed one a line, Choose a file and the Import button"></picture><figcaption><p>Import values</p></figcaption></figure>

1. Paste the values, or select **Choose a file**. A plain list has one value a line:

   ```text
   192.0.2.9
   update-check.example.net
   44d88612fea8a8f36de82e1278abb02f
   ```

   A CSV file names its columns in the first line, for example `value,severity,confidence,description`. The order does not matter.

2. **Import** brings them in. A message says how many were imported. Lines that hold nothing Polaris recognizes are listed so you can correct them and import them again.

A value you already have is updated, not added twice.

## Who can do what

| Action | Permission |
| --- | --- |
| Add, import or remove values | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Add value** cannot be selected and names a field | The value is empty or of no known type, the confidence is outside 0 to 100, or the end has passed. | Correct the field the message names. |
| Lines **were not recognized** | They hold no address, domain, link, hash or email address. | Correct the lines the sheet lists and import them again. |
| A list is too large to import | It is larger than 32 MB. | Publish it at an address and add it as a **List or feed file**. See [Add a source](add-a-source.md). |

## Next steps

- [Intelligence](README.md)
- [Add a source](add-a-source.md)
- [Indicators](../indicators/README.md)
