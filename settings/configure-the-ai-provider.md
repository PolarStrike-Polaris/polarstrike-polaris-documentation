---
description: "Choose the Smart LLM pool Polaris investigates with, check that the model answers, choose what Polaris decides alone, how far it looks, which lookups it may use and how many cases run at once."
tags: [Polaris, Settings, AI]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Choose the model and what Polaris may do

Polaris investigates with a model from a Smart LLM pool, shared across the platform. On **Settings** you assign the pool and check that it answers, then choose how far Polaris may go: what it decides without a person, how much effort a case is worth, which lookups it may use and how many cases run at once.

To open it, choose **Settings** in the Polaris navigation.

| You want to | Read |
| --- | --- |
| Pick the pool and role Polaris uses | [Assign the model pool](#assign-the-model-pool) |
| Check that the model answers | [Check the model](#check-the-model) |
| Choose what Polaris closes or escalates alone | [Set what Polaris decides on its own](#set-what-polaris-decides-on-its-own) |
| Choose the effort and the lookups | [Choose how far Polaris looks](#choose-how-far-polaris-looks) |
| Choose which case runs next, and how many at once | [Set the order and the pace](#set-the-order-and-the-pace) |
| Use a model only executor Nodes can reach | [Choose where the model is called from](#choose-where-the-model-is-called-from) |

A bar at the top of the page counts the changes not saved yet and names their sections. Select **Save changes** to keep them all, or **Discard changes** to drop them. A change applies to the cases that start after it.

## Before you begin

- A published Smart LLM pool with at least one model. See [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md).
- `polaris_connectors:manage` to change the settings, and `llm:manage` to assign a pool. See [Permissions](../reference/permissions.md).

## Assign the model pool

Under **Model**, select the **Polaris** row of the pool assignments to open this sheet.

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-pool-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-pool.webp" alt="The Polaris pool assignment sheet with the Published pool and Published role lists and the Save assignment button"></picture><figcaption><p>Assign the pool Polaris uses</p></figcaption></figure>

1. **Published pool** is the Smart LLM pool Polaris calls, with its published version. Choose **Not assigned** to remove the assignment.
2. **Published role** is the role in that pool that answers Polaris, for example conversation.
3. **Save assignment** applies the choice. The message **Polaris pool assignment saved** confirms it.

The pool's models, keys, limits and fallbacks are set in **Smart LLM Pools**; select **Smart LLM Pools** beside the assignments to open it. When the first model of a role does not answer, Polaris goes on with the next one.

A small local model works as well as a large hosted one: Polaris splits a case so that it always fits into what the model can read at once, asks again when an answer cannot be used, and counts and compares events itself instead of asking the model to. A larger model writes better reasoning and needs fewer rounds.

**Context window** holds how many **Tokens** the model reads at once. Leave it empty: Polaris knows the window of the common models and asks a local server for its own. Fill it in only when the model is served with a smaller window than its maker states.

## Check the model

When **Settings** opens, Polaris asks the model a short question and shows under **Model** whether it answered:

- **Reachable:** with the model's name and the time it took to answer means investigations can reason.
- **Not reachable:** with a reason means they cannot.

Select **Test connection** to ask again after you change the pool. **Model in use** at the top of the page names the model that answered.

While the model does not answer, Polaris never invents a verdict. Running cases go back to the queue and keep their place and everything they found. Polaris tries again by itself, first after 20 seconds and then less often, up to every 10 minutes. A test that succeeds lets it go on at once. A case that waits longer than an hour goes to a person in the [Review Queue](../review-queue/README.md).

## Set what Polaris decides on its own

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-disposition-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-disposition.webp" alt="The Decisions section of Polaris settings with a choice for critical, high, medium and low cases and the confidence to close and to escalate"></picture><figcaption><p>Decisions</p></figcaption></figure>

1. **Critical cases**, **High cases**, **Medium cases** and **Low cases** each have their own choice, so Polaris can close harmless low cases alone while a person still decides every critical one.
2. **To close an alert (%)** is how sure Polaris must be before it closes an alert alone. The default is 95.
3. **To escalate a threat (%)** is how sure it must be of a **True positive** before it escalates alone. The default is 85.

The choices for each severity:

| Choice | What Polaris does |
| --- | --- |
| **Leave it to a person** | Every case of this severity waits in the Review Queue with its verdict. |
| **Escalate threats** | A **True positive** it is sure enough of is escalated at once. Everything else waits for a person. This is the default. |
| **Escalate and close** | It also closes a **False positive** or **Benign true positive** it is sure enough of. |

Whatever you choose, a case goes to a person when something in it does not add up. Polaris never closes a case alone when an alert or a record holds a text that tries to steer it. It neither closes nor escalates one alone when the verdict and the summary disagree, or when the conclusion names an address, a hash or a vulnerability that no record contains. See [What happens after a verdict](../reference/states.md#what-happens-after-a-verdict).

{% hint style="warning" %}
Let Polaris close alerts only after you have reviewed enough of its verdicts to trust them. Start with low cases. Use **Noisiest rules** on the [Overview](../overview/README.md#find-noisy-rules) and the feedback on investigations to judge.
{% endhint %}

## Choose how far Polaris looks

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-budget-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-budget.webp" alt="The Effort and lookups section of Polaris settings with the highest effort and a switch for each lookup inside the platform"></picture><figcaption><p>Effort and lookups</p></figcaption></figure>

1. **At most** is the highest effort a case may get: **Quick**, **Standard**, **Deep** or **Exhaustive**, which is the default. Polaris starts small and digs deeper only while a case is severe or unclear, so a high limit does not make plain cases expensive. A lower limit costs less of the model and leaves more cases to a person.
2. **Inside the platform** holds a switch for each lookup in your own records: events, alerts, rules, assets, entities, earlier investigations and environment facts.

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-outside-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings-outside.webp" alt="The outside services in the Effort and lookups section, with a switch for each lookup and Nothing answers it yet beside those without a source"></picture><figcaption><p>Outside services</p></figcaption></figure>

1. **Outside services** holds a switch for each lookup that asks something outside: DNS records, registrations, certificates, reputation of addresses and files, vulnerabilities, and the internet. Each needs a source that answers it. See [Add a source](../threat-intel/add-a-source.md).
2. **Nothing answers it yet** under a lookup means no source is set up for it.

Turn a lookup off to keep Polaris from using it, for example when your rules forbid asking outside services about anything.

{% hint style="info" %}
Lookups outside never carry your data out. Polaris sends only the public value it asks about, such as an address or a file's hash, and never a file. A search of the internet that names one of your users, hosts or domains is not sent.
{% endhint %}

## Set the order and the pace

In the **Queue** section:

- **First** chooses which case runs next: **The most severe, then the oldest**, the default, or **The oldest, then the most severe**.
- **Investigations at once** is how many cases run together, from 1 to 256. Leave it empty and Polaris finds the number itself: it starts a few, adds more while the model answers quickly and takes some back when it slows down. Set a number when other software shares the model.
- **Join for (hours)** is how long an identical alert joins a case that was just decided instead of opening a new one. The default is 24 hours. An alert is identical when the same rule of the same source raised it about the same users, hosts and other values, with the same severity. With 0, every alert is investigated.

See what the queue does now under [Watch the queue](../investigations/README.md#watch-the-queue).

## Choose where the model is called from

In the **Compute** section, **Called from** chooses who talks to the model:

- **The Control Plane**, the default. Executor Nodes that are online take cases too.
- **Executor Nodes only**, for sites where only a Node beside the model can reach it, such as an isolated network.

The Control Plane plans every case, runs every lookup and makes every decision in both cases. An executor Node only passes the questions to its own model and the answers back. It never sees your connectors or their credentials. See [Run investigations on executor Nodes](../investigation-fabric/run-on-executor-nodes.md).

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
| **No pool is assigned** | Polaris has no Smart LLM pool. Investigations use the endpoint the line names until one is assigned. | Assign a pool. |
| **Not reachable:** with a reason | The pool's model did not answer. | Check the pool in **Smart LLM Pools**, then select **Test connection**. |
| **Pool unavailable** | The assigned pool was disabled, archived or never published. | Assign another published pool. |
| **Save assignment** cannot be selected | No pool or role is chosen, or nothing changed. | Choose a published pool and a role. |
| Cases take long and the queue grows | The model is slower than your alerts arrive. | Open **Queue** on **Investigations**. Add a model to the pool, lower the highest effort, or raise **Join for (hours)**. |
| The fields cannot be changed | Your role lacks `polaris_connectors:manage`. | Ask an administrator. |

## Next steps

- [Settings](README.md)
- [Add a source of intelligence](../threat-intel/add-a-source.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Review a verdict](../review-queue/review-a-verdict.md)
