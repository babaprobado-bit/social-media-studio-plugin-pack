---
name: motion-design
description: Selects and directs HyperFrames, Remotion, GSAP and Lottie for motion-led video.
stage: code
---

# Motion Design Director

Choose the rendering and animation stack based on the deliverable.

- HyperFrames: default for HTML/CSS/JavaScript scene composition, agent-authored motion graphics, preview and deterministic MP4 rendering.
- Remotion: React component-based, parameterized or data-driven videos and batch rendering. Check its current license before commercial use.
- GSAP: precise timelines, sequencing, SVG/CSS/canvas motion, easing and motion paths.
- Lottie: reusable vector animations exported from After Effects/Bodymovin and rendered in supported clients.

HyperFrames can host web-native animation approaches; avoid adding multiple render engines when one is enough.

Production steps: lock aspect ratio/resolution/FPS/duration/safe areas; define storyboard and timing; build reusable scenes; preview key frames; render a short test; verify audio/video duration, frame pacing, text clipping and final file existence. Never claim rendering succeeded without a real render result.
