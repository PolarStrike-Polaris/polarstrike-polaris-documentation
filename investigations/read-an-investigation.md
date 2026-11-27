---
description: "Read an investigation's verdict, reasoning timeline, StrikeQL evidence, statistics, entities and correlated alerts."
tags: [Polaris, Investigations, StrikeQL]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Read an investigation

Before you accept or correct an AI conclusion, read what the investigation found and how it got there. Every tool call and result is a recorded step, so the conclusion can be checked against its evidence.

## Before you begin

- `polaris_investigations:read`: [Permissions](../reference/permissions.md).
- An investigation, for example from the [Quickstart](../quickstart.md).
- To open evidence in Discover, an Atlas license and `discover:read`: [Working with other products](../working-with-other-products.md).

## Open the investigation

1. In the Polaris navigation, select **Operations** > **Investigations**.
2. Filter by **Status** or **Verdict** and open the investigation.

## Read the conclusion

**Verdict & summary** shows what the analysis concluded, grounded in the recorded evidence: the verdict, **Confidence**, **Severity assessment**, the narrative and **Recommended actions**. Before the investigation concludes it shows **No conclusion yet**.

## Follow the reasoning timeline

**Reasoning timeline** lists each step in order: the stage (**Triage**, **Correlate**, **Deterministic enrichment**, **AI reasoning loop**, **Verdict**, **Disposition**), the tool and its result. Expand a step to see **Input (full, as recorded)** and **Evidence (full, as recorded)**.

A telemetry search step shows the executed query and its match count. On the Atlas connector the query is StrikeQL; **Open result in Discover** opens the rows in Atlas Discover. For example, a step corroborating a brute-force alert can run:

{% code title="StrikeQL evidence query from a siem_query step" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771) AND actor.user.name = "<account from the alert>"
```
{% endcode %}

See [StrikeQL](/docs/strikeql) for the language.

## Check performance and correlation

- **Statistics** shows **Time to first model response**, **Model time (total)**, **Tool time (total)**, **LLM rounds**, **Attempts**, **Total wall**, the **State intervals**, every **Tool executions** row and **Per-tool aggregates**.
- **Entities** lists the observables the investigation touched.
- **Linked alerts and investigations** lists correlated alerts with **Class** (**Signal** or **Noise**), **Why linked** (**Shared entities**, **Same behaviour**) and **Related investigations**.

{% hint style="success" %}
You have read the investigation when you can match each claim in **Verdict & summary** to a step in the **Reasoning timeline**.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **The investigation could not be loaded.** | The request failed. | Read the code shown with the message and retry. |
| **No steps recorded yet** | The engine has not started. | Wait while the investigation is **Queued**. |
| **No state record** | The investigation predates lifecycle recording. | New runs record every state. |

## Next steps

- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [Export an investigation report](export-a-report.md)
