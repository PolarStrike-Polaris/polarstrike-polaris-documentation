---
description: "Choose the Smart LLM pool Polaris investigates with, check that the model answers, set how much evidence an investigation gathers, and set what Polaris may close or escalate on its own."
tags: [Polaris, Settings, AI]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Choose the model Polaris uses

Polaris investigates with a model from a Smart LLM pool, shared across the platform. On **Settings** you assign the pool, check that the model answers, set how much evidence one investigation may gather, and decide what Polaris may close or escalate without a person.

To open it, choose **Settings** in the Polaris navigation.

| You want to | Read |
| --- | --- |
| Pick the pool and role Polaris uses | [Assign the model pool](#assign-the-model-pool) |
| Check that the model answers | [Check the model](#check-the-model) |
| Limit how much evidence an investigation gathers | [Set the investigation budget](#set-the-investigation-budget) |
| Choose what Polaris closes or escalates on its own | [Set what Polaris decides on its own](#set-what-polaris-decides-on-its-own) |

## Before you begin

- A published Smart LLM pool with at least one model. See [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).
- `polaris_connectors:manage` to change the settings, and `llm:manage` to assign a pool. See [Permissions](../reference/permissions.md).

## Assign the model pool

Under **Model**, select the **Polaris** row of the pool assignments to open this sheet.

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-pool-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-pool.webp" alt="The Polaris pool assignment sheet with the Published pool and Published role lists and the Save assignment button"></picture><figcaption><p>Assign the pool Polaris uses</p></figcaption></figure>

1. **Published pool** is the Smart LLM pool Polaris calls, with its published version. Choose **Not assigned** to remove the assignment.
2. **Published role** is the role in that pool that answers Polaris, for example conversation.
3. **Save assignment** applies the choice. The message **Polaris pool assignment saved** confirms it. Investigations that start from then on use it.

The pool's models, keys, limits and fallbacks are set in **Smart LLM Pools**; select **Smart LLM Pools** beside the assignments to open it.

## Check the model

When **Settings** opens, Polaris asks the model a short question and shows the answer under **Model**:

- **Reachable:** with the model's name and its short reply means investigations can reason.
- **Not reachable:** with a reason means investigations cannot reason. They do not invent a verdict: each one waits in the **Review Queue** with **No AI verdict** for a person to decide or run it again.

Select **Test connection** to ask again after you change the pool. **Model in use** at the top of the page names the model that answered.

{% hint style="info" %}
When **Runs on** is **Executor Nodes only (air-gapped)**, investigations run on executor Nodes with the model set in their Node Policy, not with this pool. See [Run investigations on executor Nodes](../investigation-fabric/run-on-executor-nodes.md).
{% endhint %}

## Set the investigation budget

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-budget-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-budget.webp" alt="The Investigation budget section of Polaris settings with the searches per investigation and the bytes of each result it reads"></picture><figcaption><p>The investigation budget</p></figcaption></figure>

1. **Searches per investigation** caps the searches and lookups the AI analyst may run before it must conclude, from 1 to 1,000. The default is 50.
2. **Bytes of each result it reads** caps how much of each search result the AI analyst reads, from 2,000 to 131,072. A longer result is cut, and the cut is marked so the analyst knows.

A higher budget gives the analyst more evidence, at the cost of time and tokens. The bar at the top of the page, under the navigation, counts the changes not saved yet: select **Save changes** to keep them, or **Discard changes** to drop them.

## Set what Polaris decides on its own

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-disposition-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-disposition.webp" alt="The Disposition section of Polaris settings with the automatic close switch, the confidence to close and to escalate, the queue order and the number of investigations at once"></picture><figcaption><p>Disposition</p></figcaption></figure>

1. **Close benign verdicts automatically** lets Polaris close an alert on its own when the verdict is **False positive** or **Benign true positive**. Off by default: every such verdict waits for a person.
2. **Confidence to close** is how sure the AI analyst must be before Polaris closes an alert on its own, from 0 to 1. The default is 0.95. It can be changed only while automatic closing is on.
3. **Confidence to escalate** is how sure the analyst must be of a **True positive** before Polaris escalates the alert at once, from 0 to 1. The default is 0.85. Below it, the verdict waits for review.
4. **Order** chooses which queued investigation runs next: **Severity, then oldest**, the default, or **Oldest, then severity**.
5. **At once** is how many investigations run at the same time, from 1 to 16. The default is 4. A local model on one GPU usually takes 2 to 4.

Every other verdict, and any conclusion that fails Polaris's own checks, waits for review. See [States and verdicts](../reference/states.md#what-happens-after-a-verdict). The top of the page sums up the current choice: **Closes on its own** and **Escalates**.

{% hint style="warning" %}
Turn on automatic closing only after you have reviewed enough verdicts to trust them. Use **Noisiest rules** on the [Overview](../overview/README.md#find-noisy-rules) and the feedback on investigations to judge.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See the settings | `polaris_alerts:read` |
| Change the settings and test the model | `polaris_connectors:manage` |
| See the pool assignment | `llm:read` |
| Assign a pool | `llm:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No pool is assigned** | Polaris has no Smart LLM pool. Investigations use an endpoint saved earlier, if any. | Assign a pool. |
| **Not reachable:** with a reason | The pool's model did not answer. | Check the pool in **Smart LLM Pools**, then select **Test connection**. |
| **Pool unavailable** | The assigned pool was disabled, archived or never published. | Assign another published pool. |
| **Save assignment** cannot be selected | No pool or role is chosen, or nothing changed. | Choose a published pool and a role. |
| The sheet shows **Remove assignment** instead of **Save assignment** | **Published pool** is set to **Not assigned**, which is also how the sheet opens when no pool is assigned yet. | Choose a published pool; the button then reads **Save assignment**. |
| The fields cannot be changed | Your role lacks `polaris_connectors:manage`. | Ask an administrator. |

## Next steps

- [Settings](README.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
