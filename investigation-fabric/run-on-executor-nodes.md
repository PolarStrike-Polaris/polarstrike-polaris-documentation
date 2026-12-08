---
description: "Give a Node the executor role, point it at a local model, and let it run Polaris investigations, for sites where the model must stay on a given host or network."
tags: [Polaris, Investigation Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Run investigations on executor Nodes

An executor Node runs Polaris investigations next to a model on its own host or network, for example a GPU server or an air-gapped site where the Control Plane may not call a model. The Node takes queued investigations from the Control Plane, asks its local model, and sends each step back. The searches themselves still run on the Control Plane.

## Before you begin

- An enrolled Node that can reach a local model with an OpenAI-compatible chat API, such as Ollama or vLLM. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
- `nodes:manage` to change the Node Policy, and `polaris_connectors:manage` to change where investigations run. See [Permissions](../reference/permissions.md).

## Give the Node the executor role

1. On the **Investigation Fabric**, select **Node Policies**.
2. Open the Node Policy of the Node, or create one, and give it the executor role. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).
3. On the policy's **Polaris** tab, under **Local inference endpoint**, fill in:
   - **LLM base URL**: the address of the local model's API, as the Node reaches it. A Node in a container must not use 127.0.0.1; use an address the container can reach, for example http://host.docker.internal:11434/v1.
   - **Model**: the model's name on that server.
   - **Lease poll interval (seconds)**: how often the Node asks for queued investigations, from 1 to 3,600. The default is 10.

   Fields left empty use the built-in defaults shown in the section's description.
4. Save and publish the Node Policy. Nodes pick up the change on their next round, without a restart.

## Choose where investigations run

- To let both the Control Plane and the executor Nodes run investigations, keep local execution on in the [Investigation Fabric](README.md#choose-whether-the-control-plane-runs-investigations), and **Runs on** under **Compute** in [Settings](../settings/README.md#choose-where-indicators-and-investigations-come-from) on **The Control Plane**.
- To run investigations on executor Nodes only, select **Disable local execution** on the Investigation Fabric and confirm, or set **Runs on** to **Executor Nodes only (air-gapped)**.

## Check that the Node runs investigations

1. On the **Investigation Fabric**, the Node appears under **Nodes**, and **Nodes healthy** counts it.
2. Open the Node. Its **AI compute** section shows **Active leases**, **Running now** and **Concluded in total**, and lists the investigations it ran under **Investigations run here**.
3. On an investigation it ran, the line under the title names the Node after **Ran on**. See [Read an investigation](../investigations/read-an-investigation.md#read-the-verdict).

## Who can do what

| Action | Permission |
| --- | --- |
| Change the executor settings in a Node Policy | `nodes:manage` |
| Turn local execution on or off, or change **Runs on** | `polaris_connectors:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Correct the executor settings.** when you save the Node Policy | A field on the **Polaris** tab is not valid. | Correct the field marked in red. |
| Investigations stay **Queued** | No executor Node is online, and the Control Plane does not run investigations. | Check the Node's health, or turn local execution on. |
| **No investigations run on this node yet** | The Node has not taken an investigation yet. | Check its Node Policy gives it the executor role, and that investigations are queued. |
| Investigations on the Node end without a verdict | The Node cannot reach its local model. | Check **LLM base URL** and **Model** from the Node's host. |

## Next steps

- [Investigation Fabric](README.md)
- [Choose the model Polaris uses](../settings/configure-the-ai-provider.md)
- [Investigations](../investigations/README.md)
