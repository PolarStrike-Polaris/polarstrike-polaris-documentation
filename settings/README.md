---
description: "Polaris Settings: which model investigates, how much evidence it gathers, what it decides on its own, where indicators come from, where investigations run, how long records are kept and what Polaris knows about your site."
tags: [Polaris, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Settings

**Polaris Settings** holds every choice that shapes how Polaris investigates: the model, the evidence budget, what it may decide on its own, where threat indicators come from, where investigations run, how long records are kept, and what it knows about your site. The settings apply to your whole tenant.

To open it, choose **Settings** in the Polaris navigation.

## Find your way around

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings.webp" alt="Polaris Settings with the summary of the model and the decision thresholds, the list of sections and the Model section with its connection check and pool assignment"></picture><figcaption><p>Polaris Settings</p></figcaption></figure>

1. **Model in use**, **Investigations at once**, **Closes on its own** and **Escalates** sum up the current choice at the top of the page.
2. **Investigation budget**, like every entry in the list on the left, jumps to its section. The section you are reading is highlighted.
3. **Reachable:**, under **Model**, says the model answered, and shows its reply.
4. **Test connection** asks the model again.
5. **Polaris**, in the list under **Model**, shows the Smart LLM pool and role Polaris uses, or **Not assigned**. Select it to choose them. See [Choose the model Polaris uses](configure-the-ai-provider.md).

The sections:

| Section | What it sets | Read |
| --- | --- | --- |
| **Model** | The Smart LLM pool Polaris investigates with. | [Choose the model Polaris uses](configure-the-ai-provider.md#assign-the-model-pool) |
| **Investigation budget** | How many searches one investigation may run, and how much of each result it reads. | [Set the investigation budget](configure-the-ai-provider.md#set-the-investigation-budget) |
| **Disposition** | What Polaris closes or escalates on its own, the queue order and how many investigations run at once. | [Set what Polaris decides on its own](configure-the-ai-provider.md#set-what-polaris-decides-on-its-own) |
| **Threat intelligence** | Who manages the threat indicators investigations check. | [Choose where indicators and investigations come from](#choose-where-indicators-and-investigations-come-from) |
| **Compute** | Where investigations run. | [Choose where indicators and investigations come from](#choose-where-indicators-and-investigations-come-from) |
| **Retention and polling** | How long alerts and investigations are kept, and how often connectors are asked for alerts. | [Keep records and poll connectors](#keep-records-and-poll-connectors) |
| **Site context** | What every investigation is told about your site. | [Record an environment fact](record-an-environment-fact.md#describe-your-site) |
| **Environment facts** | What is normal in your environment. | [Record an environment fact](record-an-environment-fact.md) |

The bar at the top of the page, under the navigation, counts the changes not saved yet: it reads **Every change is saved** when there is nothing to save. Select **Save changes** to keep them, or **Discard changes** to drop them.

## Choose where indicators and investigations come from

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-running-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-running.webp" alt="The Threat intelligence, Compute and Retention and polling sections of Polaris settings"></picture><figcaption><p>Threat intelligence, Compute, and Retention and polling</p></figcaption></figure>

1. **Managed by** chooses who manages the threat indicators: **Automatic: Forecast when it is there**, the default; **Forecast: feeds, scoring and decay**; or **Analysts, in Polaris**. The line under it says which one is in force. Investigations check indicators the same way in every case. See [Threat Intel](../threat-intel/README.md).
2. **Runs on** chooses where investigations reason: **The Control Plane**, or **Executor Nodes only (air-gapped)** for sites where the Control Plane may not call a model. See [Run investigations on executor Nodes](../investigation-fabric/run-on-executor-nodes.md).

## Keep records and poll connectors

The **Retention and polling** section follows **Compute**:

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
| **Save changes** cannot be selected | Nothing changed, another section is being saved, or a field is not valid. | Correct the field, or wait for the other save to finish. |
| **Not reachable:** under **Model** | The model did not answer. | See [Choose the model Polaris uses](configure-the-ai-provider.md#check-the-model). |

## Next steps

- [Choose the model Polaris uses](configure-the-ai-provider.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Investigation Fabric](../investigation-fabric/README.md)
