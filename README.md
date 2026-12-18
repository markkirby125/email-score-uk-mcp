# Email Score UK: a free DMARC MCP server

[![mcptry](https://mcptry.com/badge/uk.emailscore/email-score-uk)](https://mcptry.com/servers/uk.emailscore/email-score-uk)

<!-- mcp-name: uk.emailscore/email-score-uk -->

A free DMARC MCP server for Claude, ChatGPT, Cursor and other MCP clients. Ask your assistant about any domain and [Email Score UK](https://emailscore.uk/) scores its SPF, DKIM and DMARC out of 100, checks two blocklists and says what to fix. It's hosted, so there's nothing to install, and there's no sign-up or API key.

This repository holds:

- the address of the hosted server: `https://emailscore.uk/mcp`
- a skill that tells an assistant when to use each tool and how to explain the result in plain English: [`skills/email-score-uk/SKILL.md`](skills/email-score-uk/SKILL.md)
- a Claude Code plugin that installs both
- [`server.json`](server.json) for the official MCP Registry

## Tools

All four tools only read public DNS records. Nothing on the domain is changed and no email is sent.

| Tool | What it does |
| --- | --- |
| `check_domain` | Scores SPF, DKIM and DMARC out of 100 with a grade, checks the Barracuda and SpamCop blocklists, and says what to fix |
| `check_spf` | Reads the SPF record line by line, follows every include and counts DNS lookups against the limit of 10 (RFC 7208) |
| `check_dmarc` | Explains the DMARC policy, reporting addresses and every tag, including the RFC 9989 changes |
| `check_dkim` | Finds DKIM keys at common selectors, or at a selector you give, with key type and RSA size (RFC 8301) |

Every answer ends with a link to the full report on emailscore.uk, so you can check the detail or send it to whoever looks after your DNS.

## Connect

**Claude Code** (plugin with the skill and the server):

```
/plugin marketplace add markkirby125/email-score-uk-mcp
/plugin install email-score-uk@email-score-uk
```

Or the server alone:

```
claude mcp add --transport http emailscore-uk https://emailscore.uk/mcp
```

**Claude (web, desktop, mobile):** add a custom connector in Settings, under Connectors, with the address `https://emailscore.uk/mcp`.

**ChatGPT:** where your plan allows custom connectors (MCP), add a connector with the same address.

**Cursor** (`.cursor/mcp.json`):

```json
{ "mcpServers": { "emailscore-uk": { "url": "https://emailscore.uk/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "emailscore-uk": { "type": "http", "url": "https://emailscore.uk/mcp" } } }
```

## Things to ask

- "Check the email security for yourbusiness.co.uk."
- "Can someone send email pretending to be us? Our domain is yourbusiness.co.uk."
- "Why might our invoices be going to spam?"
- "Does our SPF record have too many lookups?"
- "Are we on p=reject yet, and if not, what's stopping us?"
- "Check these five supplier domains and tell me which could be faked."

The last one is worth doing before you change a supplier's bank details: if their domain has no DMARC policy, anyone can send email that looks like it came from them.

## Questions

**Is it really free?** Yes. The checks are free on the website and through the MCP server. Email Score UK is paid for by optional monitoring and a fixed-price setup service, which an answer only mentions when a domain scores low.

**Do I need an account or API key?** No. Add the address and ask.

**Does it read my DMARC reports?** No. It checks the records anyone can see in DNS. Reading aggregate reports needs access to your mailbox, which this server doesn't ask for.

**Is it only for UK domains?** No, it checks any domain. The plain-English explanations and the guides on the site are written with UK businesses in mind.

## Limits

- 30 requests a minute per address. Assistants such as Claude and ChatGPT call from shared servers, so this is set high.
- 2,000 checks a day across all assistants. If it is reached, the tools say so and [the website](https://emailscore.uk/) still works.
- The same check on the same domain within 10 minutes is answered from cache.

## Privacy

For each check, Email Score UK logs the domain, which tool ran and the name the assistant gives for itself, to count use. Nothing about the person using the assistant is received. See the [privacy page](https://emailscore.uk/privacy/).

## About

Email Score UK is built and run by Paul Kirby, who runs TCP123 IT Services in Ascot and has worked in IT for more than 25 years. More on [how the score works](https://emailscore.uk/methodology/) and [who's behind it](https://emailscore.uk/about/).

The skill and configuration in this repository are under the [MIT licence](LICENSE). The hosted service is covered by the Email Score UK [terms](https://emailscore.uk/terms/).
