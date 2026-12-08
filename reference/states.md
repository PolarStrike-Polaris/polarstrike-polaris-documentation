---
description: "What each alert status, investigation status, verdict and review decision in Polaris means, and what changes it."
tags: [Polaris, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# States and verdicts

Polaris shows the same statuses on every page: in tables, filters, badges and the Overview charts. This page explains each one and what moves an alert or an investigation from one to the next.

## Alert statuses

| Status | Meaning | What sets it | Sent to the SIEM as |
| --- | --- | --- | --- |
| **New** | Brought in, not yet worked. | A poll, or **Reopen**. | Open |
| **Triaging** | An investigation is working on it, or waits for a person's review. | Polaris, when the investigation starts. | Acknowledged |
| **Investigated** | Its investigation ended as **Inconclusive** after a person's review. | A review decision. | Acknowledged |
| **Escalated** | A confident true positive, handed to the SOC. | Polaris, or an analyst's review. | Acknowledged |
| **Closed** | Finished. | **Close**, or Polaris closing a confident benign verdict when you allow it. | Closed |
| **Suppressed** | Put aside as noise. | **Suppress**. | Closed |

The table shows the Atlas connector. Each SIEM has its own words for these statuses; the connector translates them. The alert page's **Write-back** says whether the last status reached the SIEM.

## Investigation statuses

| Status | Meaning |
| --- | --- |
| **Queued** | Waiting for its turn. **Order** and **At once** in [Settings](../settings/README.md) decide when it runs. |
| **Running** | The AI analyst is gathering evidence. |
| **Awaiting review** | Concluded, but the conclusion applies only after a person decides. It is in the [Review Queue](../review-queue/README.md). |
| **Concluded** | Finished with a final verdict. |
| **Escalated** | A true positive at or above **Confidence to escalate**, handed to the SOC. |
| **Failed** | The run could not finish. **Re-investigate** runs it again. |

## Verdicts

| Verdict | Meaning |
| --- | --- |
| **True positive** | Malicious activity, or activity that breaks policy. |
| **False positive** | The rule matched something that is not what it looks for. |
| **Benign true positive** | The activity happened and matches the rule, but it is allowed or expected. |
| **Inconclusive** | The evidence does not support a decision. |

**No AI verdict** in the Review Queue means the AI analyst could not run, for example because the model did not answer. Polaris then never invents a verdict: the investigation waits for a person.

## What happens after a verdict

| When | Then |
| --- | --- |
| **False positive** or **Benign true positive**, **Close benign verdicts automatically** is on and the confidence reaches **Confidence to close** | The investigation is **Concluded** and the alert **Closed**. |
| **True positive** and the confidence reaches **Confidence to escalate** | The investigation and the alert are **Escalated**, and the SOC is notified. |
| Anything else | The investigation is **Awaiting review**. |

Before Polaris acts on its own, it checks the conclusion against its own records. When something does not add up, for example the evidence holds text that tries to give the AI orders, or the summary names an indicator no evidence contains, it records a note on the **Reasoning timeline** and the investigation waits for review instead. Text planted in a log can stop an automatic close, never an escalation.

The thresholds are in [Settings](../settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own).

## Review decisions

| Button | Result |
| --- | --- |
| **Approve conclusion** | The AI verdict becomes final. |
| **Override verdict** | Your verdict becomes final, with your reason. |
| **Send back for a fresh run** | The investigation runs again with your guidance. |

When a review makes a verdict final, the alert follows it:

| Final verdict | Investigation | Alert |
| --- | --- | --- |
| **True positive** | **Escalated** | **Escalated** |
| **False positive** or **Benign true positive** | **Concluded** | **Closed** |
| **Inconclusive** | **Concluded** | **Investigated** |

## Connector states

| State | Meaning |
| --- | --- |
| **Active** | Polls on its interval and writes statuses back. |
| **Paused** | Neither polls nor writes back until **Resume**. |

## Next steps

- [Investigations](../investigations/README.md)
- [Review an AI verdict](../review-queue/review-a-verdict.md)
- [Error codes](error-codes.md)
