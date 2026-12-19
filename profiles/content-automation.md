# content-automation

Make the asset: ideation, script, generation, edit, captions, render, QA handoff.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`.

## Default set (3)

- **HyperFrames** (`hyperframes`, framework + CLI + agent skills): HTML/CSS/JS video compositions rendered to MP4 with captions, media workflows, product-launch, faceless, and talking-head patterns.
  - Upstream: https://github.com/heygen-com/hyperframes
  - Context: low-medium
  - Audit: Scan selected skills with SkillSpector --no-llm before installing.
  - Review command: `npx skills add heygen-com/hyperframes`
- **faster-whisper** (`faster-whisper`, Python library): Local transcription with timed segments, word timestamps, and voice activity detection for captions.
  - Upstream: https://github.com/SYSTRAN/faster-whisper
  - Context: none in context; local CPU/GPU compute
  - Audit: Not a skill. Review model source and license before commercial use.
  - Review command: `pip install faster-whisper`
- **Google Gemini API skill** (`google-gemini-skill`, SKILL.md skill): Build with Gemini API using Google's official skill guidance.
  - Upstream: https://github.com/google-gemini/gemini-skills
  - Context: low-medium
  - Audit: Scan with SkillSpector --no-llm before installing.
  - Review command: `npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global`

## Optional upgrades (6)

- **Playwright MCP** (`playwright-mcp`, MCP server): Automate and verify websites through accessibility snapshots, clicks, forms, extraction, screenshots, and flow tests.
  - Upstream: https://github.com/microsoft/playwright-mcp
  - Context: high if always enabled: large MCP tool surface plus page snapshots. Enable per project.
  - Audit: Not a skill. Review MCP tools and browser profile boundaries before enabling.
  - Review command: `npx -y @playwright/mcp`
- **Remotion Agent Skills** (`remotion-skills`, official skills + framework): React-based programmatic video, captions, markup, rendering, Studio, and upgrade workflows.
  - Upstream: https://www.remotion.dev/docs/agents/skills
  - Context: low-medium
  - Audit: Scan selected skills with SkillSpector --no-llm before installing.
  - Review command: `npx remotion skills add`
- **yt-dlp** (`yt-dlp`, CLI): Ingest owned or licensed media, subtitles, and metadata for analysis or repurposing.
  - Upstream: https://github.com/yt-dlp/yt-dlp
  - Context: none in context; downloads can be large
  - Audit: Not a skill. Review command options and output paths before automation.
  - Review command: `pip install yt-dlp`
- **Agent Screenplay** (`agent-screenplay`, CLI + MCP + skill): Script-driven screen recordings, explainers, narration, captions, and rendered product videos.
  - Upstream: https://github.com/gmpetrov/agent-screenplay
  - Context: low-medium
  - Audit: Scan the bundled skill and review scripts/MCP before updating or reinstalling.
- **CLI-Anything** (`cli-anything`, CLI generator + registry): Generate agent-callable CLI wrappers around software with native automation APIs, JSON output, tests, and generated skills.
  - Upstream: https://github.com/HKUDS/CLI-Anything
  - Context: medium: generated CLI/skill must be reviewed; generation costs tokens
  - Audit: Review generated code and scan generated skills with SkillSpector --no-llm before use.
- **marketingskills selective set** (`marketingskills-selective`, SKILL.md skills catalog): Product marketing context, copywriting, CRO, SEO audit, cold email, social, video, content strategy, prospecting, sales enablement, competitor profiling, and AI SEO.
  - Upstream: https://github.com/coreyhaines31/marketingskills
  - Context: low-medium
  - Audit: Scan each new or updated skill with SkillSpector --no-llm before installing. Prior local scan flagged the marketingskills group CAUTION, so review findings per skill.
  - Review command: `npx skills add coreyhaines31/marketingskills --skill product-marketing`

## Workflow notes

Default: HyperFrames + faster-whisper + Google Gemini skill. Marketingskills social/content singles are optional here because content-outbound owns distribution. Remotion only for React libraries; Agent Screenplay only for screen-capture explainers; yt-dlp only for owned/licensed media.

## Gate

Video QA gate: hook in first seconds, motion/captions checked on rendered frames, audio intelligible, export specs verified before handoff to content-outbound.
