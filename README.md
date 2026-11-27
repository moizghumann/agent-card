# Agent Card

Given a public business website, Agent Card builds a map of what the site says customers can do, then turns those findings into JSON another application can read. Each finding can point back to a source URL and excerpt. The output keeps gaps visible when a site leaves something unclear.

[Basecamp example](examples/basecamp.json) · [Mailchimp example](examples/mailchimp.json) · [Sweetgreen example](examples/sweetgreen.json)

## How it works

1. [Crawl](src/crawler.js). Fetch a bounded set of public HTML pages, prioritizing pages such as pricing, services and contact. Extract links, forms and page text.
2. [Build the business map](src/businessMap.js). Turn those observations into findings and assign evidence IDs. Keep missing or unclear information alongside what the scanner found.
3. [Generate the card](src/agentCard.js). Translate the business map into capabilities, constraints and questions for follow-up. A detected form or link describes a possible action. The scanner reads the page without taking that action.

The pipeline runs deterministically by default when no API key is configured. With OpenRouter enabled, the model can refine the map and card after evidence collection. [The pipeline](src/analyzeBusinessUrl.js) returns warnings and falls back to deterministic output when refinement fails.

See [architecture](ARCHITECTURE.md), the [business-map schema](schemas/business-map.schema.json), and the [agent-card schema](schemas/agent-card.schema.json). This is a local development tool that reads static HTML. It can miss content that appears only after JavaScript runs.

## Run locally

Use Node.js 20 or later.

```sh
npm ci
npm run dev
```

Open `http://localhost:3000` and enter a public business URL, or use the CLI.

```sh
npm run analyze -- https://basecamp.com
```

For optional model refinement, copy [`.env.example`](.env.example) to `.env` and set `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`.

Run `npm test` for automated checks, `npm run validate` for the full validation workflow, and `npm run generate:examples` to regenerate the example outputs.
