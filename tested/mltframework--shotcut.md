# Shotcut (mltframework/shotcut)

- **Date:** 2026-12-17
- **Commit:** [`e47e1f57665d`](https://github.com/mltframework/shotcut/commit/e47e1f57665ddcec0f2d1aad44fffe19b1317b9f)
- **Machine:** Mac M1 Pro, macOS 14.6, every model on CPU (no GPU)
- **Keys used:** none
- **Cost of the run:** $0.00
- **Result:** Tested

**Task:** Turn a 9:40, 1920x1080 interview ([Sandy Viteri, CC BY](https://www.youtube.com/watch?v=2UxCiWEK5VY)) into a 9:16 short of 30 to 60 seconds with subtitles, with the project doing the edit. 45 minutes and $0.10 per project.

**What the README says:** "cross-platform (Qt), open-source (GPLv3) video editor".

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | Install | pass | Official macOS release (211 MB, checksum verified), 4 minutes. |
| 2 | First run | pass | We drove it from the command line: whisper-cli for subtitles, then an MLT XML project rendered with melt, 6 minutes. |
| 3 | Main claim | pass | Works as a video editor that an agent can also run from the command line. |
| 4 | YouTube | n.a. | It does not upload. |
| 5 | Keys and cost | pass | No keys. $0. |
| 6 | Output | pass | 39.5 s, 1080x1920, synced subtitles, starts and ends on a full sentence. Fixed crop (no face tracking); subtitles a little small and low. |

## What we did

The macOS release ships melt (the MLT engine), whisper-cli and ffmpeg. We transcribed the interview with the bundled Whisper and the ggml-base.en model (46 seconds), picked 2:25 to 3:04.5 from the transcript, wrote an MLT XML project with a 607x1080 crop and burned-in subtitles, and rendered it:

```bash
whisper-cli --output-srt --max-len 42 --split-on-word -m ggml-base.en.bin interview.wav
melt short.mlt -consumer avformat:output.mp4 vcodec=libx264 acodec=aac crf=20
```

## What we found

Best result of the ten projects in this test (quality 4 out of 5). There is no high-level command: you write MLT XML, and the first render came out as a single frame until the clip length was set. Shotcut's MCP scripting API is experimental and needs the app open.

Full comparison of the ten projects tried: [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
