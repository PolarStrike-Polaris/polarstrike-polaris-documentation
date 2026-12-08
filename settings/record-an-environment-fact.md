---
description: "Tell Polaris what is normal in your environment, with a site description every investigation reads and environment facts the AI analyst recalls as evidence."
tags: [Polaris, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Record an environment fact

Polaris judges an alert better when it knows what is normal at your site: the scanner that sweeps the network every night, the service account that signs in everywhere, the build hosts that download scripts. Write it down once, and every investigation can use it instead of mistaking it for an attack. Polaris reads what you write as evidence, never as an instruction, so a fact can never tell it to skip a search.

| You want to | Read |
| --- | --- |
| Tell every investigation about your site | [Describe your site](#describe-your-site) |
| See the facts already recorded | [See the environment facts](#see-the-environment-facts) |
| Add a fact | [Add a fact](#add-a-fact) |

## Before you begin

- `polaris_investigations:manage` to add or delete facts, and `polaris_connectors:manage` to change the site context. See [Permissions](../reference/permissions.md).

## Describe your site

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-context-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-context.webp" alt="The Site context section of Polaris settings with the guidance box and the earlier versions"></picture><figcaption><p>Site context</p></figcaption></figure>

1. **Site context** takes what every investigation should know about your site, for example which hosts form the build pool and when sanctioned scans run. It is read at the start of every investigation.
2. **Earlier versions** lists the text saved before, with when and how it was saved. Select a row to open its menu, then **Restore** to bring that text back; it is saved as the newest version.

Select **Save changes** in the bar at the top of the page to keep your text.

## See the environment facts

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-facts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-facts.webp" alt="The Environment facts section of Polaris settings listing facts about scanners, service accounts and build hosts, with the menu of one fact open and Add fact"></picture><figcaption><p>Environment facts</p></figcaption></figure>

1. **Search facts** finds a fact by its words.
2. **Added** gives the date each fact was recorded. Each row is one fact.
3. **Delete**, in the menu that opens when you select a fact, removes the fact after you confirm. Investigations that already used it keep it in their evidence.
4. **Add fact** opens a sheet to record a new one. See [Add a fact](#add-a-fact).

The AI analyst looks facts up while it investigates, when they concern what it is looking at, and every fact it uses appears as a step on the **Reasoning timeline**.

## Add a fact

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-add-fact-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-add-fact.webp" alt="The Add environment fact sheet with the fact box and the Add fact button"></picture><figcaption><p>Add environment fact</p></figcaption></figure>

1. **Fact** takes one plain sentence: who or what, and what is normal about it. For example: svc-scan performs a sanctioned authenticated sweep every night at 02:00 UTC.
2. **Add fact** records it. The message **Fact recorded: the analyst can recall it from the next run** confirms it.

Good facts name a precise host, account, address or time, so the analyst can match them to an alert. Keep one fact a sentence; write several facts rather than one long one.

{% hint style="warning" %}
A fact makes Polaris more willing to judge matching activity benign. Record only what you have checked, and delete a fact as soon as it stops being true.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See the environment facts | `polaris_investigations:read` |
| Add or delete a fact | `polaris_investigations:manage` |
| Change the site context or restore a version | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No environment facts** | Nobody has recorded a fact yet. | Select **Add fact**. |
| **Add fact** cannot be selected | The fact box is empty, or your role lacks `polaris_investigations:manage`. | Write the fact, or ask an administrator. |
| **Couldn't add fact** with a reason | The Control Plane refused the fact. | Read the reason and try again. |

## Next steps

- [Settings](README.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [Choose the model Polaris uses](configure-the-ai-provider.md)
