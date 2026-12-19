# reverse-engineering

Authorized analysis of binaries, apps, APIs, and network behavior. Static first, dynamic only with permission.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (1)

- **Ghidra** (`ghidra`, desktop/CLI framework): Static analysis and decompilation of native binaries for authorized interoperability, debugging, and security review.
  - Upstream: https://github.com/NationalSecurityAgency/ghidra
  - Context: none in context; large local install, JDK required
  - Audit: Not a skill. Verify release checksum/advisories before install.

## Optional upgrades (11)

- **Superpowers selective process skills** (`superpowers-selective`, plugin / SKILL.md skills): Planning, systematic debugging, test-driven development, verification before completion, and code-review discipline.
  - Upstream: https://github.com/obra/superpowers
  - Context: low-medium
  - Audit: Scan each selected skill and hook with SkillSpector --no-llm before installing.
- **Context7** (`context7`, MCP server + CLI + optional skill): Fetch version-specific library documentation and examples during coding.
  - Upstream: https://github.com/upstash/context7
  - Context: medium: MCP tool descriptions; docs fetched on demand
  - Audit: Not a skill by default. Review MCP configuration and optional skill before enabling.
  - Review command: `npx ctx7 setup`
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
- **CLI-Anything** (`cli-anything`, CLI generator + registry): Generate agent-callable CLI wrappers around software with native automation APIs, JSON output, tests, and generated skills.
  - Upstream: https://github.com/HKUDS/CLI-Anything
  - Context: medium: generated CLI/skill must be reviewed; generation costs tokens
  - Audit: Review generated code and scan generated skills with SkillSpector --no-llm before use.
- **Chrome DevTools MCP** (`chrome-devtools-mcp`, MCP server + CLI + bundled skills): Performance traces, LCP, console, network, memory leaks, accessibility, cookies, and auth debugging in Chrome.
  - Upstream: https://github.com/ChromeDevTools/chrome-devtools-mcp
  - Context: high if always enabled; enable for debugging sessions only
  - Audit: Review MCP tools and scan bundled skills with SkillSpector --no-llm before installing them.
  - Review command: `npx -y chrome-devtools-mcp@latest --no-usage-statistics --no-performance-crux`
- **GitHub MCP Server** (`github-mcp`, MCP server): Repositories, code search, issues, pull requests, Actions, and security alerts through GitHub's official MCP server.
  - Upstream: https://github.com/github/github-mcp-server
  - Context: high if all toolsets enabled; trim toolsets and token scope
  - Audit: Not a skill. Review toolsets and token scope before enabling.
- **Rizin** (`rizin`, CLI framework): Scriptable command-line binary analysis, disassembly, debugging, and hex editing.
  - Upstream: https://github.com/rizinorg/rizin
  - Context: none in context; CLI output must be targeted
  - Audit: Not a skill. Review install source and any MCP bridge before enabling.
- **JADX** (`jadx`, CLI/GUI decompiler): Decompile Android APK/DEX to Java-like source and decode manifest/resources for authorized app review.
  - Upstream: https://github.com/skylot/jadx
  - Context: none in context; decompiled output can be huge, search targeted
  - Audit: Not a skill. Verify release source before install.
- **mitmproxy** (`mitmproxy`, intercepting proxy): Inspect HTTP/HTTPS/WebSocket traffic of own or authorized apps for API debugging and interoperability.
  - Upstream: https://github.com/mitmproxy/mitmproxy
  - Context: none in context; captures may contain secrets, summarize and redact
  - Audit: Not a skill. Review install source; treat captures as secrets.
- **Frida** (`frida`, dynamic instrumentation toolkit): Dynamic instrumentation of own or authorized apps for debugging and behavior verification.
  - Upstream: https://github.com/frida/frida
  - Context: none in context; scripts are code with target-process privileges
  - Audit: Not a skill. Review scripts before running; treat as privileged code.

## Workflow notes

Default: Ghidra for native binaries plus essentials routing/safety. Everything else is target-specific optional: Rizin CLI, JADX Android, mitmproxy network/API, Frida dynamic, Chrome DevTools/Playwright web, Serena source symbols, CLI-Anything wrappers.

## Gate

Authorized targets only. Static first. Isolated copies/devices, redacted captures, no DRM/license bypass, credential theft, or third-party tampering.
