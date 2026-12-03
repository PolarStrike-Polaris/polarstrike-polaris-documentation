---
description: "Understand the Polaris settings: AI provider, disposition thresholds, threat intelligence mode, compute placement, retention, prompt context and environment facts."
tags: [Polaris, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Settings

Polaris settings decide which model investigates, how confident it must be before it acts on its own, who manages threat intel, where the reasoning loop runs, and how long alerts and investigations are kept. Changes apply to the next investigation run.

In the Polaris navigation, open the **Settings** group, then **Settings** (`/console/polaris/settings`). The page title is **Polaris Settings**. Every section is on one page, and each is saved on its own.

<figure><picture><source srcset="../.gitbook/assets/polaris-settings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-settings.png" alt="Polaris Settings page with the AI provider, disposition, threat intelligence, compute, retention, prompt context and environment facts sections"></picture><figcaption><p>Polaris Settings.</p></figcaption></figure>

## Sections and defaults

| Section | Setting | Default |
| --- | --- | --- |
| **Model** | The assigned Smart LLM pool and role | none |
| **Investigation budget** | **Searches per investigation** | 50 (1 to 1,000) |
| | **Bytes of each result it reads** | 16,384 (2,000 to 131,072) |
| **Disposition** | **Close benign verdicts automatically** | Off |
| | **Confidence to close** | 0.95 |
| | **Confidence to escalate** | 0.85 |
| | **Order** | **Severity, then oldest** |
| | **At once** | 4 (1 to 16) |
| **Threat intelligence** | **Managed by** | **Automatic: Forecast when it is there** |
| **Compute** | **Runs on** | **The Control Plane** |
| **Retention and polling** | **Alerts (days)** | 90 |
| | **Investigations (days)** | 365 |
| | **Every (seconds)** | 60 |
| **Site context** | Trusted site guidance appended to the analyst prompt, with its earlier versions | empty |
| **Environment facts** | Trusted local norms the analyst can recall | none |

The model comes from the assigned Smart LLM pool. Its endpoints, keys and limits are set in **Infrastructure** > **Smart LLM Pools**.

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
