---
description: "Start a Polaris investigation yourself: about one user, host or address, about several alerts together, about a question, or further into a finished case."
tags: [Polaris, Investigations]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Start an investigation

Polaris investigates the alerts it brings in by itself. Start an investigation yourself when you want to know something no alert asks: what a user did last week, whether twelve alerts are one attack, or whether anyone copied a large amount of data out.

| You want to look into | Start from |
| --- | --- |
| One user, host, address, domain, file or other value | **Start investigation** on **Investigations**, or **Investigate** on the entity's page |
| A question | **Start investigation** on **Investigations** |
| Several alerts as one case | **Investigate together** on **SIEM Alerts** |
| Alerts that have no investigation yet | **Investigate each** on **SIEM Alerts** |
| More about a finished case | **Look into it further** on the investigation |

## Start from a value or a question

On **Investigations**, select **Start investigation**.

<figure><picture><source srcset="../.gitbook/assets/polaris-investigations-start-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-investigations-start.webp" alt="The Start an investigation sheet with what it is about, the type and the value of a host, a question, how far back to look and the Start button"></picture><figcaption><p>Start an investigation</p></figcaption></figure>

1. **About**: choose **One user, host or other value**, or **A question**.
2. **Type**: what the value is, for example **Host**. A question has no type and no value.
3. **Value**: the user, host, address, domain or file to look into, for example `FIN-WS-017`.
4. **Question**: what you want to know. Beside a value it is optional. Write it as you would ask a colleague, for example "Did anyone copy a large amount of data out last week?". A question may have up to 2,000 characters.
5. **How far back to look**: the period, from the last 24 hours to the last 90 days. The last 7 days is chosen for you.
6. **Start** opens the investigation, which shows each step as it happens.

## Investigate several alerts together

1. On **SIEM Alerts**, tick the alerts that could belong together.
2. Select **Investigate together**. You may add a question, such as "Is this one attack, or several things that look alike?".
3. Select **Start**.

Polaris treats the alerts as one case with one verdict. It looks for what connects them: the same users, hosts and addresses, the order they happened in and the techniques they show. The investigation each alert had before stays as it is.

**Investigate each** opens a case of its own for every ticked alert that has none yet.

## Look further into a finished case

Open the investigation and select **Look into it further**. Polaris opens a new case about the same alerts and knows what the first one found. Add a question to say what is still open, for example "Did the same account reach any other server?".

## What happens to its result

A case you start is worked on like any other, and you read it the same way. Two things differ:

- A question has nothing to decide about. It ends with its answer and does not wait in the **Review Queue**.
- Someone is waiting for it, so a case you start goes ahead of every alert with a severity under 60.

## Who can do what

| Action | Permission |
| --- | --- |
| Start an investigation | `polaris_investigations:manage` |
| Read it | `polaris_investigations:read` |

Polaris looks only where the realm's own alerts, Telemetry and intelligence are. An investigation never reads another realm.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Start** cannot be selected | The value or the question is missing, or the question is too long. | Point at the button to read what is missing. |
| The investigation stays **Queued** | Other cases start first, or the model does not answer. | Select **Open the queue** on the investigation. See [Watch the queue](README.md#watch-the-queue). |
| The verdict is **Inconclusive** | There was too little to judge in the period you chose. | Read **Still unknown**, then start again with a longer period or a narrower question. |

## Next steps

- [Read an investigation](read-an-investigation.md)
- [Ask Polaris about an investigation](ask-polaris.md)
- [SIEM Alerts](../siem-alerts/README.md)
- [Entities](../entities/README.md)
