---
description: "Build a custom Polaris connector for any SIEM with an HTTP and JSON alert API: how to reach it, how to sign in, and which of its fields become the alert's title, rule, severity and entities."
tags: [Polaris, Marketplace, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Build a custom connector

When the Marketplace has no connector for your SIEM, or a connector does not map the fields you need, build your own. You describe how to ask the SIEM for alerts and which of its fields fill the alert in Polaris; no code is needed. The connector then appears in the Marketplace as **Custom**, and you connect it like any other.

A custom connector only fetches alerts: it does not write decisions back to the SIEM.

## Before you begin

- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).
- The SIEM's API documentation: the request that lists alerts, how it signs in, and what one alert looks like in its answer.

## Describe the source

On the **Marketplace**, select **Build custom**, then fill in the sheet from the top.

<figure><picture><source srcset="../.gitbook/assets/polaris-builder-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-builder.webp" alt="The Build a custom connector sheet with the Identity, Authentication and Fetch sections"></picture><figcaption><p>Build a custom connector</p></figcaption></figure>

1. **Kind (slug)** is the connector's short name in lower case, for example example-siem. Connectors set up from it refer to it by this name. A custom connector with the same short name as a **Built-in template** replaces that template in your tenant, so you can adjust a template this way. It cannot reuse the name of a native connector.
2. **Display name** is the name shown on the Marketplace card. **Vendor** and **Description** add the maker and a line of text to the card.
3. **Scheme** is how Polaris signs in: **Bearer token**, **API key header**, **Basic (secret = password)** or **None**. With **API key header**, also give the **Header name** and any **Value prefix** the SIEM expects before the key. The credential itself is chosen later, when you connect.
4. **Method** and **Path** form the request that lists alerts, for example GET on the path /alerts. The path may carry the time tokens `{earliest_iso}`, `{now_iso}` and `{earliest_epoch}`, which Polaris replaces with the start of the time window and the current time.
5. **Records path** is where the list of alerts sits in the answer, written with dots between the levels. Leave it empty when the answer is the list itself. **Record root** unwraps each alert when the SIEM nests it one level down.
6. **Time field** is the alert's time, and **Time format** how it is written: **ISO 8601**, **Epoch seconds** or **Epoch milliseconds**. Polaris uses it to continue where the last poll stopped.

**Query params** adds request parameters, one per line in the form name=value. Values may use the time tokens.

## Map the fields

<figure><picture><source srcset="../.gitbook/assets/polaris-builder-mapping-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-builder-mapping.webp" alt="The Field mapping section of the Build a custom connector sheet with the id, title and rule fields, the severity strategy and the entities"></picture><figcaption><p>Map the SIEM's fields</p></figcaption></figure>

1. **External id field** is the field that names each alert uniquely. Polaris uses it to bring each alert in only once. It is required.
2. **Title field**, **Rule name field**, **Description field** and **MITRE field** fill the alert's title, rule, description and ATT&CK techniques. Without a rule name, the alert's **Rule** reads **Not reported** and noisy rules cannot be found on the Overview.

   A field name can step into the alert: `detection.ruleName` reads `ruleName` inside `detection`, and inside a list it reads the first item that has it. A name that holds dots itself, such as Elastic's `kibana.alert.rule.name`, is read as one name. For **MITRE field**, give the field that holds the techniques: Polaris finds every technique id in it, such as T1059.001, whether it is a text, a list or a list of objects, and leaves out anything that is not one.
3. **Severity strategy** turns the SIEM's severity into a score from 0 to 100: **Label-to-score map** for words such as high or low, one label:score pair per line; **Number with a scale** for a number, multiplied by **Scale ×**, for example 10 for a scale of 0 to 10; or **Always the default score** for the same score on every alert. **Default score** applies when the field is missing.
4. **Entities** lists the fields that name a user, host, IP address, hash, web address or process. For each, give the field, choose its kind and, if you like, a role such as source. Select **Add entity** for another row. Entities fill the [Entities](../entities/README.md) page and let Polaris link related alerts.

When the definition is complete, select **Save connector** at the bottom of the sheet. The message **Custom connector saved** confirms it.

**More actions**, **Validate** asks the Control Plane to check the definition without saving it. It answers **Definition is valid.** or lists what to fix under **Fix these:**.

## Connect it

The new connector appears on the **Marketplace** under **Built here**, with the **Custom** badge. Open it and select **Connect**, then fill in the connection as for any SIEM. See [Connect an external SIEM](../siem-connectors/connect-a-siem.md#fill-in-the-connection).

On a custom connector's page, **Edit definition** opens the sheet again and **Delete** removes the definition after you confirm. Polaris does not check whether a connector still uses it: a connector set up from a deleted definition can no longer poll, unless it replaced a built-in template, which then applies again. Delete or change those connectors first.

## Who can do what

| Action | Permission |
| --- | --- |
| Build, edit, validate and delete a custom connector | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Save connector** cannot be selected and names a field | **Kind (slug)**, **Display name**, **Path** or **External id field** is empty or not valid, or **Default score** is out of range. | Fill in the field the message names. |
| **Fix these:** after **Validate** | The definition breaks a rule, for example its short name belongs to a native connector. | Correct each item in the list, then validate again. |
| **Save failed** with a reason | The Control Plane refused the definition. | Read the reason, correct the field and save again. |
| Alerts arrive with no title or severity | The field names do not match the SIEM's answer. | Compare the fields with one alert from the SIEM's API, correct them with **Edit definition**, then poll again. |

## Next steps

- [Connect an external SIEM](../siem-connectors/connect-a-siem.md)
- [Marketplace](README.md)
- [Entities](../entities/README.md)
