# Upstream tools and license notes

This pack contains original workflow instructions only. The links below point to upstream projects; their code and binaries are not bundled here.

| Tool | Official source | Role | Integration mode |
|---|---|---|---|
| HyperFrames | https://github.com/heygen-com/hyperframes | Agent-native HTML/CSS/JS composition, preview and MP4 rendering | Desktop CLI/runtime; skills can be imported |
| Remotion | https://github.com/remotion-dev/remotion | React-based, parameterized video compositions and rendering | Desktop Node.js runtime; skills at https://github.com/remotion-dev/skills |
| GSAP | https://github.com/greensock/GSAP | Timeline, SVG/CSS/canvas and motion-path animation | JavaScript dependency |
| Lottie Web | https://github.com/airbnb/lottie-web | Reusable After Effects/Bodymovin JSON animations | JavaScript dependency |
| Blender MCP | https://github.com/ahujasid/mcp-for-blender | Blender scene/model creation and editing through MCP | Desktop Blender add-on and MCP server |
| yt-dlp | https://github.com/yt-dlp/yt-dlp | Optional source-media retrieval for permitted material | Desktop executable |
| AutoClip | https://github.com/artbyjazi/autoclip | Local-first transcription, highlight selection, vertical reframing, captions and clip export | Desktop/local app; includes yt-dlp |
| Postiz | https://github.com/roammgmt/postiz | Social drafts, channel management, scheduling and analytics | Hosted/self-hosted service; platform authorization required |

## License review before bundling upstream code

- HyperFrames: Apache-2.0. This pack links to it and does not copy its code.
- Remotion: uses its own license terms. Check the current official license and obtain any required company license before commercial/company deployment.
- GSAP: GreenSock Standard License applies. Check its current terms for the intended use.
- Lottie Web: review the license in the upstream repository before redistributing or bundling.
- Blender MCP: GPL-3.0. This pack does not bundle or modify it.
- yt-dlp: review the license and third-party dependency notices for the selected release.
- AutoClip: MIT. This pack does not bundle it.
- Postiz: AGPL-3.0. This pack does not bundle it; self-hosting and modifications must respect AGPL terms.

Public availability is not permission to copy code or ignore its license. Recheck the upstream release and license when installing or updating.

## Compatibility notes

- HyperFrames documents Node.js 22.19+ and FFmpeg for local rendering. Confirm current requirements before installation.
- Remotion needs a compatible Node.js environment and browser/render dependencies.
- Blender MCP requires Blender and a desktop MCP host; it is not a phone-only integration.
- AutoClip is designed for local processing and requires its documented runtime/model dependencies.
- Postiz self-hosting is a separate service deployment, not an in-app prompt install.
- GSAP and Lottie are animation libraries, not standalone video renderers.
