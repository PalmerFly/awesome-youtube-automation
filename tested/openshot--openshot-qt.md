# OpenShot (OpenShot/openshot-qt)

- **Date:** 2026-12-17
- **Commit:** [`9c047ff78b0f`](https://github.com/OpenShot/openshot-qt/commit/9c047ff78b0f269928a23d492f7808d7b92aaa2c)
- **Machine:** Mac M1 Pro, macOS 14.6, every model on CPU (no GPU)
- **Keys used:** none
- **Cost of the run:** $0.00
- **Result:** Tested

**Task:** Turn a 9:40, 1920x1080 interview ([Sandy Viteri, CC BY](https://www.youtube.com/watch?v=2UxCiWEK5VY)) into a 9:16 short of 30 to 60 seconds with subtitles, with the project doing the edit. 45 minutes and $0.10 per project.

**What the README says:** "OpenShot Video Editor is an award-winning free and open-source video editor".

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | Install | pass | Official macOS release (x86_64, 315 MB, checksum verified), run with Rosetta, 3 minutes. |
| 2 | First run | pass | Its agent CLI (`openshot-qt --cli`, since v4.3) imported, trimmed, cropped, added text and exported with the YouTube Shorts preset, 13 minutes. |
| 3 | Main claim | pass | Works as a video editor, and the CLI is usable by an agent. |
| 4 | YouTube | n.a. | It does not upload. |
| 5 | Keys and cost | pass | No keys. $0. |
| 6 | Output | pass | 39.5 s, 1080x1920, readable two-line subtitles. Fixed crop; at the end the interviewer's foot enters the frame. |

## What we did

The CLI runs headless sessions with JSON output. We trimmed 2:25 to 3:04.5, set a fixed crop on the speaker, added the subtitles as text clips and exported with the Shorts preset. The 40-second export took 4.5 minutes under Rosetta.

## What we found

Quality 4 out of 5. The CLI does not transcribe: the subtitle text came from a separate Whisper run. There is only an x86_64 build for macOS, so Apple Silicon Macs run it through Rosetta.

Full comparison of the ten projects tried: [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
