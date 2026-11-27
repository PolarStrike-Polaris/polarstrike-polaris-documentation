---
description: "Point the Polaris reasoning loop at an OpenAI-compatible model endpoint, set its limits, and set the confidence thresholds for autonomous disposition."
tags: [Polaris, Settings, AI provider]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure the AI provider

The investigation loop calls one OpenAI-compatible `/chat/completions` endpoint. Configure it once, probe it, then decide how much the AI may decide on its own.

## Before you begin

- `polaris_connectors:manage`: [Permissions](../reference/permissions.md).
- A model endpoint reachable from the Control Plane, or a Smart LLM pool assigned to Polaris: [LLM pools](/docs/platform).
- For a hosted provider, its API key stored as a secret: [Secrets](/docs/platform).

## Set the model endpoint

1. In the Polaris navigation, select **Settings** > **Settings**, then **AI provider**.
2. Choose the **Provider** and enter the **Base URL (OpenAI-compatible)**, for example `http://127.0.0.1:11434/v1` for a local Ollama.
3. Enter the API key reference as `secret:<name>` when the provider needs one. A raw key is refused.
4. Select **Load available** to list the endpoint's models and choose the **Model**, for example `qwen3:8b`. If the endpoint returns no list, type the model id.
5. Optionally adjust **Temperature**, **Max output tokens**, **Tool result budget (bytes)** and **Max tool calls per investigation**.
6. Select **Save changes**.

{% hint style="info" %}
If a Smart LLM pool is assigned to Polaris in Management, the pool takes precedence over these endpoint settings.
{% endhint %}

## Set the disposition thresholds

1. Open **Disposition**.
2. Keep **Auto-close benign verdicts** off until you trust the verdicts. When off, benign conclusions still wait for a human.
3. Set **Auto-close confidence ≥** (default 0.95) and **Auto-escalate true-positive confidence ≥** (default 0.85).
4. Choose **Execution order** and **Concurrent investigations** (1 to 16), sized to the model endpoint's capacity.
5. Select **Save changes**.

{% hint style="warning" %}
With **Auto-close benign verdicts** on, a `false_positive` or `benign_true_positive` verdict at or above the auto-close confidence closes the alert without human review and writes the closure back to the SIEM.
{% endhint %}

{% hint style="success" %}
The Console shows **Settings saved**. The next investigation's **Statistics** show the model you chose.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `AI_API_KEY_MUST_BE_REFERENCE` | 400 | The key is not a `secret:` reference. | Store it in Secrets and enter the reference. |
| **The endpoint returned no model list: type the model id.** | n/a | The endpoint does not list models. | Type the model id. |
| **Save failed** | n/a | The settings were refused. | Read the code shown with the message. |

## Next steps

- [Run investigations on executor Nodes](../investigation-fabric/run-on-executor-nodes.md)
- [Record an environment fact](record-an-environment-fact.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
