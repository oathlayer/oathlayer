<p align="center">
  <img src="https://oathlayer.com/gate/icon.png" alt="Oathlayer logo" width="96">
</p>

<h1 align="center">Oathlayer</h1>

<p align="center"><strong>Trust Is Everything.</strong><br>Verify AI answers, citations, quotes and agent actions before anyone relies on them.</p>

<p align="center"><a href="https://oathlayer.com">oathlayer.com</a> · <a href="https://oathlayer.com/ask">Ask Oathlayer</a> · <a href="https://oathlayer.com/verify">Verify a Doc ID</a> · <a href="https://oathlayer.com/docs">API Docs</a> · <a href="https://oathlayer.com/pricing">Pricing</a></p>

---

Oathlayer is an independent check on AI. It checks answers against public and official sources, tags each one with how far it can be trusted, and records every check with a permanent **Doc ID** that anyone can look up for free. It works on any topic and with any AI model.

## What Oathlayer does

**Verified answers**
- Every answer is checked against public and official sources and gets one of the Six Pillars of Trust (below).
- Every check gets a Doc ID. Anyone can confirm it at [oathlayer.com/verify](https://oathlayer.com/verify), free, with no account. Each Doc ID also shows the type of plan used (Personal, Business, Agent or Free).
- Questions with several parts, and long stories or scenarios, are split into checkable questions, each with its own tag.
- When a question is unclear, the answer says which question was checked ("Answering: ...").

**Citations and quotes**
- Legal citations for the US, UK and Canada: cases, statutes, regulations and court rules, up to 20 at a time. Academic references in APA and MLA styles.
- Says what is wrong and shows the correct version. Warns when a case is reported overruled, reversed or vacated, or a law repealed.
- **Quote checks:** words in quotation marks before a case citation are checked word for word against the opinion. Any difference is shown, and your text is never changed.

**Documents**
- Paste a document, or upload a PDF or Word file, and every citation, quote and statement in it is checked.
- False statements are marked **Not true**.
- Checks whether each cited source actually supports the sentence it sits with, and marks it **Not supported** when it doesn't.
- One Report ID for the whole document. Anyone with the Report ID can paste the document on the Verify page to see whether it matches what was checked (document fingerprint). Only a code is saved, never the text.

**Compare two documents**
- Paste two versions and see every citation that was changed, added or removed. Free, and nothing is saved.

**Hidden text and prompts aimed at AI**
- When hidden text that could carry instructions for AI is found, the check stops.
- When there are numerous prompts aimed at AI, a person must accept responsibility before the check continues.
- Oathlayer never follows these instructions. This applies on the website, to agents and to the API.
- If Oathlayer stops one of your agents' checks, or finds instructions aimed at AI, we email you that day to let you know. We never keep the text.

**AI Agent Permissions**
- Rules live in Oathlayer, outside the agent, so the agent cannot change or forget them.
- Each action goes ahead, is fact-checked first, or waits for a person. Anything not on the list waits for a person.
- Approvals with Agent Teams, urgency levels (Flash, Immediate, Priority, Routine), email alerts and phone pop-ups.
- **Work checks:** the agent cannot say "done" until it has really done the required steps.
- Every decision is recorded, kept as long as you choose, and can be exported for auditors.

**Memory and safety**
- Verified memory: confirmed facts are reused for free for 30 days.
- Watch: remembered facts are re-checked every week, and you are told if one changes.
- Hidden-instruction check on agent messages.

## The Six Pillars of Trust

| Tag | Meaning |
| --- | --- |
| **Oath Approved** | We trust it. It passed the verification threshold. Use it freely. |
| **Supported, Not Confirmed** | Backed by sources, but not strongly enough for Oath Approved. Likely right, check the key points. |
| **Not Confirmed** | No source backed this answer. It comes from general knowledge. Check it before relying on it. |
| **Perspectives Apply** | A valid answer exists, but reasonable people may see it differently. |
| **Expert Review Advised** | Needs specialist knowledge. An answer is given, but have an expert look at it. |
| **Clarity Needed** | The question is too unclear to check. Ask it again with more detail. |

## Citation and quote results

| Citation | Meaning |
| --- | --- |
| **Confirmed** | Found on trusted legal sites. |
| **Unofficial** | Found, but only on unofficial sites. Check it before relying on it. |
| **Mismatched** | Part of the citation does not match the real case. The correct version is shown. |
| **Not found** | Cannot be found in available sources. |

| Quote | Meaning |
| --- | --- |
| **Found Word for Word** | The quoted words appear exactly in the opinion. |
| **Close but Changed** | Each difference is listed, with the real wording below. |
| **Not Found in This Case** | The opinion was found, but it does not contain these words. |
| **Could Not Be Checked** | No free copy of the opinion could be opened. Oathlayer says why. |
| **Found, Syllabus Point Mismatched** | The words are in the opinion, but under a different syllabus point than the one given. |

To check whether a source supports a statement, ask Oathlayer directly, for example: "Does [source] support the proposition that [statement]?"

## Ways to use it

- **Ask Oathlayer** at [oathlayer.com/ask](https://oathlayer.com/ask). No programming needed.
- **Claude connector:** add `https://mcp.oathlayer.com` in Claude and sign in. No API key to copy.
- **Claude Code plugin** (this repository):
  ```
  /plugin marketplace add oathlayer/oathlayer
  /plugin install oathlayer@oathlayer
  ```
- **Claude Code hooks** for AI Agent Permissions and Work checks: see [oathlayer.com/docs](https://oathlayer.com/docs).
- **API** for any app or agent: [oathlayer.com/docs](https://oathlayer.com/docs). Call `/api/gate` before an action and `/api/gate/finish` when a task is done.
- Using another AI tool? Email [support@oathlayer.com](mailto:support@oathlayer.com).

## Links to Oathlayer in results

When it helps, results may end by pointing to Oathlayer's own website, for example Check a document ([oathlayer.com/ask](https://oathlayer.com/ask)) for whole documents, or AI Agent Permissions ([oathlayer.com/docs](https://oathlayer.com/docs)). These are part of Oathlayer's own paid service. Results never carry affiliate links or advertising for anyone else.

## Pricing

One completed check uses one credit. No credit is used for Clarity Needed or when no Doc ID is produced. Checking any Doc ID is always free. Annual plans get 2 months free.

| Plan | Price | Credits per month |
| --- | --- | --- |
| Personal | $19 / month | 150 |
| Students | $39 / month | 500 |
| Academics, Writers, Researchers | $79 / month | 1,000 |
| Professional | $149 / month | 2,500 |
| Team (principal + 10 users) | $449 / month | 8,000 |
| Heavy use / AI agents (principal + 25 users) | $999 / month | 18,000 |
| Developers: Light / Medium / Heavy | $149 / $449 / $999 per month | 2,500 / 8,000 / 18,000 |

**Top-ups:** $29 for 300 credits, $99 for 1,200 credits, $249 for 3,500 credits. Monthly credits are used first; top-up credits are kept for up to 12 months.

**Free trial:** 5 free credits, no card needed. Start at [oathlayer.com/signup](https://oathlayer.com/signup).

Full details: [oathlayer.com/pricing](https://oathlayer.com/pricing)

## Contact

[oathlayer.com/contact](https://oathlayer.com/contact) · [support@oathlayer.com](mailto:support@oathlayer.com) · [Privacy Policy](https://oathlayer.com/privacy-policy) · [Terms of Service](https://oathlayer.com/terms-of-service)

The plugin files in this repository are released under the MIT license. The Oathlayer service is governed by its Terms of Service.
