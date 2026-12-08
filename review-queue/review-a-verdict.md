---
description: "Approve, override or send back an AI conclusion in Polaris, and say whether a verdict was right."
tags: [Polaris, Review Queue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Review an AI verdict

An investigation that is **Awaiting review** needs one decision from a person. Read what it found, then approve the AI verdict, replace it with your own, or send it back for a fresh run with guidance. Your decision changes the alert and is written back to the SIEM.

Open the investigation from the [Review Queue](README.md), or from **Investigations** filtered to **Awaiting review**. Read it first: see [Read an investigation](../investigations/read-an-investigation.md).

| You want to | Read |
| --- | --- |
| Accept or reject a conclusion | [Decide on a conclusion](#decide-on-a-conclusion) |
| Put your own verdict in place of the AI verdict | [Override the verdict](#override-the-verdict) |
| Have the investigation run again with your hints | [Send it back for a fresh run](#send-it-back-for-a-fresh-run) |
| Tell Polaris whether a verdict was right | [Say whether the verdict was right](#say-whether-the-verdict-was-right) |

## Decide on a conclusion

<figure><picture><source srcset="../.gitbook/assets/polaris-review-decision-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-decision.webp" alt="An investigation awaiting review with its verdict summary and the Approve conclusion, Override verdict and Send back for a fresh run buttons"></picture><figcaption><p>Decide on a conclusion</p></figcaption></figure>

1. **Human review required: the conclusion applies only after your decision.** appears under **Verdict & summary** while the investigation waits for you.
2. **Approve conclusion** makes the AI verdict final. It cannot be selected when there is no AI verdict: override or send back instead.
3. **Override verdict** opens a short form to put your own verdict in place. See [Override the verdict](#override-the-verdict).
4. **Send back for a fresh run** opens a box for guidance and runs the investigation again. See [Send it back for a fresh run](#send-it-back-for-a-fresh-run).

When a verdict becomes final, the investigation and its alerts change:

| Final verdict | Investigation | Alerts |
| --- | --- | --- |
| **True positive** | **Escalated** | **Escalated** |
| **False positive** or **Benign true positive** | **Concluded** | **Closed** |
| **Inconclusive** | **Concluded** | **Investigated** |

A message confirms the decision, for example **Conclusion approved: consequences applied to the linked alerts**. The decision, with your note, is added to the **Reasoning timeline**.

To approve several investigations you have already read, tick them on **Investigations** and select **Approve reviews**. See [Investigations](../investigations/README.md#run-investigations-again-or-approve-several).

## Override the verdict

<figure><picture><source srcset="../.gitbook/assets/polaris-review-override-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-override.webp" alt="The Override verdict form of an investigation awaiting review, with the verdict list, the note box and Apply override"></picture><figcaption><p>Override the verdict</p></figcaption></figure>

1. **True positive**, **False positive**, **Benign true positive** or **Inconclusive**: choose the verdict that should apply.
2. **Note (optional)** takes why you override. Despite its name, Polaris refuses an override without a reason, and the reason is kept with the decision.
3. **Apply override** makes your verdict final. The message **Verdict overridden: consequences applied under your review** confirms it.

## Send it back for a fresh run

<figure><picture><source srcset="../.gitbook/assets/polaris-review-send-back-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-review-send-back.webp" alt="The Send back for a fresh run form of an investigation awaiting review, with the guidance box and the Send back button"></picture><figcaption><p>Send it back with guidance</p></figcaption></figure>

1. **Guidance for the engine (what to look at)** takes what the AI analyst should check, for example a host, an account or a time window. The guidance is optional, but it is what makes the new run better.
2. **Send back** puts the investigation back in the queue as **Queued**. The message **Sent back: the engine will re-run with your guidance** confirms it.

The new run starts without a verdict. Its earlier steps stay on the **Reasoning timeline**, so you can compare the two runs.

## Say whether the verdict was right

Under the summary of any investigation that has a verdict, **Was this verdict right?** offers **Agree** and **Disagree**. The number beside each button is how many people chose it. **Disagree** asks **Why is this verdict wrong? (required)**. Your feedback becomes guidance for later investigations of alerts from the same rule, and counts in **Noisiest rules** on the [Overview](../overview/README.md#find-noisy-rules). See [Read an investigation](../investigations/read-an-investigation.md#say-whether-the-verdict-was-right).

## Who can do what

| Action | Permission |
| --- | --- |
| Approve, override or send back | `polaris_reviews:manage` |
| Agree or disagree with a verdict | `polaris_investigations:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Review failed** with a reason that the investigation is not awaiting review | Someone decided first, or the investigation changed. | Reload the page to see the decision. |
| **Review failed** with a reason that a note is required | You overrode the verdict without a reason. | Write why in the note box, then select **Apply override** again. |
| **Approve conclusion** cannot be selected | The investigation has no AI verdict. | Use **Override verdict** or **Send back for a fresh run**. |
| The buttons cannot be selected and point to a permission | Your role lacks `polaris_reviews:manage`. | Ask an administrator. See [Permissions](../reference/permissions.md). |

## Next steps

- [Export an investigation report](../investigations/export-a-report.md)
- [Indicators](../indicators/README.md)
- [States and verdicts](../reference/states.md)
