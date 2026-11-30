---
name: oathlayer
description: Verify facts, legal citations and quotes with Oathlayer before relying on them or giving them to the user. Use when an answer contains facts that matter, case citations, statutes, quoted court language or academic references, or when the user asks to check, verify or fact-check something.
---

# Verify with Oathlayer

Oathlayer checks AI output against public and official sources and returns a trust tag and a permanent Doc ID that anyone can look up at https://oathlayer.com/verify.

## When to use it

- Before giving the user an answer whose facts they will rely on (figures, dates, rules, current roles).
- Whenever a draft contains legal citations (cases, statutes, regulations, court rules) or academic references.
- Whenever a draft quotes a court opinion. Put the quoted words in quotation marks followed by the citation, so Oathlayer checks the quote word for word.
- When the user asks to check, verify or fact-check something.

## How to use it

1. Send the claim, citation or quote to the Oathlayer `verify_output` tool.
2. Report the result as Oathlayer gives it: the tag, the Doc ID and the sources. Never change the result or upgrade the tag.
3. If the result is Not Confirmed, Not found, Close but Changed or Not Found in This Case, tell the user plainly and show the correction Oathlayer gives. Do not present the original as checked.
4. Include the Doc ID so the user can confirm the check at https://oathlayer.com/verify.

## The tags

- **Oath Approved**: passed the verification threshold.
- **Supported, Not Confirmed**: backed by sources, but check the key points.
- **Not Confirmed**: no source backed it.
- **Perspectives Apply**: reasonable people may see it differently.
- **Expert Review Advised**: needs specialist knowledge.
- **Clarity Needed**: the question was too unclear to check (no credit used).

Oathlayer uses public and official sources only, not paid legal databases. It checks citations and quotes, not whether a case supports an argument, and it does not give legal advice.
