# Duplicate decisions

Checked 2026-12-18; skill-optimization row added 2026-12-23. Winners are defaults; losers are optional, watchlist, or rejected with reasons.

| Job | Winner | Losers and why |
| --- | --- | --- |
| Skill discovery | Vercel find-skills | yya007 SkillFinder watchlist: not Vercel, local index/Ollama overhead, results still need gating |
| Video render | HyperFrames | Remotion optional: source-available company thresholds, React-only authoring. Agent Screenplay optional: narrow screen-capture scope |
| Known-site extraction | Firecrawl | Exa optional discovery; Playwright interaction/verification, not bulk extraction |
| Marketing/outbound playbooks | marketingskills named singles | Bulk install rejected; seo-local optional CAUTION for local only; DataForSEO evidence-only paid data |
| Browser QA | Playwright MCP | Chrome DevTools optional for performance/console/network debugging; enabling both everywhere bloats context |
| Engineering process | Superpowers selected singles | wshobson optional singles; ECC/oh-my-agent/agency/VoltAgent catalogs rejected as installs |
| Skill authoring QA | Anthropic skill-creator on-demand | Superpowers writing-skills overlaps; Promptfoo is for prompt/agent evals, not skill packaging |
| Skill optimization | Skill Loop optional (QA/engineering) | skill-creator benchmarks at authoring time and Promptfoo evals in CI; neither traces a live skill run for wasted actions and blind-judges a copy on quality, time, and cost |
| Token/context | context-budget rules first; RTK or Context Mode trial | Headroom rejected: provider API path trust. Do not stack token layers |
| Memory | Markdown task/decision files | Basic Memory optional only when files stop scaling |
| Native RE | Ghidra | Rizin optional CLI; commercial IDA/Binary Ninja not default; community MCP bridges review-only |
| Android RE | JADX when target is Android | Ghidra for native libraries inside APKs |
| API/network RE | mitmproxy for apps/devices | Chrome DevTools for browser-only; Wireshark packet-level optional not listed as default |
| Commerce posting | Assisted workflow + approval | Unofficial Marketplace scrapers/posters rejected: account and policy risk |
| CRM/sender | Choose one only when needed | HubSpot/Instantly/Hunter/n8n optional infrastructure; Harvey/Sellbird rejected DO_NOT_INSTALL |

## Rejected shelves kept out of the manifest

- Headroom: provider-path proxy trust too high for a default stack.
- Agentic Awesome Skills: discovery shelf only, mixed provenance/licenses, never bulk install.
- ECC: parts bin only; bulk install recreates bloat.
- agency-agents: persona shelf; weaker than task skills plus verification, broad permissions.
- VoltAgent subagents: single-agent borrowing only after tool trimming and scan.
- Prior DO_NOT_INSTALL skills stay out entirely; CAUTION items remain optional with review notes.
- Harvey: rejected, not watchlist. Upstream now redirects to Sellbird (formerly Harvey), AGPL-3.0, and Sellbird is DO_NOT_INSTALL.
