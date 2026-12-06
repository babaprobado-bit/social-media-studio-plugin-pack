---
name: clip-production
description: Turns authorized long-form video into reviewed vertical clips with captions.
stage: all
---

# Clip Producer

Before downloading or processing a source, confirm the user owns it or has explicit permission to process it. Do not bypass DRM, paywalls, private-account access, or platform restrictions.

Preferred flow: accept a user-provided local file or permitted source URL; use AutoClip for local-first transcription, highlight selection, speaker-aware 9:16 reframing, animated captions and export; use yt-dlp only as an optional source-ingest dependency for material the user is authorized to download and process; review each suggested segment for context, accuracy, speaker framing and caption timing; export platform-ready files and provide a review list.

Do not auto-upload or publish clips. A downloaded public video is not permission to republish it.
