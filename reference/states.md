---
description: "What each alert status, investigation status, verdict and review decision in Polaris means, and what changes it."
tags: [Polaris, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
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
| **Closed** | Finished. | **Close**, or Polaris closing a harmless alert when you allow it. | Closed |
| **Suppressed** | Put aside as noise. | **Suppress**. | Closed |

The table shows the Atlas connector. Each SIEM has its own words for these statuses; the connector translates them. The alert page's **Write-back** says whether the last status reached the SIEM.

## Investigation statuses

| Status | Meaning |
| --- | --- |
| **Queued** | Waiting for its turn. See [Watch the queue](../investigations/README.md#watch-the-queue). |
| **Running** | Polaris is working on it. |
| **Awaiting review** | Polaris is done, but the verdict applies only after a person decides. It is in the [Review Queue](../review-queue/README.md). |
| **Concluded** | Finished with a final verdict. |
| **Escalated** | A true positive Polaris was sure enough of, or a person confirmed, handed to the SOC. |
| **Failed** | The run could not finish. **Investigate again** runs it again. |

## Verdicts

| Verdict | Meaning |
| --- | --- |
| **True positive** | Malicious activity, or activity that breaks policy. |
| **False positive** | The rule matched something that is not what it looks for. |
| **Benign true positive** | The activity happened and matches the rule, but it is allowed or expected. |
| **Inconclusive** | The evidence does not support a decision. |

A case without a verdict in the Review Queue means Polaris could not reach one, for example because the model did not answer for an hour. It then never invents one: a person decides.

## What happens after a verdict

| When | Then |
| --- | --- |
| **False positive** or **Benign true positive**, Polaris may close cases of this severity, and the confidence reaches **To close an alert** | The investigation is **Concluded** and its alerts **Closed**. |
| **True positive**, Polaris may escalate cases of this severity, and the confidence reaches **To escalate a threat** | The investigation and its alerts are **Escalated**, and the SOC is notified. |
| The case is a question | It is **Concluded** with its answer. |
| Anything else | The investigation is **Awaiting review**. |

The severity is the highest of what the alerts say and what Polaris judged, so a case is never treated as milder than its alerts.

Before Polaris acts on its own, it checks the verdict against the record of the case. When something does not add up, for example the evidence holds text that tries to give orders, or the summary names an address no evidence contains, it adds a note to the **Record** and the case waits for a person instead. Text planted in a log can stop an automatic close, never an escalation.

What Polaris may decide is set in [Settings](../settings/configure-the-ai-provider.md#set-what-polaris-decides-on-its-own).

## Review decisions

| Button | Result |
| --- | --- |
| **Approve verdict** | The verdict from Polaris becomes final. |
| **Change verdict** or **Set verdict** | Your verdict becomes final, with your reason. |
| **Investigate again** | The case starts from the beginning with your note. |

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

## Requested actions

| State | Meaning |
| --- | --- |
| **Waits for approval** | Somebody asked for a recommended action. Another person decides in **Approvals**. |
| **Approved** | It was approved. |
| **Approved and carried out** | It was approved, and the Atlas playbooks that match it were started, or the decision was written down for a person to carry out. |
| **Rejected** | It was refused. The reason is in **Approvals**. |
| **Expired** | Nobody decided within seven days. |
| **Withdrawn** | The person who asked took it back. |

## Next steps

- [Investigations](../investigations/README.md)
- [Review a verdict](../review-queue/review-a-verdict.md)
- [Error codes](error-codes.md)
