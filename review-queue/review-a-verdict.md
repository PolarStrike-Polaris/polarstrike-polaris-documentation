---
description: "Approve, override or send back an AI investigation conclusion, and record whether the verdict was right."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review an AI verdict

Each investigation in the Review Queue needs one human decision. Read the evidence, then approve the AI conclusion, replace it with your own verdict, or send it back with guidance.

## Before you begin

- `polaris_reviews:manage`, and `polaris_investigations:manage` for feedback: [Permissions](../reference/permissions.md).
- An investigation with status **Awaiting review**: [Review Queue](README.md).
- The evidence read: [Read an investigation](../investigations/read-an-investigation.md).

## Open the investigation

1. In the Polaris navigation, select **Operations** > **Review Queue**.
2. Open the investigation. **Verdict & summary** shows **Human review required: the conclusion applies only after your decision.**

## Decide

{% tabs %}
{% tab title="Approve" %}
1. Select **Approve conclusion**.
2. The investigation moves to **Concluded** with the AI verdict.

To approve several at once, select them in **Investigations** and select **Approve reviews**.
{% endtab %}
{% tab title="Override" %}
1. Select **Override verdict**.
2. Choose the **Effective verdict**: **True positive**, **False positive**, **Benign true positive** or **Inconclusive**.
3. Enter the reason in **Why is this verdict wrong? (required)** and an optional **Note (optional)**.
4. Select **Apply override**.
{% endtab %}
{% tab title="Send back" %}
1. Select **Send back for a fresh run**.
2. Enter **Guidance for the engine (what to look at)**, for example which host or account to check.
3. Select **Send back**. The investigation returns to **Queued** (**Investigation requeued**).
{% endtab %}
{% endtabs %}

## Record feedback

Under **Was this verdict right?**, select **Agree** or **Disagree**. **Disagree** asks you to explain why. The Console confirms **Feedback recorded: it feeds the tuning insights**.

{% hint style="success" %}
The investigation leaves the Review Queue, and its source alert's status is written back to the SIEM.
{% endhint %}

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `INVESTIGATION_NOT_REVIEWABLE` | 400 | The investigation is no longer `awaiting_review`. | Refresh; another analyst may have decided. |
| `REVIEW_DECISION_INVALID` | 400 | The decision is not approve, override or rerun. | Retry from the Console. |
| `REVIEW_VERDICT_REQUIRED` | 400 | An override has no **Effective verdict**, or an approve has no AI verdict. | Choose a verdict, or override instead of approving. |
| `REVIEW_VERDICT_INVALID` | 400 | The effective verdict is not one of the four verdicts. | Choose a listed verdict. |
| `REVIEW_NOTE_REQUIRED` | 400 | An override has no reason. | Enter why the verdict is wrong. |
| `FEEDBACK_NO_VERDICT` | 400 | The investigation has no verdict to rate. | Wait until it concludes. |
| `FEEDBACK_NOTE_REQUIRED` | 400 | **Disagree** needs an explanation. | Enter the reason. |
| `FEEDBACK_ASSESSMENT_INVALID` | 400 | The assessment is not `agree` or `disagree`. | Retry from the Console. |

## Next steps

- [Export an investigation report](../investigations/export-a-report.md)
- [Indicators](../indicators/README.md)
- [Configure the AI provider](../settings/configure-the-ai-provider.md)
