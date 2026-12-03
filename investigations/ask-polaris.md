---
description: "Ask a bounded, read-only question about one investigation and get an answer grounded in its record."
tags: [Polaris, Investigations]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Ask Polaris about an investigation

**Ask Polaris** answers a question about one investigation from that investigation's record only. It is read-only: it changes nothing and runs no new evidence tools.

## Before you begin

- `polaris_investigations:read`: [Permissions](../reference/permissions.md).
- A Polaris AI provider that the Control Plane can reach directly. An `executor` provider cannot answer interactive questions: [Choose the model Polaris uses](../settings/configure-the-ai-provider.md).

## Ask a question

1. Open the investigation from **Operations** > **Investigations**.
2. In **Ask Polaris**, type a question of up to 500 characters, for example "Why was this considered benign?" or "Which host did the probes target?".
3. Select **Ask**. The Console shows **Polaris is checking the record…** and then the answer.

{% hint style="success" %}
The answer cites what the investigation recorded. If it cannot answer from the record, it says so instead of guessing.
{% endhint %}

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `ASK_QUESTION_REQUIRED` | 400 | The question is empty. | Enter a question. |
| `ASK_QUESTION_TOO_LONG` | 400 | The question exceeds 500 characters. | Shorten it. |
| `ASK_LLM_NOT_CONFIGURED` | 400 | No AI provider is configured. | Configure one in [Settings](../settings/configure-the-ai-provider.md). |
| `ASK_REQUIRES_DIRECT_PROVIDER` | 400 | The provider is `executor`, which has no endpoint the Control Plane can reach. | Configure a direct provider or a Smart LLM pool. |
| **Polaris could not answer** | n/a | The model call failed. | Read the code shown with the message. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Choose the model Polaris uses](../settings/configure-the-ai-provider.md)
