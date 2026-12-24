# content-automation

Make the asset: ideation, script, generation, edit, captions, render, QA handoff.

Requires `agent-essentials` first. Install selectively; scan third-party skills with SkillSpector `--no-llm`. Open-source entries only in this profile; paid or proprietary generation services are excluded and need a separate Alex decision.

## Default set (4)

- **HyperFrames** (`hyperframes`, framework + CLI + agent skills): HTML/CSS/JS video compositions rendered to MP4 with captions, media workflows, product-launch, faceless, and talking-head patterns.
  - Upstream: https://github.com/heygen-com/hyperframes
  - Context: low-medium
  - Audit: Scan selected skills with SkillSpector --no-llm before installing.
  - Review command: `npx skills add heygen-com/hyperframes`
- **FFmpeg** (`ffmpeg`, CLI dependency): Render, mux, trim, extract frames, normalize loudness, and convert media in every video pipeline.
  - Upstream: https://ffmpeg.org/
  - Context: none in context; local compute
  - Audit: Not a skill. Record build version and license flags at setup. No binary bundled.
  - Review command: `ffmpeg -version`
- **faster-whisper** (`faster-whisper`, Python library): Local transcription with timed segments, word timestamps, and voice activity detection for captions.
  - Upstream: https://github.com/SYSTRAN/faster-whisper
  - Context: none in context; local CPU/GPU compute
  - Audit: Not a skill. Review model source and license before commercial use.
  - Review command: `pip install faster-whisper`
- **Google Gemini API skill** (`google-gemini-skill`, SKILL.md skill): Build with Gemini API using Google's official skill guidance. Generation and API guidance only; not the OpenCode director model.
  - Upstream: https://github.com/google-gemini/gemini-skills
  - Context: low-medium
  - Audit: Scan with SkillSpector --no-llm before installing.
  - Review command: `npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global`

## Optional upgrades (12)

- **claude-video /watch** (`claude-video-watch`, SKILL.md skill, MIT): Analyze a reference video with timestamped frames and transcript before remaking its format with original story and assets.
  - Upstream: https://github.com/bradautomates/claude-video
  - Context: low-medium; frames and transcript enter context per video
  - Audit: Scan with SkillSpector --no-llm before installing. Owned, licensed, or reference analysis only.
- **Animation Director (original)** (`animation-director`, SKILL.md skill in this repo, MIT): Shot-by-shot direction sheet for movement, camera, light, and sound, with a 3D scene checklist and style direction.
  - Upstream: https://github.com/yyzhang3495/agent-specializations/tree/main/skills/animation-director
  - Context: low
  - Audit: Original skill. SkillSpector 2.12.0 --no-llm on 2026-12-24: SAFE, score 0.
- **explainer-video** (`explainer-video`, SKILL.md skill + renderer, MIT): Faceless explainer styles with Three.js/Canvas scenes, 1080p render, voice, captions, sound, and overlap QA.
  - Upstream: https://github.com/doorlessai/explainer-video
  - Context: low-medium
  - Audit: Very new repo. Pin a commit, scan with SkillSpector --no-llm, check bundled asset licenses.
- **Chatterbox TTS** (`chatterbox-tts`, Python library, MIT): Local expressive text-to-speech and voice cloning for narration.
  - Upstream: https://github.com/resemble-ai/chatterbox
  - Context: none in context; local compute
  - Audit: Retired/unmaintained warning. Pin version, clone only with consent, keep watermark/disclosure.
  - Review command: `pip install chatterbox-tts`
- **YouTube Agent Skill (selective singles)** (`youtube-agent-skill-selective`, SKILL.md skills catalog, MIT): YouTube script, packaging, viral, retention, and editing singles.
  - Upstream: https://github.com/Jakeschincariol/youtube-agent-skill
  - Context: low per single; high if bulk installed
  - Audit: Pick 3 to 5 singles, scan each with SkillSpector --no-llm. Never bulk install all 11.
- **WhisperX** (`whisperx`, Python library, BSD-2-Clause code): Word-level alignment and speaker diarization beyond faster-whisper.
  - Upstream: https://github.com/m-bain/whisperX
  - Context: none in context; local compute
  - Audit: Model licenses vary per component. Add only when a pilot proves the need.
  - Review command: `pip install whisperx`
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

Order: reference analysis first with /watch, Animation Director direction sheet second, generation/render third, frame and audio QA before handoff. Default: HyperFrames + FFmpeg + faster-whisper + Google Gemini skill for generation/API guidance only. Marketingskills social/content singles are optional here because content-outbound owns distribution. Remotion only for React libraries; Agent Screenplay only for screen-capture explainers; yt-dlp only for owned/licensed media. Paid/proprietary generation and hosted-credit data services stay out of this stack.

## Gate

Video QA gate: hook in first seconds, motion/captions checked on rendered frames, audio intelligible, export specs verified before handoff to content-outbound.
