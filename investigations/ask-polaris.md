---
description: "Ask Polaris a question about one investigation. It answers from the case, looks up what it does not know yet and names the records behind its answer."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Ask Polaris about an investigation

**Ask** answers a question about one investigation. Polaris reads what the case already holds, looks up what it does not hold yet and answers with the records behind each statement. Use it to understand a verdict, or to follow a lead without starting a new case. The verdict does not change.

## Ask a question

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-ask-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-ask.webp" alt="The Ask section of an investigation with earlier questions and their answers, a question typed in the box and the Ask button"></picture><figcaption><p>Ask</p></figcaption></figure>

1. **Ask** is a section of the investigation page, under **Result**. Type your question in the box, up to 2,000 characters, for example "Did this user sign in from a new place that day?".
2. **Ask** sends the question; Enter does the same, and Shift and Enter starts a new line. While Polaris works, the question shows how many records it has read so far. The answer appears by itself: you may leave the page and come back.

An answer holds:

| Part | What it tells you |
| --- | --- |
| The answer | In a few sentences. |
| Its statements with their **Records** | Select a number to open the record, from the case or looked up for your question. |
| **Still unknown** | What Polaris could not find out. |
| **Confidence** | How sure it is of the answer. |
| The last line | Who asked, when, and the model that answered. |

Questions and answers belong to the case: everyone who may read the investigation sees them, and they stay with it. Polaris answers one question of a case at a time.

{% hint style="info" %}
To answer you, Polaris looks up only what you may see yourself. If you may not read alerts or intelligence, it answers without them.
{% endhint %}

To change the verdict, or to have the whole case looked at again, see [Review a verdict](../review-queue/review-a-verdict.md). For a question that is larger than the case, [start an investigation](start-an-investigation.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Ask a question and read the answers | `polaris_investigations:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ask** cannot be selected | The box is empty, or Polaris still answers the question before. | Point at the button to read why. |
| The answer says it failed, with a reason | The model did not answer, or the question took longer than 30 minutes. | Check the model in [Settings](../settings/configure-the-ai-provider.md#check-the-model), then ask again. |
| "This organization runs its models on executor Nodes only" | Questions are answered by the Control Plane, and it may not call the model. | Choose **The Control Plane** under **Called from** in [Settings](../settings/configure-the-ai-provider.md#choose-where-the-model-is-called-from). |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Start an investigation](start-an-investigation.md)
- [Choose the model and what Polaris may do](../settings/configure-the-ai-provider.md)
