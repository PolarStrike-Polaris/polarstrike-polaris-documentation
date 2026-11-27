---
description: "Reference of Polaris alert statuses, investigation states, verdicts, disposition rules, connector kinds and indicator types."
tags: [Polaris, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Investigation and alert states

This page lists the values Polaris stores and shows, as the Control Plane defines them.

## Alert statuses

| Value | Console label | Set by |
| --- | --- | --- |
| `new` | New | Fetch, or **Reopen** |
| `triaging` | Triaging | An investigation working the alert |
| `investigated` | Investigated | A concluded investigation |
| `escalated` | Escalated | Disposition of a confident true positive |
| `closed` | Closed | **Close** or auto-close |
| `suppressed` | Suppressed | **Suppress** |

## Investigation states

| Value | Console label |
| --- | --- |
| `queued` | Queued |
| `running` | Running |
| `awaiting_review` | Awaiting review (In review on the Overview) |
| `concluded` | Concluded |
| `escalated` | Escalated |
| `failed` | Failed |

## Verdicts

| Value | Console label |
| --- | --- |
| `true_positive` | True positive |
| `false_positive` | False positive |
| `benign_true_positive` | Benign true positive |
| `inconclusive` | Inconclusive |

## Disposition rules

| Condition | Result |
| --- | --- |
| Verdict `false_positive` or `benign_true_positive`, **Auto-close benign verdicts** on, confidence at or above **Auto-close confidence ≥** (default 0.95) | `concluded`, alert closed |
| Verdict `true_positive`, confidence at or above **Auto-escalate true-positive confidence ≥** (default 0.85) | `escalated`, alert escalated, notification raised |
| Any other conclusion | `awaiting_review` |

## Review decisions

| Value | Button |
| --- | --- |
| `approve` | **Approve conclusion** |
| `override` | **Override verdict** |
| `rerun` | **Send back for a fresh run** |

## Connector kinds

`atlas`, `splunk`, `elastic`, `qradar`, `sentinel`, `chronicle`, `sumologic`, `generic-http`, plus custom kinds. See [SIEM Connectors](../siem-connectors/README.md).

## Threat indicator types

`ip`, `domain`, `url`, `hash`, `email`, `user`, `host`, `file`. See [Threat Intel](../threat-intel/README.md).

## Related

- [Investigations](../investigations/README.md)
- [SIEM Alerts](../siem-alerts/README.md)
- [Error codes](error-codes.md)
