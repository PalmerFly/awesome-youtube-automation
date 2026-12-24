# Open-source video editors for YouTube Shorts, tested

To turn a long video into a YouTube Short with free software, the most reliable path in our test was [Shotcut](https://github.com/mltframework/shotcut): transcribe with Whisper, cut and crop to 9:16, burn in the subtitles and render, all from the command line, in about 10 minutes and at no cost. This page compares the editors we tested and gives the commands for three ways to do it.

## Comparison

All five were tested on 2026-12-17 with the same task: turn a 9:40 interview into a 30 to 60 second 9:16 Short with subtitles, following only each project's README.

| Editor | Result | Quality (1 to 5) | Install + run | Cost | Command line or API | Transcribes | Report |
|---|---|---|---|---|---|---|---|
| [Shotcut](https://github.com/mltframework/shotcut) | Tested | 4 | 4 + 6 min | $0 | `melt` and `whisper-cli`, bundled | Yes | [report](../tested/mltframework--shotcut.md) |
| [OpenShot](https://github.com/OpenShot/openshot-qt) | Tested | 4 | 3 + 13 min | $0 | `openshot-qt --cli` | No | [report](../tested/openshot--openshot-qt.md) |
| [OpenShorts](https://github.com/mutonby/openshorts) | Tested, with fixes | 3 | 1.5 + 22 min | about $0.01 | `python main.py` | Yes | [report](../tested/mutonby--openshorts.md) |
| [Drift](https://github.com/CutWire-Studios/Drift) | Tested, with fixes | 3 | 26 + 5 min | $0 | MCP server (`drift --headless`) | Yes | [report](../tested/cutwire-studios--drift.md) |
| [Shorts](https://github.com/MarioRodrigues10/shorts) | Tested, with fixes | 3 | 29 + 6 min | $0 | Local API | Yes | [report](../tested/mariorodrigues10--shorts.md) |

Quality 5 means publishable as is; 3 means usable with one visible flaw. Times are on a Mac M1 Pro with every model on CPU.

What each one is best for:

- **Best overall result:** Shotcut. A clean cut that starts and ends on a full sentence, synced subtitles, no keys.
- **Picking the moments for you:** OpenShorts, the only one that chose the clip and followed the speaker by itself. Its clips started mid-sentence.
- **A command line designed for scripts and agents:** OpenShot, with a YouTube Shorts export preset. Bring your own subtitles.
- **An MCP server inside a desktop editor:** Drift. On macOS it needs macOS 26.
- **A local CapCut-style editor:** Shorts, a young project that needed some setup.

## The numbers you need for a 9:16 crop

A 1920x1080 video is 16:9. A Short is 9:16, so you keep the full height and cut a slice of the width:

- Crop width = 1080 × 9 / 16 = **607.5**, so 607 or 608 pixels.
- Crop: **607x1080**, then scale to **1080x1920**.
- The x offset places the slice on the speaker: 0 is the left edge, 1313 (1920 − 607) the right edge, 656 the centre.

A Short can be up to 3 minutes long. Clips of 30 to 60 seconds were the target in our test.

## Step 1: subtitles with Whisper

All three methods below need an `.srt` file. Shotcut's macOS release bundles `whisper-cli` (whisper.cpp); these are the arguments Shotcut itself uses:

```bash
ffmpeg -i interview.mp4 -ar 16000 -ac 1 interview.wav
whisper-cli -m ggml-base.en.bin --output-srt --max-len 42 --split-on-word interview.wav
```

`--max-len 42` keeps each subtitle line short enough for a vertical screen. In our test, transcribing the 9:40 interview took 46 seconds on CPU. The same `.srt` works for the whole video, so you can pick the segment afterwards by reading it.

## Method 1: Shotcut's engine, melt (tested)

Shotcut saves projects as MLT XML, and `melt` renders them without opening the app. Write a project that takes the segment, crops it and burns the subtitles, then render:

```bash
melt short.mlt -consumer avformat:output.mp4 vcodec=libx264 acodec=aac crf=20
```

In the project, set the clip's `in` and `out` points (2:25 to 3:04.5 in our test), a crop filter of 607x1080, and the `subtitle` filter pointing at the `.srt`. Set the clip length explicitly: without it, our first render came out as a single frame.

## Method 2: OpenShot's command line (tested)

OpenShot 4.3 added a command line for scripts and agents that keeps a headless session and answers in JSON. The steps we ran, in order (see `doc/agent_cli.rst` in the repo for the full syntax):

1. `session start` to open a headless session.
2. `project profile set` to 1080x1920 at 30 fps (the built-in `09-16` profile).
3. `file import source.mp4`, then `clip add --start 145 --end 184.5`.
4. `clip set` with the scale and `location_x` that frame the speaker. Check with `timeline thumbnail`.
5. `edit apply` with a batch of `text.add` actions for the subtitles (OpenShot does not transcribe).
6. `export start --preset builtin:youtube_shorts --wait`.

Every command has its own help (`COMMAND help`) and a dry-run mode, which made the validation errors easy to fix. On Apple Silicon only the x86_64 build exists, so it runs through Rosetta: the 40-second export took 4.5 minutes.

## Method 3: plain FFmpeg (not part of the test)

If you only need cut, crop and subtitles, FFmpeg does it in one line:

```bash
ffmpeg -i interview.mp4 -ss 145 -to 184.5 \
  -vf "crop=607:1080:656:0,scale=1080:1920,subtitles=interview.srt" \
  -c:v libx264 -crf 20 -c:a aac short.mp4
```

Putting `-ss` and `-to` after `-i` keeps the original timestamps, so the subtitles from the full-video `.srt` stay in sync. Change `656` to move the crop onto the speaker.

## Frequently asked questions

**What is the best open-source video editor for YouTube Shorts?**
In our test, Shotcut made the best Short of the editors we tried: 39.5 seconds, 9:16, synced subtitles, quality 4 out of 5, at $0 and in about 10 minutes, all from the command line.

**Can I make YouTube Shorts from the command line?**
Yes. Shotcut's `melt`, OpenShot's `--cli` and FFmpeg all cut, crop to 9:16 and burn subtitles without opening an editor. Shotcut also bundles `whisper-cli` to make the subtitles.

**Which open-source tool picks the best moments of a long video automatically?**
OpenShorts was the only one in our test that chose the moments and followed the speaker by itself. It used Gemini (about $0.01) and its clips started and ended mid-sentence. More tools of this kind are in [Short clipping](../README.md#short-clipping).

**How do I add subtitles to a Short automatically?**
Transcribe with Whisper (`whisper-cli` or `faster-whisper`) to an `.srt` file, then burn it in with the editor's subtitle filter or FFmpeg's `subtitles` filter. Keep lines short (around 42 characters) for a vertical screen.

**Do these editors need API keys or a paid account?**
No. Shotcut, OpenShot, Drift and Shorts ran locally at $0. Only OpenShorts called a paid API, for about $0.01.

**Is OpenCut a usable CapCut alternative today?**
Not when we checked on 2026-12-17: it is being rewritten and its editor was not available. Shorts (MarioRodrigues10) worked as a local CapCut-style editor, after some setup.

---

Back to [Awesome YouTube Automation](../README.md). The full write-up of this test, with ten projects tried, is on [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
