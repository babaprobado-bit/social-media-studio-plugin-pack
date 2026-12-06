# AI Studio Social Media Studio Skill Pack

A curated, installable Skill and prompt bundle for AI Studio's Plugin Market.

This pack contains original AI-agent task instructions for content strategy, short-form scripting, motion design, video rendering, 3D asset work, clipping, quality review, and social scheduling. It references upstream tools; it does not redistribute their source code, binaries, credentials, or installers.

## Included task roles

1. Social Media Director: decomposes a request and routes work to specialist roles.
2. Content Strategist: audience, format, trend research, and content calendar.
3. Short-form Writer: hook, script, storyboard, captions, CTA, and platform variants.
4. Motion Design Director: selects HyperFrames, Remotion, GSAP, or Lottie.
5. Blender 3D Artist: plans 3D asset work through an explicitly connected Blender MCP.
6. Clip Producer: processes user-provided/authorized footage with AutoClip; yt-dlp is optional source ingest.
7. Publisher and Scheduler: prepares drafts and schedules through Postiz.
8. Video QA Reviewer: checks framing, captions, audio, pacing, rights, and export.

## Install in AI Studio

1. Open Plugin Market, then Repo Mağazası.
2. Search for Social Media Studio Skill Pack.
3. Press ZIP indir and save the GitHub archive.
4. Press ZIP’i seç ve kur.
5. Select the downloaded ZIP file.
6. AI Studio imports the pack's SKILL.md files and ai-studio.plugins.json prompts into its Skill/Plugin library.

The current AI Studio marketplace importer is intentionally text-only. It extracts Markdown Skill files and the explicit prompt manifest. It does not run scripts, install executables, connect MCP servers, or grant account permissions. This prevents a repository ZIP from silently executing code on the device.

## Recommended production routing

- HTML/CSS/JS motion graphics and repeatable MP4s: HyperFrames first.
- React-driven/data-driven video templates: Remotion.
- Precise timeline motion, SVG/CSS/canvas animation: GSAP.
- Reusable vector motion assets: Lottie.
- 3D scenes, models, camera and lighting: Blender plus Blender MCP (desktop host required).
- Long video to vertical clips: AutoClip. Use only footage you own or have permission to process.
- Downloading a source file: yt-dlp only for permitted, non-DRM material.
- Draft review and scheduling: Postiz with official OAuth/platform authorization.

The Director chooses the smallest suitable toolchain. It does not invoke every tool for every post.

## Approval and safety gates

- Confirm ownership or processing rights before ingesting source footage.
- Never bypass DRM, paywalls, account restrictions, or platform controls.
- Show estimates and request confirmation before paid rendering or billable operations.
- Keep API tokens in secure credential storage or the provider's own OAuth flow; never put them in prompts, source files, queue exports, or logs.
- Preview every final video and post draft. Public publishing and scheduling require separate explicit confirmation.
- Use platform-approved APIs/OAuth. Do not scrape private accounts or automate engagement.
- Follow platform age rules and obtain parent/guardian approval where required. Do not publish private details, precise location, school information, or another person's likeness without permission.

See SOURCES.md for upstream repositories and license notes.
