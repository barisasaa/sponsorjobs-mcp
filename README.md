# SponsorJobs MCP server

[SponsorJobs](https://sponsorjobs.co) lists live UK jobs at employers on the Home Office register of licensed sponsors: the employers that can sponsor a Skilled Worker visa. This repository holds the connection files for its public MCP server, so you can ask an AI assistant for visa-sponsor jobs without leaving the chat.

- **Endpoint:** `https://sponsorjobs.co/mcp` (Streamable HTTP)
- **Sign-in:** none. Read-only: it never applies, sends or changes anything.
- **Official MCP Registry:** `co.sponsorjobs/jobs`
- **Setup guide and example prompts:** https://sponsorjobs.co/apps

## Tools

| Tool | What it does |
|---|---|
| `find_jobs` | Live UK jobs at licensed sponsors, each with a visa label ("Sponsorship offered" when the advert itself offers it, "Sponsorable", "In-UK only" and more). Adverts that rule sponsorship out are left out. |
| `get_job` | One job's visa details: the advert's sentence about sponsorship, the likely occupation code and the Skilled Worker salary for it. |
| `check_employer` | Whether an employer is on the register, its rating and routes, and its live jobs. |
| `visa_salary` | The Skilled Worker salary for an occupation, optionally compared with an offer. |
| `new_sponsors` | Employers newly added to the register in the last few days. |

In ChatGPT and Claude the answers come as cards.

## Add it

- **Claude:** Settings → Connectors → Add custom connector, URL `https://sponsorjobs.co/mcp`. As a plugin, this repository adds the same server plus a short skill.
- **Claude Code:** `/plugin install sponsorjobs --marketplace barisasaa/sponsorjobs-mcp`
- **ChatGPT:** search for SponsorJobs in the apps directory.
- **Gemini CLI:** `gemini extensions install https://github.com/barisasaa/sponsorjobs-mcp`
- **Any MCP client:** add `https://sponsorjobs.co/mcp` as a remote (HTTP) server.

## Try asking

- "Find staff nurse jobs with visa sponsorship in Manchester."
- "Is Barchester Healthcare a licensed visa sponsor?"
- "I've been offered £45,000 as a software developer. Is that enough for a Skilled Worker visa?"
- "Which employers joined the sponsor register this week in London?"

## Good to know

Visa labels and occupation codes are our estimate, not immigration advice: the employer chooses the occupation code on the Certificate of Sponsorship. Register data: Home Office, Open Government Licence v3.0. Privacy: https://sponsorjobs.co/privacy. Support: hello@sponsorjobs.co.

The server code itself is not in this repository; this repository only describes and connects to the hosted server.
