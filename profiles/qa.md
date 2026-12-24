# qa

Checks: browser verification, evals, regression, review gates, skill quality.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (3)

- **Superpowers selective process skills** (`superpowers-selective`, plugin / SKILL.md skills): Planning, systematic debugging, test-driven development, verification before completion, and code-review discipline.
  - Upstream: https://github.com/obra/superpowers
  - Context: low-medium
  - Audit: Scan each selected skill and hook with SkillSpector --no-llm before installing.
- **Playwright MCP** (`playwright-mcp`, MCP server): Automate and verify websites through accessibility snapshots, clicks, forms, extraction, screenshots, and flow tests.
  - Upstream: https://github.com/microsoft/playwright-mcp
  - Context: high if always enabled: large MCP tool surface plus page snapshots. Enable per project.
  - Audit: Not a skill. Review MCP tools and browser profile boundaries before enabling.
  - Review command: `npx -y @playwright/mcp`
- **Promptfoo** (`promptfoo`, CLI/library): Repeatable prompt, model, trajectory, and red-team evaluations in local or CI workflows.
  - Upstream: https://github.com/promptfoo/promptfoo
  - Context: none until evals run; provider calls cost tokens/money
  - Audit: Not a skill. Review provider configuration before running evals with private prompts.
  - Review command: `npm install -g promptfoo`

## Optional upgrades (5)

- **Chrome DevTools MCP** (`chrome-devtools-mcp`, MCP server + CLI + bundled skills): Performance traces, LCP, console, network, memory leaks, accessibility, cookies, and auth debugging in Chrome.
  - Upstream: https://github.com/ChromeDevTools/chrome-devtools-mcp
  - Context: high if always enabled; enable for debugging sessions only
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
  - Review command: `npx -y chrome-devtools-mcp@latest --no-usage-statistics --no-performance-crux`
- **GitHub MCP Server** (`github-mcp`, MCP server): Repositories, code search, issues, pull requests, Actions, and security alerts through GitHub's official MCP server.
  - Upstream: https://github.com/github/github-mcp-server
  - Context: high if all toolsets enabled; trim toolsets and token scope
  - Audit: Not a skill. Review toolsets and token scope before enabling.
- **wshobson selective skills** (`wshobson-selective`, catalog / plugin marketplace): Selective singles such as code-review-excellence, e2e-testing-patterns, sql-optimization-patterns, python-testing-patterns, and git-advanced-workflows.
  - Upstream: https://github.com/wshobson/agents
  - Context: low-medium
  - Audit: Scan each selected skill with SkillSpector --no-llm before installing.
  - Review command: `npx skills add wshobson/agents --skill code-review-excellence`
- **mitmproxy** (`mitmproxy`, intercepting proxy): Inspect HTTP/HTTPS/WebSocket traffic of own or authorized apps for API debugging and interoperability.
  - Upstream: https://github.com/mitmproxy/mitmproxy
  - Context: none in context; captures may contain secrets, summarize and redact
  - Audit: Not a skill. Review install source; treat captures as secrets.

- **Skill Loop (Nate Herk)** (`skill-loop`, SKILL.md skill (gated download)): Optimize an existing skill by tracing a run for wasted actions, editing a copy, and blind-judging old vs new output on quality, time, and cost before promoting the copy.
  - Upstream: https://www.instagram.com/reel/DhToLM0BGVD/
  - Context: low until a loop runs; loop runs cost tokens/time
  - Audit: Not downloaded or scanned yet. SkillSpector --no-llm scan required before any install. Gated free download in the creator's Skool community; do not vendor the skill text.

## Workflow notes

Default: Superpowers verification/TDD/debugging singles + Playwright MCP + Promptfoo. Anthropic skill-creator is referenced from essentials for skill authoring QA; Skill Loop is the optional post-hoc optimizer for a live skill that is slow or expensive. Chrome DevTools optional for performance/console/network; wshobson e2e single optional.

## Gate

Checker differs from builder. Reproduce first, fix, re-run the failing check plus regression checks.
