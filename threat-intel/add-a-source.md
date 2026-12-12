---
description: "Add a feed or a lookup service Polaris investigations may ask: what each source answers and receives, how to connect and check it, and which cases may use it."
tags: [Polaris, Intelligence]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Add a source

A source is something investigations may ask about the addresses, domains, files and links they come across. You add each one yourself, so nothing leaves your deployment that you did not choose.

## Before you begin

- `polaris_connectors:manage`. See [Permissions](../reference/permissions.md).
- The key of the service, when it needs one. Polaris keeps it encrypted in the secret store. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).
- A way out to the source from the Control Plane. Lookups always run on the Control Plane, also when executor Nodes call the model.

## Add it

1. On **Intelligence**, select **Add source**.
2. Under **What to add**, choose the kind. The line above says what it is for.
3. For **List or feed file**, choose a known list under **Start from**, or **Your own address**.
4. Fill in **Connection**, as far as the source needs it:
   - **Address**: where the server or the file is. For **DNS**, **Name server** may stay empty to use the name servers of the Control Plane.
   - **Key**: choose a stored one, or create it there. The link beside it opens the page where the service gives out keys.
   - **Read every**: how often a feed is read, from five minutes to a week.
   - **It is on an internal network**: turn it on for a server of your own. Without it, Polaris refuses addresses inside your network.
   - **Verify its certificate**: keep it on. Add your own certificate authority to the platform instead of turning it off.
5. Under **Use**, choose who may ask it and how much it counts. See [Choose which cases use it](#choose-which-cases-use-it).
6. Select **Check source**. Polaris asks the source as you entered it and shows what it answers, such as the first values of a feed or the collections of a TAXII server. Nothing is saved yet.
7. Select **Add source**. A feed is read at once.

The sheet after **Check source**, for a list of your own:

<figure><picture><source srcset="../.gitbook/assets/polaris-intel-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/polaris-intel-source.webp" alt="The Add source sheet with which cases use the source, its reliability, the answer of Check source with the first values of the list, and the Add source button"></picture><figcaption><p>Add a source, checked before it is saved</p></figcaption></figure>

1. **Severity of the case** keeps the source for the cases that are worth it.
2. **Reliability** is how far you trust it.
3. **Check source** asks it now. You can select it again after each change.
4. **First values** shows a few of the values the list holds, as Polaris recognized them.
5. **Add source** saves it.

## Choose which cases use it

| Field | What it does |
| --- | --- |
| **Used for** | **Cases about alerts**, **Cases about one user, host or address**, **Questions**, or any of them. |
| **Severity of the case** | Keeps the source for the cases that are worth it, for example **High and higher** for a service that counts every lookup. |
| **Reliability** | From 0 to 100, how far you trust it. Polaris weighs an answer with it, so a verdict that rests on less reliable sources is less sure. |
| **Days a value with no end date counts** | For a feed. Most addresses change hands within weeks, so old values mislead. |
| **Use this source** | Off keeps it saved, but not read or asked. |

## What each source answers

Feeds are read on a schedule, and what they hold is compared with every alert:

| Source | What it is | Key |
| --- | --- | --- |
| **TAXII 2.1 server** | STIX indicators from a TAXII server, one collection or all of them. | As the server asks |
| **MISP** | The attributes a MISP instance marks for detection. | Yes |
| **List or feed file** | A file at an address: plain text, CSV, JSON, STIX, MISP or RSS. Known lists to start from: Feodo Tracker, OpenPhish, Spamhaus DROP and blocklist.de. | As the server asks |

Lookups are asked while a case runs:

| Source | What it answers | What it receives | Key |
| --- | --- | --- | --- |
| **DNS** | Records of every type, the names of an address, the email protection of a domain, the network and country of an address | The names and addresses, at your name server | No |
| **Registration records** | Who registered a domain, an address or a network, and when | The domain, address or network, at the registry that holds it | No |
| **Direct visits** | The certificate of a server, where a link leads, the text of a page | A visit from your own address, which whoever runs the server can see | No |
| **crt.sh** | Every public certificate issued for a domain | The domain | No |
| **Vulnerability records** | What a CVE is, whether it is exploited and how likely that is | The CVE number | Optional |
| **VirusTotal** | What security products say about a file, an address, a domain or a link | The hash, address, domain or link, never a file | Yes |
| **AbuseIPDB** | Abuse others reported for an address | The address | Yes |
| **GreyNoise** | Whether an address scans the whole internet or belongs to a known service | The address | Yes |
| **abuse.ch** | Malware files, command servers and malware links | The hash, address, domain or link | Yes |
| **IPinfo** | City, network and operator of an address | The address | Yes |
| **Brave Search**, **Tavily** | A search of the internet | The words of the search | Yes |
| **SearXNG** | A search of the internet through a server you run | The words of the search, at your own server | As the server asks |

{% hint style="warning" %}
**Direct visits** connect to the server a case is about. Whoever runs it can see that your deployment looked. Leave it out when your rules forbid that, or limit it to severe cases.
{% endhint %}

## What Polaris protects

- A lookup only names things the case already contains, so a text an attacker wrote cannot make Polaris carry data out.
- A search of the internet that names one of your users, hosts or domains is not sent.
- Addresses inside your network are never asked about outside, and a link is never followed into your network.
- Scripts of a page never run, and files are never downloaded to be opened.
- What comes back is data. An instruction inside a web page or a feed is shown to you as a warning and followed by nobody.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Add source** cannot be selected and names a field | Something is missing or not valid. | Correct the field. |
| **Check source** says the address is inside your network | The name points to an internal address. | If that is right, turn on **It is on an internal network**. |
| The check says the key was refused | The key is wrong, has ended, or does not cover this service. | Create a new key at the service and store it. |
| The check works, but the source fails later | The service limits how often it may be asked. | Polaris waits and tries again. Raise **Severity of the case** to ask it less, or get a key with a higher limit. |
| A message that another source has this name | Two sources may not share a name. | Give it another name. |

## Next steps

- [Intelligence](README.md)
- [Add your own values](add-an-indicator.md)
- [Read an investigation](../investigations/read-an-investigation.md)
