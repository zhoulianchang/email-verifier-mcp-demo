# email-verifier-mcp-demo

Demo code and real run data for the write-up *"Giving my own Actor to Claude as a tool"*, submitted to the Apify Content Program (July 2026, Theme 2 — Your Actor as a tool for AI agents).

This repo is the companion to the article, not a general-purpose project. It shows the full, real pipeline: scrape candidate buyer leads with one Apify Actor, hand the results to Claude with a second Actor exposed as an [Apify MCP server](https://mcp.apify.com) tool, and let the agent verify and reason about them.

The Actor being exposed is [`mxxiv/email-verifier`](https://apify.com/mxxiv/email-verifier), a bulk email verification Actor. Its own source lives in a separate (private, business-related) repository — this repo only contains the MCP integration layer and the run data.

## What's here

- **`.mcp.json`** — the project-scoped MCP server config that pins exactly one Actor as a callable tool (`mxxiv/email-verifier`), instead of exposing the whole Apify Store to the agent.
- **`gmaps_scraper_input.json`** — the input given to [`lukaskrivka/google-maps-with-contact-details`](https://apify.com/lukaskrivka/google-maps-with-contact-details) to scrape candidate buyer leads (email/cold-outreach agencies) from Google Maps.
- **`candidate_emails.json`** — the 23 raw email addresses scraped from 9 businesses, with the source business name, website, and search term.
- **`verified_results.json`** — the same list after Claude called the `email-verifier` MCP tool on each address: normalized email, status (`valid` / `risky` / `invalid`), sub-status, confidence, MX records, and the reasoning field.

**Privacy note:** the scraped businesses' team mailboxes (`info@`, `sales@`, `press@`, etc.) are shown as scraped — these are public "contact us" addresses the businesses list on their own websites. Named-individual addresses beyond one representative example have been replaced with `employeeN@<domain>` placeholders; only `victoria.heyward@sopro.io` is kept as-is, referenced directly in the article as an example of a `valid` result.

## Reproducing this

```bash
# 1. Pin your own Actor as an MCP tool (edit the owner/name)
claude mcp add --transport http apify-email-verifier \
  "https://mcp.apify.com?tools=<owner>/<actor-name>" \
  --scope project

# 2. Approve the new server and authorize via the OAuth prompt it opens
claude

# 3. Ask your agent to verify a batch against the tool
# "Verify each email in candidate_emails.json using the apify-email-verifier
#  tool and save the results to verified_results.json"
```

## Related links

- Article: *(add the published URL once live)*
- Actor used for verification: [apify.com/mxxiv/email-verifier](https://apify.com/mxxiv/email-verifier)
- Actor used for lead scraping: [apify.com/lukaskrivka/google-maps-with-contact-details](https://apify.com/lukaskrivka/google-maps-with-contact-details)
- Apify MCP server docs: [docs.apify.com/integrations/mcp](https://docs.apify.com/integrations/mcp)
