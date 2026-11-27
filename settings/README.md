---
description: "Understand the Polaris settings: AI provider, disposition thresholds, threat intelligence mode, compute placement, retention, prompt context and environment facts."
tags: [Polaris, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Settings

Polaris settings decide which model investigates, how confident it must be before it acts on its own, who manages threat intel, where the reasoning loop runs, and how long alerts and investigations are kept. Changes apply to the next investigation run.

In the Polaris navigation, select **Settings** > **Settings** (`/console/polaris/settings`). The page title is **AI SOC Configuration**.

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings.png" alt="AI SOC Configuration page with the AI provider, disposition, threat intelligence, compute, retention, prompt context and environment facts sections"></picture><figcaption><p>AI SOC Configuration.</p></figcaption></figure>

## Sections and defaults

| Section | Setting | Default |
| --- | --- | --- |
| **AI provider** | **Provider** | `ollama` |
| | **Base URL (OpenAI-compatible)** | `http://127.0.0.1:11434/v1` |
| | **Model** | `qwen3:8b` |
| | API key (secret reference) | none |
| | **Temperature** | 0.1 |
| | **Max output tokens** | 0 (provider default) |
| | **Max tool calls per investigation** | 50 (1 to 1,000) |
| **Disposition** | **Auto-close benign verdicts** | Off |
| | **Auto-close confidence ≥** | 0.95 |
| | **Auto-escalate true-positive confidence ≥** | 0.85 |
| | **Execution order** | **Severity first, then oldest (default)** |
| | **Concurrent investigations** | 4 (1 to 16) |
| **Threat intelligence** | **Mode** | **Auto (Forecast when present, local otherwise)** |
| **Compute** | **Mode** | **Control plane (default)** |
| **Retention & polling** | **Alert retention (days)** | 90 |
| | **Investigation retention (days)** | 365 |
| | **Default poll interval (s)** | 60 |
| **Prompt context** | Trusted site guidance appended to the analyst prompt, with **History** and **Restore** | empty |
| **Environment facts** | Trusted local norms the analyst can recall | none |

An assigned Smart LLM pool, managed in Management, takes precedence over the **AI provider** endpoint settings. Select **Manage Smart LLM pools** to open it.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View settings | `polaris_alerts:read` (**Polaris SIEM Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Change settings | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |
| Add or delete environment facts | `polaris_investigations:manage` (**Polaris Investigations Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Configure the AI provider](configure-the-ai-provider.md)
- [Record an environment fact](record-an-environment-fact.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `AI_API_KEY_MUST_BE_REFERENCE` | 400 | The API key field holds a raw key. | Store the key in Secrets and enter `secret:<name>`. |
| `COMPUTE_MODE_INVALID` | 400 | The compute mode is not valid. | Choose **Control plane (default)** or **Executor nodes only (air-gap)**. |

## Related

- [Investigation Fabric](../investigation-fabric/README.md)
- [Threat Intel](../threat-intel/README.md)
- [Review Queue](../review-queue/README.md)
