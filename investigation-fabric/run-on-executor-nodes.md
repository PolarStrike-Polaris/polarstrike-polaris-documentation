---
description: "Give a Node the executor role, point it at a local model, and let it lease Polaris investigations."
tags: [Polaris, Investigation Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run investigations on executor Nodes

Run the reasoning loop next to a local model when the model must stay on a specific host or network. The Node leases investigations from the Control Plane and relays the model's replies; evidence tools still run on the Control Plane.

## Before you begin

- An enrolled Node that can reach a local OpenAI-compatible model endpoint: [Enroll a Node](/docs/platform).
- `nodes:manage` for the Node Policy and `polaris_connectors:manage` for local execution: [Permissions](../reference/permissions.md).
- A license that includes Polaris: [Licensing](/docs/platform).

## Give the Node the executor role

1. In the Polaris navigation, select **Infrastructure** > **Investigation Fabric**, then **Node Policies**.
2. Open the Node Policy of the Node, or create one, and add the `executor` role.
3. On the **Polaris** tab, set **LLM base URL** (for example `http://host.docker.internal:11434/v1`), **Model** (for example `granite4.1:3b`) and **Lease poll interval (seconds)** (default `10`).
4. Save and publish the Node Policy to its Nodes.

## Choose where investigations run

- To keep the Control Plane running investigations as well, leave local execution enabled and **Mode** under **Compute** in [Settings](../settings/README.md) on **Control plane (default)**.
- To run investigations only on executor Nodes, select **Disable local execution** in Investigation Fabric and confirm, or set **Mode** to **Executor nodes only (air-gap)**.

{% hint style="warning" %}
With local execution disabled and no executor Node online, investigations stay **Queued**. The confirmation dialog asks you to acknowledge that no Nodes are online before you continue.
{% endhint %}

{% hint style="success" %}
The executor Node's **AI compute** panel shows **Active leases** and lists the investigation under **Investigations run here**.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| **Correct the executor settings.** | n/a | A field on the **Polaris** tab is invalid. | Fix the highlighted field. |
| **Poll interval must be a whole number of seconds** | n/a | The lease interval is not an integer between 1 and 3,600. | Enter a whole number. |
| `COMPUTE_MODE_INVALID` | 400 | The compute mode is not one of the two modes. | Choose a listed mode in Settings. |
| `EXECUTOR_REQUIRES_NODE_IDENTITY` | 400 | A lease request came without a Node client certificate. | Leasing works only from an enrolled Node over mutual TLS. |
| **Local execution status is unavailable.** | n/a | The participation state could not be read. | Select **Retry**. |

## Next steps

- [Choose the model Polaris uses](../settings/configure-the-ai-provider.md)
- [Investigations](../investigations/README.md)
- [Investigation Fabric](README.md)
