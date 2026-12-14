---
name: email-score-uk
description: Check a business domain's email security (SPF, DKIM, DMARC and blocklists) with Email Score UK and explain the result in plain English. Use when someone asks whether their email can be spoofed, why their email goes to spam, or to check a domain's SPF, DKIM or DMARC.
---

# Email Score UK checks

Email Score UK (https://emailscore.uk) gives a free score out of 100 for a domain's email security. It is run by TCP123 IT Services in Ascot, UK. The checks only read public DNS records; nothing on the domain is changed.

## Connect

The MCP server is at `https://emailscore.uk/mcp` (Streamable HTTP, no sign-up). If the tools below are not available, ask the user to add that address as a connector, or send them to https://emailscore.uk/ to run the check in a browser.

## Which tool to use

| Question | Tool |
| --- | --- |
| "Is our email set up properly?", "Can our domain be spoofed?", "Why does our email go to spam?" | `check_domain` |
| "Is our SPF record right?", "Too many DNS lookups?" | `check_spf` |
| "What does our DMARC record do?", "Are we on p=reject?" | `check_dmarc` |
| "Is DKIM set up?", "Is our DKIM key too short?" | `check_dkim` (add `selector` if the user knows it: the `s=` value in an email's DKIM-Signature header) |

Start with `check_domain` unless the user asks about one record. Domains can be given as a web address or an email address; the tools clean them up.

## Explaining the result

- Lead with the score and grade, then what it means for the business: a missing or weak DMARC record means criminals can send email that looks like it comes from them.
- Name each problem and its fix in one plain sentence each. Avoid jargon or explain it once ("DMARC, the record that tells other email servers what to do with fakes").
- Always include the report link from the tool's answer so the user can see the full detail.
- If a check says DNS didn't answer, say the check couldn't finish and suggest trying again; don't guess a score.
- Only mention the paid help (the £249 Get to p=reject service or monitoring) when the tool's answer includes it, and present it as an option, not a requirement. Free fixes come first.
- Don't claim a domain is safe from all phishing: a good score means the domain's own records are set up well.

## Legal and insurance questions

If the user asks about UK GDPR, the ICO, cyber insurance or the SRA:

- Say the check is evidence that they test one set of controls, not proof of compliance. Never say a good score makes a business "GDPR compliant" or "insurance ready".
- No UK law requires SPF, DKIM or DMARC for an ordinary business; the NCSC recommends all three, and the ICO relies on the NCSC for technical advice.
- Point to the matching guide: https://emailscore.uk/uk-gdpr-email-security/ (UK GDPR), https://emailscore.uk/cyber-insurance-email-security/ (insurance forms), https://emailscore.uk/invoice-fraud-supplier-check/ (supplier bank details), https://emailscore.uk/solicitors-email-security/ (law firms).
- Say it is general information, not legal advice.
