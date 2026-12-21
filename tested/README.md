# Tested

Projects marked **Tested** in the list were installed and run by hand, following only their own README. Each test has its own report in this folder, named `owner--repo.md`.

## What we check

| # | Check | Pass when |
|---|---|---|
| 1 | Install | The README's install steps work on a clean machine without extra fixes |
| 2 | First run | The quickstart or first example produces its output |
| 3 | Main claim | The first sentence of the README holds: it does what it says it does |
| 4 | YouTube | Any upload, scheduling or data step uses the official YouTube API |
| 5 | Keys and cost | Every API key it needs is listed in the README, and the cost of one run is recorded |
| 6 | Output | The result could be published on a channel as is, or the report says what was missing |

A project is **Tested** when checks 1 to 4 pass. Checks 5 and 6 are recorded in the report but do not decide the mark.

## Rules

- We test a fixed commit and write it down. A new major release gets a new test.
- We record the date, the operating system, the hardware, the keys used and the money spent.
- We don't fix the project to make it pass. If we had to change something, the check fails and the report says what.
- Uploads go to a private test channel, never public.
- A failed test is not published as a failure in the list; the project just stays unmarked and the author gets the report if they want it.

Template: [TEMPLATE.md](TEMPLATE.md).
