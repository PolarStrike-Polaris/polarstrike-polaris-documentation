---
description: "Define a tenant-specific SIEM connector for any HTTP or JSON alert API: authentication, fetch, field mapping, severity and entities."
tags: [Polaris, Marketplace, SIEM Connectors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Build a custom connector

When your alert source is not in the catalog, describe its API in the connector builder. Polaris then polls it like any shipped connector. The definition never holds the credential: the token is a secret reference on each connector instance.

## Before you begin

- `polaris_connectors:manage`: [Permissions](../reference/permissions.md).
- The source's alert API: its path, where the alert records sit in the JSON response, and which field holds the event time. Compare with the shipped definitions in [SIEM Connectors](../siem-connectors/README.md).
- A token stored as a secret for the instance you create afterward: [Secrets](/docs/platform).

## Describe the source

1. In the Polaris navigation, select **Connect** > **Marketplace**, then **Build custom**.
2. Under **Identity**, enter **Kind (slug)**, **Display name**, **Vendor** and **Description**.
3. Under **Authentication**, choose the **Scheme**: **Bearer token**, **API key header** (with **Header name** and **Value prefix**, for example `Authorization` and `ApiKey`) or **None**.
4. Under **Fetch**, set:

| Field | Meaning |
| --- | --- |
| **Method** | **GET** or **POST** |
| **Path** | The alert endpoint |
| **Records path** | Where the records are in the response, for example `hits.hits` |
| **Record root** | The object inside each record, for example `_source` |
| **Time field** | The checkpoint field, for example `created_at` |
| **Time format** | **ISO 8601**, **Epoch seconds** or **Epoch millis** |
| **Query params** | Extra query parameters |

5. Under **Field mapping**, map **External id field**, **Title field**, **Rule name field**, **Description field** and **MITRE field**.
6. Choose the **Severity strategy**:
   - **Label-to-score map**: **Severity field** plus **Label-to-score map (one per line, label:score)**, for example `high:80`.
   - **Numeric (scaled)**: **Severity field** and **Scale ×**.
   - **Static default**: **Default score** only.
7. Under **Entities**, select **Add entity** for each field to extract, with its **Entity kind** and role, for example field `src_ip`, kind IP, role `source`.

## Validate and save

1. Select **Validate**. The builder reports **Definition is valid.** or lists the problems under **Fix these:**.
2. Select **Save connector**. The kind appears under **Custom** in the Marketplace.
3. Open its catalog page and select **Connect** to create an instance with **Base URL** and **Credentials**.

{% hint style="success" %}
The first **Poll now** on the new instance records alerts whose title, rule, severity and entities match your mapping.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `VALIDATION_001` | 400 | The definition failed validation; the message lists each problem. | Fix each listed field. |
| **Validation failed**, **Save failed** | n/a | The request was refused. | Read the code shown with the message. |
| `CONNECTOR_KIND_UNSUPPORTED` | 400 | An instance names a kind that no longer exists. | Recreate the definition or choose another kind. |

## Next steps

- [Connect an external SIEM](../siem-connectors/connect-a-siem.md)
- [Entities](../entities/README.md)
- [ATT&CK Coverage](../attack-coverage/README.md)
