---
description: "Record a trusted local norm, such as a sanctioned scanner account, so future investigations reason with that context."
tags: [Polaris, Settings, Environment memory]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Record an environment fact

Environment facts are trusted statements about your environment that the analyst can recall during an investigation with the `environment_memory` tool. Record a fact when investigations keep escalating activity your team knows is sanctioned.

## Before you begin

- `polaris_investigations:manage`: [Permissions](../reference/permissions.md).
- A fact your team has confirmed: [Settings](README.md).

## Add a fact

1. In the Polaris navigation, open the **Settings** group, then **Settings**, and go to **Environment facts**.
2. Type the fact in **New environment fact**, stated as a verifiable norm. For example: "Hosts prefixed WIN-DEPLOY are the CI build pool."
3. Select **Add fact**. The Console shows **Fact recorded: the analyst can recall it from the next run**.

To remove a fact, select **Delete** and confirm **Delete environment fact?**. The Console shows **Fact removed**.

{% hint style="danger" %}
The analyst treats environment facts as trusted. A wrong fact can make Polaris dismiss real attacks. Record only facts your team has verified, and review them regularly.
{% endhint %}

{% hint style="success" %}
The fact is listed under **Environment facts**, and later investigations show an `environment_memory` step that recalls it.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Save failed** | The fact was refused. | Read the code shown with the message. |
| `403 FORBIDDEN` | You lack `polaris_investigations:manage`. | See [Permissions](../reference/permissions.md). |

## Next steps

- [Configure the AI provider](configure-the-ai-provider.md)
- [Read an investigation](../investigations/read-an-investigation.md)
- [Settings](README.md)
