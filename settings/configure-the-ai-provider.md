---
description: "Assign the Smart LLM pool Polaris investigates with, set how much one investigation may read, and set the confidence thresholds for autonomous disposition."
tags: [Polaris, Settings, AI provider]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Choose the model Polaris uses

Polaris investigates with a Smart LLM pool. The pool holds the model endpoints, their keys, their limits and what answers when one fails, and the same pool can serve other products. Polaris' settings hold no endpoint of their own.

## Before you begin

- `llm:read` to see the assignment and `llm:manage` to change it; `polaris_connectors:manage` for Polaris' own settings: [Permissions](../reference/permissions.md).
- A published Smart LLM pool with at least one evaluated model: [Smart LLM Pools](/docs/platform).

## Assign a pool

1. In the Polaris navigation, open the **Settings** group, then **Settings**. The first section is **Model**.
2. Select **Polaris** in the table, choose the **Published pool** and the **Published role**, and save.
3. Select **Test connection**. The banner says which model answered.

{% hint style="info" %}
Until a pool is assigned, investigations use the endpoint saved by an earlier version, and the page says so.
{% endhint %}

## Set the investigation budget

1. Go to **Investigation budget**.
2. Set **Searches per investigation** (1 to 1,000) and **Bytes of each result it reads** (2,000 to 131,072).
3. Select **Save changes** in that section.

## Set the disposition thresholds

1. Go to **Disposition**.
2. Keep **Close benign verdicts automatically** off until you trust the verdicts. When off, benign conclusions still wait for a human.
3. Set **Confidence to close** (default 0.95) and **Confidence to escalate** (default 0.85).
4. Choose the **Order** and how many run **At once** (1 to 16), sized to the model endpoint's capacity.
5. Select **Save changes**.

{% hint style="warning" %}
With **Close benign verdicts automatically** on, a `false_positive` or `benign_true_positive` verdict at or above the auto-close confidence closes the alert without human review and writes the closure back to the SIEM.
{% endhint %}

{% hint style="success" %}
The Console shows **Settings saved**. The next investigation's **Statistics** show the model you chose.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| **No pool is assigned** | n/a | Polaris still uses the endpoint saved before. | Assign a pool. |
| **Not reachable** | n/a | The pool's model did not answer. The banner says why. | Check the pool's hosts in **Smart LLM Pools**. |

## Next steps

- [Run investigations on executor Nodes](../investigation-fabric/run-on-executor-nodes.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
