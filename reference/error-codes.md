---
description: "Every error code the Polaris routes return, with its HTTP status, meaning and the action that resolves it."
tags: [Polaris, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Error codes

When the Control Plane refuses a Polaris request, the Console shows the code and message it returned. Use this table to find the cause.

## Platform codes

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `UNAUTHENTICATED` | 401 | The session expired or is missing. | Sign in again. |
| `FORBIDDEN` | 403 | Your roles lack the permission the route needs. | See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED` | 403 | No license covers Polaris. | See [Licensing](/docs/platform). |
| `PRODUCT_HARD_LOCKED` | 423 | The Polaris license is hard-locked. | Renew or correct the license. |
| `LICENSE_READ_ONLY` | 423 | A soft lock makes Polaris read-only. | Correct the license. |
| `NOT_FOUND` | 404 | The record does not exist in your realm. | Refresh the view. |
| `CONFLICT` | 409 | The record changed or refuses the change. | Refresh and retry. |
| `VALIDATION_001` | 400 | A field is missing or invalid; the message names it. | Correct the field. |
| `RATE_LIMITED` | 429 | Too many requests. | Wait and retry. |
| `DATABASE_001`, `SERVER_001` | 500 | An internal failure. | Retry; collect the Control Plane log if it persists. |

## SIEM Alerts and entities

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `SIEM_ALERT_STATUS_INVALID` | 400 | The status is not `new`, `triaging`, `investigated`, `escalated`, `closed` or `suppressed`. | Use the Console actions. |
| `SIEM_ALERT_BULK_EMPTY` | 400 | A bulk action named no alert. | Select alerts first. |
| `SIEM_ALERT_BULK_ACTION_INVALID` | 400 | The bulk action is not `close`, `suppress` or `reopen`. | Use the toolbar actions. |
| `ENTITY_VALUE_REQUIRED` | 400 | An entity request has no value. | Open the entity from a link. |

## Investigations and review

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `INVESTIGATION_NOT_REVIEWABLE` | 400 | The investigation is not `awaiting_review`. | Refresh; it may have been decided. |
| `REVIEW_DECISION_INVALID` | 400 | The decision is not `approve`, `override` or `rerun`. | Retry from the Console. |
| `REVIEW_VERDICT_REQUIRED` | 400 | No verdict to approve, or an override without a verdict. | Choose a verdict. |
| `REVIEW_VERDICT_INVALID` | 400 | The verdict is not one of the four verdicts. | Choose a listed verdict. |
| `REVIEW_NOTE_REQUIRED` | 400 | An override has no reason. | Enter why the verdict is wrong. |
| `FEEDBACK_NO_VERDICT` | 400 | The investigation has no verdict to rate. | Wait until it concludes. |
| `FEEDBACK_NOTE_REQUIRED` | 400 | **Disagree** needs an explanation. | Enter the reason. |
| `FEEDBACK_ASSESSMENT_INVALID` | 400 | The assessment is not `agree` or `disagree`. | Retry from the Console. |
| `ASK_QUESTION_REQUIRED` | 400 | The Ask Polaris question is empty. | Enter a question. |
| `ASK_QUESTION_TOO_LONG` | 400 | The question exceeds 500 characters. | Shorten it. |
| `ASK_LLM_NOT_CONFIGURED` | 400 | No AI provider is configured. | Configure one in Settings. |
| `ASK_REQUIRES_DIRECT_PROVIDER` | 400 | The provider is `executor`, which the Control Plane cannot call directly. | Use a direct provider or a Smart LLM pool. |

## Connectors

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | 400 | **Credentials** is not a `secret:` reference. | Store the token in Secrets and enter its reference. |
| `CONNECTOR_KIND_UNSUPPORTED` | 400 | The kind is not compiled, built in or custom. | Choose a kind from the Marketplace. |
| `CONNECTOR_URL_SCHEME_INVALID` | 400 | The base URL is not `http` or `https`. | Correct the URL. |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | 400 | A private or loopback target without **Allow private-network target**. | Enable it for a trusted on-network SIEM. |

## Threat intel, settings and executors

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `INTEL_MANAGED_BY_FORECAST` | 400 | Threat Intel is in Forecast mode; writes belong in Forecast. | Manage indicators in Forecast or switch to local mode. |
| `AI_API_KEY_MUST_BE_REFERENCE` | 400 | The AI API key is not a `secret:` reference. | Enter a secret reference. |
| `COMPUTE_MODE_INVALID` | 400 | The compute mode is not valid. | Choose a listed mode. |
| `EXECUTOR_REQUIRES_NODE_IDENTITY` | 400 | A lease request did not come from an enrolled Node over mutual TLS. | Lease only from executor Nodes. |

## Related

- [Permissions](permissions.md)
- [Investigation and alert states](states.md)
- [Before you begin](../before-you-begin.md)
