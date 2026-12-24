# engineering

Build software: process, docs, code search, GitHub, vendor APIs, automation glue.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (3)

- **Superpowers selective process skills** (`superpowers-selective`, plugin / SKILL.md skills): Planning, systematic debugging, test-driven development, verification before completion, and code-review discipline.
  - Upstream: https://github.com/obra/superpowers
  - Context: low-medium
  - Audit: Scan each selected skill and hook with SkillSpector --no-llm before installing.
- **Context7** (`context7`, MCP server + CLI + optional skill): Fetch version-specific library documentation and examples during coding.
  - Upstream: https://github.com/upstash/context7
  - Context: medium: MCP tool descriptions; docs fetched on demand
  - Audit: Not a skill by default. Review MCP configuration and optional skill before enabling.
  - Review command: `npx ctx7 setup`
- **GitHub MCP Server** (`github-mcp`, MCP server): Repositories, code search, issues, pull requests, Actions, and security alerts through GitHub's official MCP server.
  - Upstream: https://github.com/github/github-mcp-server
  - Context: high if all toolsets enabled; trim toolsets and token scope
  - Audit: Not a skill. Review toolsets and token scope before enabling.

## Optional upgrades (13)

- **Playwright MCP** (`playwright-mcp`, MCP server): Automate and verify websites through accessibility snapshots, clicks, forms, extraction, screenshots, and flow tests.
  - Upstream: https://github.com/microsoft/playwright-mcp
  - Context: high if always enabled: large MCP tool surface plus page snapshots. Enable per project.
  - Audit: Not a skill. Review MCP tools and browser profile boundaries before enabling.
  - Review command: `npx -y @playwright/mcp`
- **Serena** (`serena`, MCP toolkit): Symbol-level code retrieval, references, overview, and editing through language servers.
  - Upstream: https://github.com/oraios/serena
  - Context: high: large MCP tool surface; project-scope and trim tools
  - Audit: Not a skill. Review MCP configuration before enabling.
  - Review command: `uv tool install -p 3.13 serena-agent`
- **Promptfoo** (`promptfoo`, CLI/library): Repeatable prompt, model, trajectory, and red-team evaluations in local or CI workflows.
  - Upstream: https://github.com/promptfoo/promptfoo
  - Context: none until evals run; provider calls cost tokens/money
  - Audit: Not a skill. Review provider configuration before running evals with private prompts.
  - Review command: `npm install -g promptfoo`
- **Skill Loop (Nate Herk)** (`skill-loop`, SKILL.md skill (gated download)): Optimize an existing skill by tracing a run for wasted actions, editing a copy, and blind-judging old vs new output on quality, time, and cost before promoting the copy.
  - Upstream: https://www.instagram.com/reel/DhToLM0BGVD/
  - Context: low until a loop runs; loop runs cost tokens/time
  - Audit: Not downloaded or scanned yet. SkillSpector --no-llm scan required before any install.
- **CLI-Anything** (`cli-anything`, CLI generator + registry): Generate agent-callable CLI wrappers around software with native automation APIs, JSON output, tests, and generated skills.
  - Upstream: https://github.com/HKUDS/CLI-Anything
  - Context: medium: generated CLI/skill must be reviewed; generation costs tokens
  - Audit: Review generated code and scan generated skills with SkillSpector --no-llm before use.
- **Firecrawl MCP** (`firecrawl-mcp`, MCP server): Search, scrape, and crawl known websites into clean Markdown or structured data for prospect, competitor, and client research.
  - Upstream: https://github.com/firecrawl/firecrawl-mcp-server
  - Context: high if always enabled: many MCP tools; enable per project, cap crawl/credits
  - Audit: Not a skill. Review MCP tools, API key handling, and crawl limits before enabling.
  - Review command: `npx -y firecrawl-mcp`
- **Exa MCP** (`exa-mcp`, hosted MCP server + bundled skills): Semantic web search and fetch for discovering companies, competitors, articles, and people.
  - Upstream: https://github.com/exa-labs/exa-mcp-server
  - Context: low-medium: hosted search tools
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
- **Vercel React and web design skills** (`vercel-web-skills`, SKILL.md skills): React/Next.js performance rules and web UI, accessibility, and UX audit guidance from Vercel.
  - Upstream: https://github.com/vercel-labs/agent-skills
  - Context: low-medium
  - Audit: Alex waived audit only for Vercel find-skills. Scan these selected skills with SkillSpector --no-llm before installing unless he extends the waiver.
  - Review command: `npx skills add vercel-labs/agent-skills --skill react-best-practices`
- **n8n** (`n8n`, workflow automation platform): Webhook, reply-to-CRM, follow-up, content handoff, and approved workflow automation with AI/MCP nodes.
  - Upstream: https://github.com/n8n-io/n8n
  - Context: none in context; credential concentration and ops cost
  - Audit: Not a skill. Review workflow credentials and MCP exposure before enabling.
- **Chrome DevTools MCP** (`chrome-devtools-mcp`, MCP server + CLI + bundled skills): Performance traces, LCP, console, network, memory leaks, accessibility, cookies, and auth debugging in Chrome.
  - Upstream: https://github.com/ChromeDevTools/chrome-devtools-mcp
  - Context: high if always enabled; enable for debugging sessions only
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
  - Review command: `npx -y chrome-devtools-mcp@latest --no-usage-statistics --no-performance-crux`
- **wshobson selective skills** (`wshobson-selective`, catalog / plugin marketplace): Selective singles such as code-review-excellence, e2e-testing-patterns, sql-optimization-patterns, python-testing-patterns, and git-advanced-workflows.
  - Upstream: https://github.com/wshobson/agents
  - Context: low-medium
  - Audit: Scan each selected skill with SkillSpector --no-llm before installing.
  - Review command: `npx skills add wshobson/agents --skill code-review-excellence`
- **Google Gemini API skill** (`google-gemini-skill`, SKILL.md skill): Build with Gemini API using Google's official skill guidance.
  - Upstream: https://github.com/google-gemini/gemini-skills
  - Context: low-medium
  - Audit: Scan with SkillSpector --no-llm before installing.
  - Review command: `npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global`
- **Shopify Dev MCP / AI Toolkit** (`shopify-dev-mcp`, MCP server): Official Shopify developer docs and Admin GraphQL schema grounding for building store integrations. Does not operate a live store by itself.
  - Upstream: https://github.com/Shopify/shopify-ai-toolkit
  - Context: low: focused developer-docs/schema tools
  - Audit: Not a skill. Review MCP tools and pin version before enabling.
  - Review command: `npx -y @shopify/dev-mcp@latest`

## Workflow notes

Default: Superpowers selected process skills + Context7 + GitHub MCP with trimmed toolsets. Optional items are grouped by gap: Serena for large-codebase symbols, Chrome DevTools for browser debugging, CLI-Anything for software with native automation APIs, Gemini skill for Google APIs, wshobson singles, n8n glue, Vercel web skills for React/web.

## Gate

Many readers, one writer per worktree. Tests/build/screenshot evidence before completion claims.
