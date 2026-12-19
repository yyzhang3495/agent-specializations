# marketing

Positioning, copy, CRO, SEO/local SEO, competitor and market evidence.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (2)

- **marketingskills selective set** (`marketingskills-selective`, SKILL.md skills catalog): Product marketing context, copywriting, CRO, SEO audit, cold email, social, video, content strategy, prospecting, sales enablement, competitor profiling, and AI SEO.
  - Upstream: https://github.com/coreyhaines31/marketingskills
  - Context: low-medium
  - Audit: Scan each new or updated skill with SkillSpector --no-llm before installing. Prior local scan flagged the marketingskills group CAUTION, so review findings per skill.
  - Review command: `npx skills add coreyhaines31/marketingskills --skill product-marketing`
- **Firecrawl MCP** (`firecrawl-mcp`, MCP server): Search, scrape, and crawl known websites into clean Markdown or structured data for prospect, competitor, and client research.
  - Upstream: https://github.com/firecrawl/firecrawl-mcp-server
  - Context: high if always enabled: many MCP tools; enable per project, cap crawl/credits
  - Audit: Not a skill. Review MCP tools, API key handling, and crawl limits before enabling.
  - Review command: `npx -y firecrawl-mcp`

## Optional upgrades (4)

- **Local SEO skill** (`seo-local`, SKILL.md skill): Audit Google Business Profile, NAP consistency, citations, reviews, local schema, location pages, and multi-location structure.
  - Upstream: https://github.com/AgriciDaniel/claude-seo
  - Context: low-medium
  - Audit: Scan with SkillSpector --no-llm before installing or updating.
- **DataForSEO MCP** (`dataforseo-mcp`, MCP server + CLI): Live SERP, keyword, backlink, on-page, domain, AI-optimization, and business-data API calls for SEO work.
  - Upstream: https://github.com/dataforseo/mcp-server-typescript
  - Context: medium: MCP tools plus paid API calls
  - Audit: Not a skill. Review MCP tools and API key scope before enabling.
  - Review command: `npx dataforseo-mcp-server@latest`
- **Exa MCP** (`exa-mcp`, hosted MCP server + bundled skills): Semantic web search and fetch for discovering companies, competitors, articles, and people.
  - Upstream: https://github.com/exa-labs/exa-mcp-server
  - Context: low-medium: hosted search tools
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
- **Vercel React and web design skills** (`vercel-web-skills`, SKILL.md skills): React/Next.js performance rules and web UI, accessibility, and UX audit guidance from Vercel.
  - Upstream: https://github.com/vercel-labs/agent-skills
  - Context: low-medium
  - Audit: Alex waived audit only for Vercel find-skills. Scan these selected skills with SkillSpector --no-llm before installing unless he extends the waiver.
  - Review command: `npx skills add vercel-labs/agent-skills --skill react-best-practices`

## Workflow notes

Default: selected marketingskills singles (product-marketing first, then copywriting/cro/seo-audit as needed) + Firecrawl for known-site evidence. Exa is discovery alternative; DataForSEO only when live SERP data changes the decision; seo-local only for local-business audits after CAUTION review.

## Gate

Claims need sources. Do not invent prices, reviews, rankings, or customer proof.
