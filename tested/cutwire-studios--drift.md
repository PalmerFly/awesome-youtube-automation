# Drift (CutWire-Studios/Drift)

- **Date:** 2026-12-17
- **Commit:** [`ac313a88651f`](https://github.com/CutWire-Studios/Drift/commit/ac313a88651f26a3c51bca28dd614ae13a198667)
- **Machine:** Mac M1 Pro, macOS 14.6, every model on CPU (no GPU)
- **Keys used:** none
- **Cost of the run:** $0.00
- **Result:** Tested, with fixes

**Task:** Turn a 9:40, 1920x1080 interview ([Sandy Viteri, CC BY](https://www.youtube.com/watch?v=2UxCiWEK5VY)) into a 9:16 short of 30 to 60 seconds with subtitles, with the project doing the edit. 45 minutes and $0.10 per project.

**What the README says:** "Drift is a free, open-source, beginner-friendly desktop video editor".

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | Install | fail | The macOS release (0.9.4) needs macOS 26 and the official Docker image was not downloadable, so we ran the Linux AppImage in Docker (Ubuntu 24.04), plus about 710 MB of add-ons. 26 minutes. |
| 2 | First run | pass | Headless mode (`drift --headless`) exposes an MCP server; we imported, trimmed, transcribed with local Whisper, cropped and exported. 5 minutes. |
| 3 | Main claim | pass | Works as a video editor with an MCP server for agents. |
| 4 | YouTube | n.a. | It does not upload. |
| 5 | Keys and cost | pass | No keys. $0. |
| 6 | Output | fail | 39.5 s, 1080x1920. Auto-reframe in face mode framed the wall instead of the speaker, so the crop was set by hand with Drift's own `set_clip_crop`. Subtitles small, with missing spaces and one invented line from Whisper. |

## What we did

Started the AppImage with Xvfb inside a Linux container and drove it through its MCP tools from a small client script.

## What we found

An MCP server inside a desktop editor is useful for agents. On macOS it needs macOS 26 today.

Full comparison of the ten projects tried: [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
