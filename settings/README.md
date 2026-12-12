---
description: "Polaris Settings: which model investigates, what Polaris decides alone, how far it looks, how many cases run at once, how long records are kept and what Polaris knows about your site."
tags: [Polaris, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Settings

**Polaris Settings** holds every choice that shapes how Polaris investigates: the model, what it may decide alone, how far it looks and what it may ask, how many cases run at once, how long records are kept, and what it knows about your site. The settings apply to your whole tenant.

To open it, choose **Settings** in the Polaris navigation.

## Find your way around

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings.webp" alt="Polaris Settings with the model in use, what Polaris decides alone, the list of sections and the Model section with its connection check and pool assignment"></picture><figcaption><p>Polaris Settings</p></figcaption></figure>

1. **Model in use**, **Decides alone** and **Investigations at once** sum up the current choice at the top of the page.
2. The list on the left jumps to each section. The section you are reading is highlighted.
3. **Reachable:**, under **Model**, says the model answered, with its name and how long it took.
4. **Test connection** asks the model again.
5. **Polaris**, in the list under **Model**, shows the Smart LLM pool and role Polaris uses, or **Not assigned**. Select it to choose them. See [Choose the model and what Polaris may do](configure-the-ai-provider.md).

The sections:

| Section | What it sets | Read |
| --- | --- | --- |
| **Model** | The Smart LLM pool Polaris investigates with. | [Assign the model pool](configure-the-ai-provider.md#assign-the-model-pool) |
| **Decisions** | What Polaris closes or escalates alone, for each severity. | [Set what Polaris decides on its own](configure-the-ai-provider.md#set-what-polaris-decides-on-its-own) |
| **Effort and lookups** | How far a case may dig, and what it may ask. | [Choose how far Polaris looks](configure-the-ai-provider.md#choose-how-far-polaris-looks) |
| **Queue** | Which case runs next, how many run at once and when an identical alert joins a decided case. | [Set the order and the pace](configure-the-ai-provider.md#set-the-order-and-the-pace) |
| **Compute** | Whether the Control Plane or executor Nodes call the model. | [Choose where the model is called from](configure-the-ai-provider.md#choose-where-the-model-is-called-from) |
| **Retention and polling** | How long alerts and investigations are kept, and how often connectors are asked for alerts. | [Keep records and poll connectors](#keep-records-and-poll-connectors) |
| **Site context** | What every investigation is told about your site. | [Record an environment fact](record-an-environment-fact.md#describe-your-site) |
| **Environment facts** | What is normal in your environment. | [Record an environment fact](record-an-environment-fact.md) |

Sources of intelligence are not set here. They have their own page. See [Intelligence](../threat-intel/README.md).

A bar at the top of the page counts the changes not saved yet and names their sections. Select **Save changes** to keep them all, or **Discard changes** to drop them.

## Keep records and poll connectors

In the **Retention and polling** section:

- **Alerts (days)** and **Investigations (days)** are how long Polaris keeps alerts and investigations. After that, they are deleted. The defaults are 90 and 365 days.
- **Every (seconds)** is how often a connector without its own interval is asked for new alerts, 15 seconds or more. The default is 60.

## Who can do what

| Action | Permission |
| --- | --- |
| See the settings | `polaris_alerts:read` |
| Change the settings | `polaris_connectors:manage` |
| See and add environment facts | `polaris_investigations:read`, `polaris_investigations:manage` |
| Assign the model pool | `llm:manage` |

Without the permission to change them, the fields stay visible but locked, and a line at the top of the page says why.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Save changes** cannot be selected | Nothing changed, the last save is still running, or a field is not valid. | Read the line in the section the bar names, and correct the field. |
| **Not reachable:** under **Model** | The model did not answer. | See [Check the model](configure-the-ai-provider.md#check-the-model). |

## Next steps

- [Choose the model and what Polaris may do](configure-the-ai-provider.md)
- [Intelligence](../threat-intel/README.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Investigation Fabric](../investigation-fabric/README.md)
