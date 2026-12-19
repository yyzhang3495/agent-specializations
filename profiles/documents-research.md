# documents-research

Documents and evidence: office files, known-site extraction, discovery search, media ingestion.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (2)

- **Anthropic document skills** (`anthropic-document-skills`, SKILL.md skills): Create and edit Word, PDF, PowerPoint, and Excel files with official Anthropic skill workflows.
  - Upstream: https://github.com/anthropics/skills
  - Context: low-medium
  - Audit: Scan each selected skill with SkillSpector --no-llm before installing.
- **Firecrawl MCP** (`firecrawl-mcp`, MCP server): Search, scrape, and crawl known websites into clean Markdown or structured data for prospect, competitor, and client research.
  - Upstream: https://github.com/firecrawl/firecrawl-mcp-server
  - Context: high if always enabled: many MCP tools; enable per project, cap crawl/credits
  - Audit: Not a skill. Review MCP tools, API key handling, and crawl limits before enabling.
  - Review command: `npx -y firecrawl-mcp`

## Optional upgrades (2)

- **yt-dlp** (`yt-dlp`, CLI): Ingest owned or licensed media, subtitles, and metadata for analysis or repurposing.
  - Upstream: https://github.com/yt-dlp/yt-dlp
  - Context: none in context; downloads can be large
  - Audit: Not a skill. Review command options and output paths before automation.
  - Review command: `pip install yt-dlp`
- **Exa MCP** (`exa-mcp`, hosted MCP server + bundled skills): Semantic web search and fetch for discovering companies, competitors, articles, and people.
  - Upstream: https://github.com/exa-labs/exa-mcp-server
  - Context: low-medium: hosted search tools
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.

## Workflow notes

Default: Anthropic document skills (link-first, per-folder license) + Firecrawl known-site extraction. Exa optional for discovery; yt-dlp optional for owned/licensed media transcripts.

## Gate

Preserve exact numbers/identifiers. Render and inspect documents before delivery.
