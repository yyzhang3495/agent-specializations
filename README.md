# Agent Specializations

Clickable specialization profiles layered on the private `agent-essentials` core. Checked 2026-12-24. Version 0.2.0.

Start with essentials. Then pick **one** specialization, install its minimal default set selectively, and add optional upgrades only for a named gap. Shared tools are stored once in `manifest.json` and referenced by multiple profiles; instructions are not duplicated.

## Specializations

| Profile | Default | Optional/watchlist | Use |
| --- | ---: | ---: | --- |
| [content-automation](profiles/content-automation.md) | 4 | 12 | Make the asset: ideation, script, generation, edit, captions, render, QA handoff. |
| [content-outbound](profiles/content-outbound.md) | 1 | 4 | Publish and operate: scheduling, posting package, comments, polls, stories, account warming within platform rules, analytics feedback. |
| [marketing](profiles/marketing.md) | 2 | 4 | Positioning, copy, CRO, SEO/local SEO, competitor and market evidence. |
| [outbound-sales](profiles/outbound-sales.md) | 2 | 6 | Prospecting, cold email, verification, sending infrastructure, CRM, follow-up with approval gates. |
| [engineering](profiles/engineering.md) | 3 | 13 | Build software: process, docs, code search, GitHub, vendor APIs, automation glue. |
| [qa](profiles/qa.md) | 3 | 5 | Checks: browser verification, evals, regression, review gates, skill quality. |
| [reverse-engineering](profiles/reverse-engineering.md) | 1 | 11 | Authorized analysis of binaries, apps, APIs, and network behavior. Static first, dynamic only with permission. |
| [documents-research](profiles/documents-research.md) | 2 | 2 | Documents and evidence: office files, known-site extraction, discovery search, media ingestion. |
| [commerce-arbitrage](profiles/commerce-arbitrage.md) | 0 | 4 | Shopify to Marketplace/Kijiji assisted workflow: product evidence, pricing, listing drafts, approval before posting. No unofficial scraping/posting bots. |

## How to use

```bash
python3 scripts/catalog.py validate
python3 scripts/catalog.py profiles
python3 scripts/catalog.py plan --profile qa
python3 scripts/catalog.py plan --profile content-automation --include-optional
```

Plan is a dry run. It prints commands for review and executes nothing.

## Rules

- Essentials first: skill-router, context-budget, install-gate, find-skills, SkillSpector.
- Link-first third-party entries. No vendored third-party skill code.
- Scan third-party skills with SkillSpector `--no-llm` before installing. Vercel waiver covers find-skills only.
- Default sets are capped at five entries. Optional means target-specific, not install-all.
- Approval before external sends, posting, purchases, deploys, account changes, or destructive actions.

## Docs

- [Duplicate decisions](docs/duplicate-decisions.md)
- [Safety](docs/safety.md)
- [Evidence](docs/evidence.md)

Original material is MIT licensed. Third-party entries keep their own licenses and terms.
