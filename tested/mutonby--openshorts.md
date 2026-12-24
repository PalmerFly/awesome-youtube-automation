# OpenShorts (mutonby/openshorts)

- **Date:** 2026-12-17
- **Commit:** [`45f3010f5e98`](https://github.com/mutonby/openshorts/commit/45f3010f5e9813b3157f87c3af59e57af3140180)
- **Machine:** Mac M1 Pro, macOS 14.6, every model on CPU (no GPU)
- **Keys used:** Gemini
- **Cost of the run:** about $0.01
- **Result:** Tested, with fixes

**Task:** Turn a 9:40, 1920x1080 interview ([Sandy Viteri, CC BY](https://www.youtube.com/watch?v=2UxCiWEK5VY)) into a 9:16 short of 30 to 60 seconds with subtitles, with the project doing the edit. 45 minutes and $0.10 per project.

**What the README says:** turns a long video into several 9:16 clips with subtitles, picking the moments with AI.

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | Install | fail | The pinned versions of mediapipe, numpy and opencv did not install; they had to be replaced. It also needs Python 3.11. |
| 2 | First run | pass | `python main.py -i source.mp4 -o _out`, about 22 minutes on CPU to the first clip (transcription about 8). |
| 3 | Main claim | pass | It picked 6 moments of 26 to 55 seconds by itself and followed the speaker. |
| 4 | YouTube | n.a. | It does not upload. |
| 5 | Keys and cost | pass | A Gemini key (gemini-3.1-flash-lite) to pick the moments, about $0.01. |
| 6 | Output | fail | 49.97 s, 1080x1920, good framing, large word-by-word subtitles. The clip starts and ends mid-sentence, so it would not be published as is. |

## What we did

Installed with Python 3.11 and newer mediapipe, numpy and opencv in place of the pinned ones. The run transcribes with faster-whisper, asks Gemini for the best moments, reframes with face tracking and burns in subtitles. We kept the first 50-second clip and stopped the run, since the other clips would have taken about 15 more minutes.

## What we found

The most automatic project of the test: the only one that chose the moments and followed the speaker on its own. The command line is documented only in `--help` and its CLAUDE.md.

Full comparison of the ten projects tried: [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
