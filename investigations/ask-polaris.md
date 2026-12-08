---
description: "Ask Polaris a question about one investigation and get a short answer drawn from that investigation's record."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Ask Polaris about an investigation

**Ask Polaris** answers a question about one investigation, from what that investigation recorded. Use it to understand a verdict quickly, for example why something was judged benign or which host a search found. Asking changes nothing: the answer adds no step to the timeline and never changes the verdict.

## Ask a question

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-ask-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-ask.webp" alt="The Ask Polaris section of an investigation with a question typed in the box and the Ask button"></picture><figcaption><p>Ask Polaris</p></figcaption></figure>

1. **Ask Polaris** is a section of the investigation page. Choose it in the section list, under **Verdict**, or scroll to it, then type your question in the box, up to 500 characters. The box gives examples, such as "Why was this considered benign?".
2. **Ask** sends the question; Enter does the same. While Polaris works, the section reads **Polaris is checking the record…**.

The answer appears above the box under your question, with **answered by** and the model's name. Questions and answers stay on the page in this browser when you come back to the investigation, up to the last 50. They are not shared with other people.

{% hint style="info" %}
To answer, Polaris reads the investigation's timeline and alerts, and may run up to two read-only lookups of its own. It gives up after about 90 seconds. Check an answer against the **Reasoning timeline** before you act on it.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| Ask Polaris | `polaris_investigations:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ask** cannot be selected | The box is empty or holds more than 500 characters. | Write a shorter question. |
| **Polaris could not answer** with a reason | No model is assigned to Polaris, the model did not answer in time, or the model setting sends the work to executor Nodes, which cannot answer questions. | Check the model in [Choose the model Polaris uses](../settings/configure-the-ai-provider.md), then ask again. |
| **Polaris could not produce a grounded answer** | The model could not answer from the record within its budget. | Ask a narrower question about one thing on the timeline. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Choose the model Polaris uses](../settings/configure-the-ai-provider.md)
