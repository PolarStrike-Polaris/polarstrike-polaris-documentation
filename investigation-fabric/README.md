---
description: "The Investigation Fabric shows where Polaris alerts come from, whose model works on investigations, the Control Plane or executor Nodes, and the Node Policy the Control Plane takes its settings from."
tags: [Polaris, Investigation Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Investigation Fabric

The model that works on an investigation is called by the Control Plane, by executor Nodes beside a model of their own, or by both. The **Investigation Fabric** shows the whole picture: the connectors alerts come from, the Nodes that take investigations, and whether the Control Plane takes them itself. It is also where you turn the Control Plane's own investigations on or off.

Wherever the model is, the Control Plane plans each case, runs its lookups, keeps its record and makes its decisions.

To open it, choose **Infrastructure** in the bar under the top bar, then **Investigation Fabric**.

## See what runs investigations

<figure><picture><source srcset="../.gitbook/assets/polaris-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-fabric.webp" alt="The Investigation Fabric page with Node Policies, the Node health figures, whether the Control Plane runs investigations and the topology"></picture><figcaption><p>Investigation Fabric</p></figcaption></figure>

1. **Node Policies** opens the Node Policies in Infrastructure, where an executor Node gets its model settings on the **Polaris** tab. See [Run investigations on executor Nodes](run-on-executor-nodes.md).
2. **Nodes healthy** counts the executor Nodes that report in, out of all of them. **Need attention** and **Offline** beside it count those that are degraded, still enrolling, disabled or silent.
3. **Runs work**, under **Control Plane**, means the Control Plane runs investigations itself. **Stays out** means only Nodes run them.
4. **Topology** shows where alerts come from, what runs investigations and where results go, for example **This Control Plane** and each executor Node. Select a box to open it.

Below the topology, **Nodes** lists the Nodes whose Node Policy gives them the executor role. **No Node runs this yet** means none does; select **Add Node** to enroll one.

## Choose whether the Control Plane runs investigations

<figure><picture><source srcset="../.gitbook/assets/polaris-fabric-control-plane-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-fabric-control-plane.webp" alt="The Control Plane panel of the Investigation Fabric with the local execution status, the button that turns it off and the Control Plane Node Policy list"></picture><figcaption><p>Whether the Control Plane runs investigations</p></figcaption></figure>

1. **Local execution is active for investigations.** says the Control Plane runs investigations itself. The line also says how many executor Nodes are online.
2. **Disable local execution** leaves investigations to the executor Nodes alone, after you confirm. When it is off, **Enable local execution** turns it on again at once.
3. **Control Plane Node policy** chooses the Node Policy whose **Polaris** tab gives the Control Plane its settings, or **Built-in defaults**. Select **Save** beside it to apply a new choice. The Control Plane reads the policy's published revision only.

{% hint style="warning" %}
With local execution off and no executor Node online, investigations stay **Queued** until a Node comes online. The confirmation asks you to acknowledge this before you continue.
{% endhint %}

**Called from** under **Compute** in [Settings](../settings/configure-the-ai-provider.md#choose-where-the-model-is-called-from) also keeps the Control Plane out: when it is **Executor Nodes only**, the Control Plane calls no model, whatever this panel says.

## Who can do what

| Action | Permission |
| --- | --- |
| Open the Investigation Fabric | `nodes:read` |
| See whether the Control Plane runs investigations | `polaris_investigations:read` |
| Turn local execution on or off and choose the Control Plane's Node Policy | `polaris_connectors:manage` |
| Change a Node Policy | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Node runs this yet** | No Node Policy gives a Node the executor role. | Nothing to do if the Control Plane runs investigations. Otherwise, see [Run investigations on executor Nodes](run-on-executor-nodes.md). |
| **Local execution status is unavailable.** | The Control Plane did not answer. | Select **Retry**. |
| **No executors are online to take over.** in the confirmation | Turning local execution off would leave no one to run investigations. | Bring an executor Node online first, or keep local execution on. |
| Investigations stay **Queued** | Neither the Control Plane nor any Node runs them. | Turn local execution on, or check that the executor Nodes are online. |

## Next steps

- [Run investigations on executor Nodes](run-on-executor-nodes.md)
- [Choose the model and what Polaris may do](../settings/configure-the-ai-provider.md)
- [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md)
