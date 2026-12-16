# The routines

The project runs on a set of scheduled jobs as well as on requests. Twenty-eight of them run on their own, at fixed times, and like the rest of the working model, they were added one at a time as the project needed them. This page lists what they do and why. All times are Pacific.

The routines fall into two groups. The first keeps the product safe to ship. The second keeps the AI team itself running and healthy.

# Product (NL Companion)

20 scheduled jobs. Shipping the script safely: nightly full and data-off test runs, a live check after every release, flaky-test tracking, owner code reviews driven by refactor signals, and a daily sync of game data.

## Keeping the code safe

| Routine | When | What it does | Why |
|---|---|---|---|
| Daily safety run | Every day, 4:00 AM | Runs the full browser test suite against the live release, then runs it again with the data layer switched off | Releases only run the tests their change can affect. The nightly full run catches whatever that scoping misses, and the pre-publish gate refuses a release if the last run is more than a day old |
| Post-release live check | After every release | QA opens the live game read-only, confirms the new version is installed, and goes through a checklist for the pages that changed. If the new version hasn't arrived, it checks again after 30 minutes, then 1, 2, 4 and 8 hours, with a last try at 24 hours | Tests run against a mock of the game. This is the check against the real one, and the next release into the same area waits for it |
| Flaky test tracking | Every build and every nightly run | Logs every test that needed a retry and sends its log to the test's owner. A test retried three nights running becomes a bug | Retries hide real timing bugs if nobody looks at them |

## Code reviews

| Routine | When | What it does | Why |
|---|---|---|---|
| Shared owner reviews | Weekly, one owner a day, Monday to Friday mornings | Look and feel, fleet dialogs, the data model, badges and fleet availability each review what shipped in their area that week | Shared code is used by every feature, so drift there spreads fastest |
| Feature owner reviews | Every two weeks, only if something shipped in that area | Each feature owner reviews its own modules for simpler code, dead code, copies of shared logic and notes that no longer match | Small problems are cheaper to fix while the change is still fresh |
| Refactor signals | Checked in every review | Six signals (repeat bugs, rework, duplication, module growth, switches left on, slower tests) each open a refactor proposal with the evidence | So a refactor is proposed because of numbers, not because code looks untidy |

Reviews only recommend. Every finding goes into the tracker as an idea, and nothing changes until I approve it.

## Game data

| Routine | When | What it does | Why |
|---|---|---|---|
| Daily activity log | Every afternoon | Appends new results from patrols, ruins and similar missions to a log sheet | Later analysis of those missions is based on the log |
| Daily values sync | Every afternoon | Copies the resource values I maintain into the files the script and the analysis use | One place to change a value, and everything that uses it stays in step |

# Framework (how the AI team runs)

8 scheduled jobs. Running a team of agents that maintains itself: a weekly retrospective and summary, a rollover that restarts roles with a clean context, nightly memory checks, mirroring and drift checks, and monitors that watch the routines themselves.

## Weekly retrospective and summary

| Routine | When | What it does | Why |
|---|---|---|---|
| Weekly retrospective | Monday morning | Looks at trends across the whole project and how the agents work together, and adds a digest of new AI working practices | Process problems span owners, so no single review sees them |
| Weekly summary | Friday afternoon | The coordinator collects the week's review findings into one list for me | Reviews never change anything on their own. I decide what's adopted |

## Keeping the agents current

| Routine | When | What it does | Why |
|---|---|---|---|
| Weekly rollover | Sunday evening, in weeks with a release | Harvests lessons from each role, prunes memory, tidies files and tests, and restarts roles with a clean context | So any role can be handed to a fresh agent without losing track of the work |
| Daily memory health check | Every night | Checks the shared memory for size, duplicates and dead links, and does safe housekeeping | Every agent reads the shared memory, so it has to stay small and correct |
| Nightly mirror | Every night | Copies the project's memory and working files into my personal knowledge base | So the project's knowledge is also kept outside the project |
| Nightly drift check | Every night | Compares the copies with the originals and reports real differences | So the copies and the originals can't quietly disagree |

## Watching the routines themselves

| Routine | When | What it does | Why |
|---|---|---|---|
| Maintenance monitor | Every morning | Checks every scheduled job: did it fire on time, did it succeed, did its output change | A job that quietly stops is worse than no job, because everyone assumes it ran |
| Monitor watchdog | Every day, late morning | Checks that the maintenance monitor itself ran | So a stopped monitor doesn't go unnoticed |
| Monthly maintenance audit | First Saturday of the month | A full audit of memory, files, repositories and skills, with a numbered list of fixes for me to approve | Some problems only show up when everything is looked at together |
