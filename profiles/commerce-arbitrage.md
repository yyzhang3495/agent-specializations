# commerce-arbitrage

Shopify to Marketplace/Kijiji assisted workflow: product evidence, pricing, listing drafts, approval before posting. No unofficial scraping/posting bots.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (0)

- No default third-party tool. Use the workflow below plus essentials; add optional tools only for a named gap.

## Optional upgrades (4)

- **Playwright MCP** (`playwright-mcp`, MCP server): Automate and verify websites through accessibility snapshots, clicks, forms, extraction, screenshots, and flow tests.
  - Upstream: https://github.com/microsoft/playwright-mcp
  - Context: high if always enabled: large MCP tool surface plus page snapshots. Enable per project.
  - Audit: Not a skill. Review MCP tools and browser profile boundaries before enabling.
  - Review command: `npx -y @playwright/mcp`
- **Firecrawl MCP** (`firecrawl-mcp`, MCP server): Search, scrape, and crawl known websites into clean Markdown or structured data for prospect, competitor, and client research.
  - Upstream: https://github.com/firecrawl/firecrawl-mcp-server
  - Context: high if always enabled: many MCP tools; enable per project, cap crawl/credits
  - Audit: Not a skill. Review MCP tools, API key handling, and crawl limits before enabling.
  - Review command: `npx -y firecrawl-mcp`
- **n8n** (`n8n`, workflow automation platform): Webhook, reply-to-CRM, follow-up, content handoff, and approved workflow automation with AI/MCP nodes.
  - Upstream: https://github.com/n8n-io/n8n
  - Context: none in context; credential concentration and ops cost
  - Audit: Not a skill. Review workflow credentials and MCP exposure before enabling.
- **Shopify Dev MCP / AI Toolkit** (`shopify-dev-mcp`, MCP server): Official Shopify developer docs and Admin GraphQL schema grounding for building store integrations. Does not operate a live store by itself.
  - Upstream: https://github.com/Shopify/shopify-ai-toolkit
  - Context: low: focused developer-docs/schema tools
  - Audit: Not a skill. Review MCP tools and pin version before enabling.
  - Review command: `npx -y @shopify/dev-mcp@latest`

## Workflow notes

Default is assisted workflow, not a bot: product evidence, margin math, listing draft, Alex approval, manual/official posting. Firecrawl optional for public known product pages; Playwright optional for verification in Alex's own session; Shopify Dev MCP optional for building integrations; n8n optional for approved handoffs.

## Gate

No unofficial Marketplace/Kijiji scraping or auto-posting. Meta automated collection/posting outside official APIs risks account restriction. Price, stock, shipping, fees, and returns must be verified before listing.
