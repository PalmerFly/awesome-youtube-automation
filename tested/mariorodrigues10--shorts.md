# Shorts (MarioRodrigues10/shorts)

- **Date:** 2026-12-17
- **Commit:** [`4c582cab0d97`](https://github.com/MarioRodrigues10/shorts/commit/4c582cab0d9791c9c0d608c3012e870df5c55b25)
- **Machine:** Mac M1 Pro, macOS 14.6, every model on CPU (no GPU)
- **Keys used:** none
- **Cost of the run:** $0.00
- **Result:** Tested, with fixes

**Task:** Turn a 9:40, 1920x1080 interview ([Sandy Viteri, CC BY](https://www.youtube.com/watch?v=2UxCiWEK5VY)) into a 9:16 short of 30 to 60 seconds with subtitles, with the project doing the edit. 45 minutes and $0.10 per project.

**What the README says:** "The CapCut-style editor for short-form video. Auto captions, edit by transcript... 100% local".

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | Install | fail | Needed uv, bun, Playwright with Firefox (not in requirements.txt) and about 1.6 GB of environments and models; the default transcriber failed with a recent mlx and the vision environment for auto-reframe did not install. 29 minutes. |
| 2 | First run | pass | Through its local API and its Claude Code skill; its CLI only converts to vertical without subtitles. 6 minutes. |
| 3 | Main claim | pass | Auto captions and a 1080x1920 export, all local. |
| 4 | YouTube | n.a. | It does not upload. |
| 5 | Keys and cost | pass | No keys. $0. |
| 6 | Output | fail | 37 s with readable, synced subtitles. We chose the segment and a fixed crop, so the person is cut off when the camera changes; it starts mid-idea. |

## What we did

Installed with uv and bun, switched to another transcriber after the default one failed, and drove the editor through its local API.

## What we found

A young project (two months old at test time) that works locally at $0 once the setup frictions are sorted out.

Full comparison of the ten projects tried: [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
