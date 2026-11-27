---
description: "Understand the Review Queue: investigations whose AI conclusion waits for an analyst to approve it, override it or send it back."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review Queue

The Review Queue holds the investigations in the grey zone: concluded by the engine, but neither confident enough to escalate nor allowed to auto-close. Their conclusion applies only after an analyst decides. Use the queue to approve, override or send back each one.

In the Polaris navigation, select **Operations** > **Review Queue** (`/console/polaris/review`).

<figure><picture><source srcset="../.gitbook/assets/polaris-review-queue-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-queue.png" alt="Review Queue listing investigations awaiting review with their age, AI verdict, confidence and alert count"></picture><figcaption><p>Investigations awaiting an analyst decision.</p></figcaption></figure>

## What the view shows

| Column | Content |
| --- | --- |
| **Age** | Time since the investigation entered review |
| **Investigation** | Title and link |
| **AI verdict** | The proposed verdict, or **No AI verdict** when the rule-based triage floor ran without the AI reasoning loop |
| **Confidence** | The model's confidence, or **Not assessed** |
| **Alerts** | The number of covered alerts |

An empty queue shows **Review queue clear**.

## Review decisions

| Decision | Button | Result |
| --- | --- | --- |
| Approve | **Approve conclusion** | The AI verdict becomes final; the investigation is concluded. |
| Override | **Override verdict**, then **Apply override** | Your **Effective verdict** becomes final; a reason is required. |
| Send back | **Send back for a fresh run**, then **Send back** | The investigation is queued again with your guidance for the engine. |

Separately, **Was this verdict right?** records **Agree** or **Disagree**. Feedback recorded on an investigation becomes standing guidance for the Detection Rule that produced the alert and feeds **Detection tuning** on the [Overview](../overview/README.md).

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the queue and decide | `polaris_reviews:manage` (**Polaris Reviews Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Give feedback | `polaris_investigations:manage` (**Polaris Investigations Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Review an AI verdict](review-a-verdict.md)

## Related

- [Investigations](../investigations/README.md)
- [Settings](../settings/README.md)
- [Investigation and alert states](../reference/states.md)
