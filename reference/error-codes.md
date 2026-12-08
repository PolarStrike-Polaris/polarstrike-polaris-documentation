---
description: "Look up a Polaris error code from Copy error details: what it means and what to do."
tags: [Polaris, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Error codes

When Polaris refuses a request, the Console explains what failed, gives the service's own sentence and says what to do. It shows no code. **Copy error details** on the error panel puts the code on your clipboard, so you can quote it when you ask for help. This page explains each Polaris code.

The platform's own codes, such as an ended session or a missing permission, are explained in [Error messages and codes](/docs/platform/reference/error-codes.md).

## Codes most refusals use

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
| `REVIEW_DECISION_INVALID` | The review decision is not approve, override or send back. | Decide from the investigation page. |
| `REVIEW_VERDICT_REQUIRED` | There is no verdict to approve, or an override has no verdict. | Override with a verdict, or send it back. |
| `REVIEW_VERDICT_INVALID` | The verdict is not one of the four verdicts. | Choose a verdict from the list. |
| `REVIEW_NOTE_REQUIRED` | The decision needs a reason. | Write why. |
| `FEEDBACK_NO_VERDICT` | The investigation has no verdict to rate yet. | Wait until it concludes. |
| `FEEDBACK_NOTE_REQUIRED` | **Disagree** needs a reason. | Write why the verdict is wrong. |
| `FEEDBACK_ASSESSMENT_INVALID` | The feedback is neither agree nor disagree. | Use **Agree** or **Disagree**. |
| `ASK_QUESTION_REQUIRED` | The question to Polaris is empty. | Write a question. |
| `ASK_QUESTION_TOO_LONG` | The question is longer than 500 characters. | Shorten it. |
| `ASK_LLM_NOT_CONFIGURED` | Polaris has no model to answer with. | Assign a model pool. See [Choose the model Polaris uses](../settings/configure-the-ai-provider.md). |
| `ASK_REQUIRES_DIRECT_PROVIDER` | The model setting sends the work to executor Nodes, which cannot answer questions. | Assign a model pool the Control Plane can reach. See [Choose the model Polaris uses](../settings/configure-the-ai-provider.md). |

## Connectors

| Code | Meaning | What to do |
| --- | --- | --- |
| `CONNECTOR_CREDENTIALS_MUST_BE_REFERENCE` | **Credentials** holds a raw key instead of a secret from the secret store. | Store the key in Secrets and choose it. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md). |
| `CONNECTOR_KIND_UNSUPPORTED` | The connector kind does not exist, for example a custom connector that was deleted. | Choose a connector from the **Marketplace**. |
| `CONNECTOR_URL_SCHEME_INVALID` | **Base URL** does not start with http or https. | Correct the address. |
| `CONNECTOR_URL_PRIVATE_BLOCKED` | **Base URL** is a private or loopback address and private targets are not allowed. | Tick **Allow private-network target** for a SIEM on your own network. |

## Threat intelligence, settings and executors

| Code | Meaning | What to do |
| --- | --- | --- |
| `INTEL_MANAGED_BY_FORECAST` | Forecast manages the indicators, so Polaris does not add or revoke them. | Manage them in Forecast, or let analysts manage them in Polaris. See [Threat Intel](../threat-intel/README.md). |
| `INTEL_INDICATOR_EXISTS` | The realm already holds an indicator with that type and value. | Find it in the list instead. |
| `AI_API_KEY_MUST_BE_REFERENCE` | An older model setting holds a raw key. | Assign a Smart LLM pool instead. |
| `COMPUTE_MODE_INVALID` | **Runs on** has a value Polaris does not know. | Choose a listed value. |
| `EXECUTOR_REQUIRES_NODE_IDENTITY` | A request for work did not come from an enrolled Node. | Only enrolled executor Nodes take investigations. |
| `EXECUTOR_STEP_CAP_REACHED` | An executor Node asked for more evidence than **Searches per investigation** allows. | Raise the limit in **Settings** if investigations need more. |
| `EXECUTOR_CONCLUSION_INVALID` | An executor Node sent a verdict Polaris could not accept. The investigation waits for review. | Check the model on the Node. |

## Next steps

- [Permissions](permissions.md)
- [States and verdicts](states.md)
- [Error messages and codes](/docs/platform/reference/error-codes.md)
