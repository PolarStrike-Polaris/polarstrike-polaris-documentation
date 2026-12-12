---
description: "Look up a Polaris error code from Copy error details: what it means and what to do."
tags: [Polaris, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Error codes

When Polaris refuses a request, the Console explains what failed, gives the service's own sentence and says what to do. It shows no code. **Copy error details** on the error panel puts the code on your clipboard, so you can quote it when you ask for help. This page explains each Polaris code.

The platform's own codes, such as an ended session or a missing permission, are explained in [Error messages and codes](/docs/platform/reference/error-codes.md).

## Codes most refusals use

A question that is too long, a source without a key or a setting outside its limits has no code of its own: the sentence beside the field says what to correct.

| Code | Meaning | What to do |
| --- | --- | --- |
| `VALIDATION_001` | A field is missing or outside its limits. The message names it. | Correct the field and try again. |
| `CONFLICT` | The record changed after your page loaded, or its state does not allow the action. | Reload the page, then repeat the action if it still makes sense. |
| `NOT_FOUND` | The record does not exist in the realm you are working in. | Check the realm in the top bar. |
| `FORBIDDEN` | Your role lacks the permission. | See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED` | No License covers Polaris. | See [Import a license](/docs/platform/administration/import-a-license.md). |
| `LICENSE_READ_ONLY` | The License is in a read-only state. You can read Polaris but not change it. | Renew or correct the License. |
| `PRODUCT_HARD_LOCKED` | The Polaris License is locked. | Renew or correct the License. |

## Alerts and entities

| Code | Meaning | What to do |
| --- | --- | --- |
| `SIEM_ALERT_STATUS_INVALID` | The alert cannot take that status. | Use **Close**, **Suppress** or **Reopen** on the alert. |
| `SIEM_ALERT_BULK_EMPTY` | No alert was selected for an action on several alerts. | Tick at least one alert. |
| `SIEM_ALERT_BULK_ACTION_INVALID` | The action is not one Polaris offers for several alerts. | Use the buttons above the table. |
| `ENTITY_VALUE_REQUIRED` | An entity was opened without a value. | Open the entity from a link or search for it on **Entities**. |

## Investigations and review

| Code | Meaning | What to do |
| --- | --- | --- |
| `INVESTIGATION_NOT_REVIEWABLE` | The investigation no longer waits for review. Someone may have decided already. | Reload the investigation. |
| `REVIEW_DECISION_INVALID` | The review decision is not approve, change or investigate again. | Decide from the investigation page. |
| `REVIEW_VERDICT_REQUIRED` | There is no verdict to approve, or a change names no verdict. | Set a verdict, or investigate again. |
| `REVIEW_VERDICT_INVALID` | The verdict is not one of the four verdicts. | Choose a verdict from the list. |
| `REVIEW_NOTE_REQUIRED` | The decision needs a reason. | Write why. |
| `FEEDBACK_NO_VERDICT` | The investigation has no verdict to rate yet. | Wait until it concludes. |
| `FEEDBACK_NOTE_REQUIRED` | **No** under **Was this verdict right?** needs a reason. | Write why the verdict is wrong. |
| `FEEDBACK_ASSESSMENT_INVALID` | The feedback is neither yes nor no. | Use **Yes** or **No**. |

## Intelligence and recommended actions

| Code | Meaning | What to do |
| --- | --- | --- |
| `POLARIS_SOURCE_NAME_TAKEN` | Another source already has this name. | Give the source another name. |
| `POLARIS_ACTION_UNREADABLE` | The request for a recommended action cannot be read any more, for example after a restore from an older backup. | Reject the request and ask again from the investigation. |

## Connectors

| Code | Meaning | What to do |
| --- | --- | --- |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | **Credentials** holds a raw key instead of a secret from the secret store. | Store the key in Secrets and choose it. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md). |
| `CONNECTOR_KIND_UNSUPPORTED` | The connector kind does not exist, for example a custom connector that was deleted. | Choose a connector from the **Marketplace**. |
| `CONNECTOR_URL_SCHEME_INVALID` | **Base URL** does not start with http or https. | Correct the address. |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | **Base URL** is a private or loopback address and private targets are not allowed. | Tick **Allow private-network target** for a SIEM on your own network. |

## Settings and executors

| Code | Meaning | What to do |
| --- | --- | --- |
| `AI_API_KEY_MUST_BE_REFERENCE` | An older model setting holds a raw key. | Assign a Smart LLM pool instead. |
| `EXECUTOR_REQUIRES_NODE_IDENTITY` | A request for work did not come from an enrolled Node. | Only enrolled executor Nodes take investigations. |

## Next steps

- [Permissions](permissions.md)
- [States and verdicts](states.md)
- [Error messages and codes](/docs/platform/reference/error-codes.md)
