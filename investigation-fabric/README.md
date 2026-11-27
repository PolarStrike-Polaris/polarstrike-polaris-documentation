---
description: "Understand the Investigation Fabric: whether the Control Plane runs investigations itself and how Nodes with the executor role lease investigations and run the reasoning loop on a local model."
tags: [Polaris, Investigation Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Investigation Fabric

Investigations run on the Control Plane by default. The Investigation Fabric adds an optional compute tier: Nodes with the `executor` role lease whole investigations over mutual TLS and run the reasoning loop against their local model. The Control Plane stays the authority for grounding, evidence tools, the conclusion schema and disposition.

In the Polaris navigation, select **Infrastructure** > **Investigation Fabric** (`/console/polaris/infrastructure/nodes`).

<figure><picture><source srcset="../.gitbook/assets/polaris-investigation-fabric-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigation-fabric.png" alt="Investigation Fabric page with the local execution control for the Control Plane server"></picture><figcaption><p>The Investigation Fabric with local execution on the Control Plane.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Local execution control | Whether the Control Plane server runs investigations itself: **Enable local execution** or **Disable local execution** |
| **Node Policies** | Opens the Node Policies in Infrastructure, where the **Polaris** tab of each Node Policy holds the executor settings |

The executor settings on the **Polaris** tab of a Node Policy:

| Setting | Meaning |
| --- | --- |
| **LLM base URL** | The local OpenAI-compatible endpoint, for example `http://host.docker.internal:11434/v1` |
| **Model** | The local model id, for example `granite4.1:3b` |
| **Lease poll interval (seconds)** | How often the executor asks for work, 1 to 3,600 seconds |

Each executor Node's detail shows **AI compute**: **Active leases**, **Running now**, **Concluded (lifetime)** and **Investigations run here**.

## How leasing works

1. An executor Node calls the lease endpoint and claims queued investigations, each with the prompt the Control Plane built.
2. The Node runs the model and relays each reply. The Control Plane runs the requested evidence tool or finalizes the verdict.
3. The Node renews its lease with a heartbeat. An executor that stalls lets its lease expire, and the Control Plane reclaims the investigation for another executor or for local execution.

## States and badges

| Setting | Where | Meaning |
| --- | --- | --- |
| Compute **Mode** **Control plane (default)** (`cp-resident`) | [Settings](../settings/README.md) | The Control Plane runs investigations; executors add capacity. |
| Compute **Mode** **Executor nodes only (air-gap)** | [Settings](../settings/README.md) | Only enrolled executor Nodes run investigations. |
| **Disable local execution?** | This view | Disabling leaves only executor Nodes; the dialog warns when no Node is online. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `nodes:read` (**Nodes Read**) | `super_admin`, `realm_owner`, `node_operator`, `auditor` |
| Read local execution and executor load | `polaris_investigations:read` (**Polaris Investigations Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Enable or disable local execution, change Node defaults | `polaris_connectors:manage` (**Polaris Connectors Manage**) | `super_admin`, `realm_owner`, `security_admin` |
| Edit the executor settings of a Node Policy | `nodes:manage` (**Nodes Manage**) | `super_admin`, `realm_owner`, `node_operator` |

## Tasks

- [Run investigations on executor Nodes](run-on-executor-nodes.md)

## Related

- [Settings](../settings/README.md)
- [Enroll a Node](/docs/platform)
- [Working with other products](../working-with-other-products.md)
