# Tested

Projects marked **Tested** or **Tested, with fixes** in the list were installed and run following only their own README. Each test has its own report in this folder, named `owner--repo.md`.

## What we check

| # | Check | Pass when |
|---|---|---|
| 1 | Install | The README's install steps work on a clean machine without extra fixes |
| 2 | First run | The quickstart or first example produces its output |
| 3 | Main claim | The first sentence of the README holds: it does what it says it does |
| 4 | YouTube | Any upload, scheduling or data step uses the official YouTube API |
| 5 | Keys and cost | Every API key it needs is listed in the README, and the cost of one run is recorded |
| 6 | Output | The result could be published on a channel as is, or the report says what was missing |

There are two marks:

- **Tested**: checks 1 to 4 pass with nothing changed.
- **Tested, with fixes**: the project did its job, but only after a small workaround that the report describes step by step, such as replacing a broken pinned dependency, using another official build, or setting by hand a value the tool got wrong.

Checks 5 and 6 are recorded in the report but do not decide the mark.

## Rules

- We test a fixed commit and write it down. A new major release gets a new test.
- We record the date, the operating system, the hardware, the keys used and the money spent.
- We don't change the project's code. If a workaround was needed, the mark is **Tested, with fixes** and the report says exactly what we did.
- Uploads go to a private test channel, never public.
- A failed test is not published as a failure in the list; the project just stays unmarked and the author gets the report if they want it.

Template: [TEMPLATE.md](TEMPLATE.md).

## Reports

| Project | Date | Mark | Report |
|---|---|---|---|
| Shotcut | 2026-12-17 | Tested | [mltframework--shotcut.md](mltframework--shotcut.md) |
| OpenShot | 2026-12-17 | Tested | [openshot--openshot-qt.md](openshot--openshot-qt.md) |
| OpenShorts | 2026-12-17 | Tested, with fixes | [mutonby--openshorts.md](mutonby--openshorts.md) |
| Drift | 2026-12-17 | Tested, with fixes | [cutwire-studios--drift.md](cutwire-studios--drift.md) |
| Shorts | 2026-12-17 | Tested, with fixes | [mariorodrigues10--shorts.md](mariorodrigues10--shorts.md) |

These five come from one hands-on test: the same 9:40 interview turned into a 9:16 short with subtitles. The write-up with all ten projects tried is on [Open Source Hub](https://theopensourcehub.com/benchmarks/best-open-source-shorts-video-editors).
