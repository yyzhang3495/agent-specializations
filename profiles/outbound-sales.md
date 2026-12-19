# outbound-sales

Prospecting, cold email, verification, sending infrastructure, CRM, follow-up with approval gates.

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

## Optional upgrades (5)

- **Exa MCP** (`exa-mcp`, hosted MCP server + bundled skills): Semantic web search and fetch for discovering companies, competitors, articles, and people.
  - Upstream: https://github.com/exa-labs/exa-mcp-server
  - Context: low-medium: hosted search tools
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
- **Hunter API/MCP** (`hunter`, commercial API + hosted MCP): Find and verify email addresses and enrich company or person data from a known domain.
  - Upstream: https://hunter.io/api
  - Context: none in context; paid credits and personal-data rules
  - Audit: Not a skill. Review MCP tools, API key scope, and data-retention rules before enabling.
- **Instantly API/MCP** (`instantly`, commercial API + hosted MCP): Cold-email campaigns, leads, sending accounts, warmup, Unibox, analytics, webhooks, and scoped API keys.
  - Upstream: https://developer.instantly.ai/api-reference/lead/create-lead
  - Context: none in context; sending infrastructure and compliance cost
  - Audit: Not a skill. Review MCP tools and API key scope before enabling.
- **HubSpot MCP** (`hubspot-mcp`, hosted MCP server): Managed CRM access to contacts, companies, deals, tasks, and notes with OAuth and permission inheritance.
  - Upstream: https://developers.hubspot.com/ai-tools/mcp
  - Context: medium: CRM MCP tools; write access risk
  - Audit: Not a skill. Review OAuth scopes and MCP write tools before enabling.
- **n8n** (`n8n`, workflow automation platform): Webhook, reply-to-CRM, follow-up, content handoff, and approved workflow automation with AI/MCP nodes.
  - Upstream: https://github.com/n8n-io/n8n
  - Context: none in context; credential concentration and ops cost
  - Audit: Not a skill. Review workflow credentials and MCP exposure before enabling.

## Workflow notes

Default: selected marketingskills singles (prospecting, cold-email, sales-enablement) + Firecrawl evidence. Hunter/Instantly/HubSpot/n8n are optional infrastructure, one CRM and one sender only. Harvey/Sellbird is rejected: renamed, AGPL-3.0, DO_NOT_INSTALL.

## Gate

CASL/consent, suppression, sender identity, and human approval before campaign activation. A found email is not consent.
