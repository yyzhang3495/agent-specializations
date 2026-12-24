# content-outbound

Publish and operate: scheduling, posting package, comments, polls, stories, account warming within platform rules, analytics feedback.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (1)

- **marketingskills selective set** (`marketingskills-selective`, SKILL.md skills catalog): Product marketing context, copywriting, CRO, SEO audit, cold email, social, video, content strategy, prospecting, sales enablement, competitor profiling, and AI SEO.
  - Upstream: https://github.com/coreyhaines31/marketingskills
  - Context: low-medium
  - Audit: Scan each new or updated skill with SkillSpector --no-llm before installing. Prior local scan flagged the marketingskills group CAUTION, so review findings per skill.
  - Review command: `npx skills add coreyhaines31/marketingskills --skill product-marketing`

## Optional upgrades (4)

- **YouTube Agent Skill (selective singles)** (`youtube-agent-skill-selective`, SKILL.md skills catalog, MIT): YouTube calendar, comments, and analytics singles for publishing feedback.
  - Upstream: https://github.com/Jakeschincariol/youtube-agent-skill
  - Context: low per single; high if bulk installed
  - Audit: Pick singles only, scan each with SkillSpector --no-llm. It does not publish; posting stays under this profile's gate.

- **Playwright MCP** (`playwright-mcp`, MCP server): Automate and verify websites through accessibility snapshots, clicks, forms, extraction, screenshots, and flow tests.
  - Upstream: https://github.com/microsoft/playwright-mcp
  - Context: high if always enabled: large MCP tool surface plus page snapshots. Enable per project.
  - Audit: Not a skill. Review MCP tools and browser profile boundaries before enabling.
  - Review command: `npx -y @playwright/mcp`
- **Postiz** (`postiz`, social scheduler + API + CLI + MCP): Schedule and manage social posts across major networks through API, CLI, or MCP.
  - Upstream: https://github.com/gitroomhq/postiz-app
  - Context: none in context; self-hosting/ops cost
  - Audit: Not a skill. Review OAuth scopes, MCP tools, and publishing approvals before connecting accounts.
- **n8n** (`n8n`, workflow automation platform): Webhook, reply-to-CRM, follow-up, content handoff, and approved workflow automation with AI/MCP nodes.
  - Upstream: https://github.com/n8n-io/n8n
  - Context: none in context; credential concentration and ops cost
  - Audit: Not a skill. Review workflow credentials and MCP exposure before enabling.

## Workflow notes

Default is workflow plus marketingskills social single. Native platform/Muse connectors are the lean default at current volume; Postiz/n8n/Playwright are optional upgrades when scheduling volume or handoff automation proves painful. YouTube Agent calendar/comments/analytics singles are optional feedback tools, not a publisher. Hosted-credit YouTube data services stay out under the open-source-only rule.

## Gate

No fake engagement, mass account creation, or verification bypass. Alex owns accounts and approves posting. Comments/polls/stories use platform-native or official routes.
