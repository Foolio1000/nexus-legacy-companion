# The pipeline

How a request becomes a released feature. Every step below is carried out by an AI agent unless it says "I".

```
 Idea ──► Requirements ──► Design ──► Build ──► Push ──► Live ──► Review
 (I write)  (questions)   (mockups)  ("build")  ("push")  (auto-update)
```

## 1. Idea

I add a row to the tracker in plain language, for example "show the time left on the shipyard queue header". A requirements agent gives it an ID with a prefix for its feature area (such as `SH-030` for Shipyard) and routes it to the agent that owns that area. The ID follows the item all the way to the release notes.

## 2. Requirements

The owner reads the request, checks the style guide and its own notes, and asks me only what is really open. Every question comes with a recommended default, so I can answer a batch with the single word "defaults".

## 3. Design

For anything visual, the owner produces a mockup at my real screen size before coding, usually old and new side by side. Before a design is final, the owner reads how the game itself does it, so the feature works with the game rather than around it. If the work touches a shared area (table look, fleet dialogs, data loading or badges), the owner sends the shared owner a short note and gets back "fits", "use helper X" or "conflicts with Y". This is a check-in, not a sign-off, so it never blocks.

The default is minimal: build the feature asked for, plus only what is needed to use it.

## 4. Build

Nothing is coded until I say **build**. Then each owner with an approved design:

1. Codes its items as a patch against the current source, touching only its own modules.
2. Writes or updates a browser test for the new behavior. A bug fix needs a test that fails on the released build and passes with the fix.
3. Gets the data owner's sign-off if the patch adds a game read or saves anything in the browser.
4. Tries the patch on a copy of the source and runs the tests related to what it changed. A helper script finds them from the module names and requirement IDs.
5. Reports "ready" to Core.

Core lands every ready patch with a script that applies it exactly or not at all. A patch that no longer fits goes back to its owner.

Bugs the agents find on their own skip the "build" step: once ready, they go into the next release.

## 5. Push

Core builds as soon as the ready work is in, and QA reviews the build before I'm asked. Nothing is released until I say **push**. If something is still being coded, the push waits for it, so a release is never partial.

Core is the only agent that builds and publishes. The build command does the following, and stops at the first failure:

| Step | What it does |
|---|---|
| Join | Concatenates the numbered modules in order, each feature module in its own scope |
| Stamp | Writes the version into the script header. A version number can never be reused |
| Syntax check | Parses the whole script |
| Style lint | Fails on new breaks of the style guide that a machine can detect |
| Safety lint | Fails on a code pattern that once caused a serious bug |
| Strip comments | Removes every comment from the published copy, then parses it again |
| Manifest check | Fails if any test file isn't registered to run |
| Test | Runs the browser tests the change can affect, or all 621 when shared code changed. Any failure deletes the build |
| Data-off run | When data code changed, runs the suite again with the data layer switched off, to prove the fallback still works |

Then a pre-publish gate checks the build before it can go out:

| Check | What it checks |
|---|---|
| Tree | The current source builds to exactly this file |
| Landed | Every change to the source came through the landing script |
| Owners | Every module has an owner |
| Checks | Every item has a test, or a stated reason it needs none |
| Fixes | Every bug fix has a test that fails on the released build |
| Notes | The release notes name every item once |
| Unshipped | Unfinished work in the source is absent or switched off |
| Badges | Every badge clears on the action that resolves it |
| Daily | The nightly full run is less than a day old |

QA then reviews the build, the gate result and the notes, and writes "Signed off" before Core publishes. Release notes are written for players: short bullets grouped by area, rewritten to read naturally, with requirement IDs so any line can be traced back.

## 6. Live

Installed copies update themselves from the distribution repository, and the script shows a small bar when a newer version exists. Core tells every owner whose work shipped and gives me a short checklist of what to look at.

A QA agent then opens the live game in read-only mode, confirms the new version is running, and goes through a checklist for the pages that changed. It never clicks anything that changes game state. Bugs it finds go to the owner of the affected module as new tracker rows. The next release into the same area waits until this check has passed.

## 7. Review

- Each owner reviews what shipped in its area on a schedule and files recommendations as ideas. Reviews never apply fixes.
- Six refactor signals (repeat bugs, rework, duplication, module growth, stale switches, slow tests) trigger a refactor proposal with evidence.
- A weekly retrospective looks at trends across the whole project: rework, approvals per item, build count.

Nothing from a review changes the code or the process until I approve it.

## The test suite

Each test is a small script that launches a headless browser, serves a mock of one game page, injects the built userscript, and asserts on the result. Most tests also call a shared layout check that fails on overlapping elements, wrapped table rows and misaligned numbers.

What kept the suite fast and reliable as it grew from about 120 tests to 621:

- Tests run in parallel on one shared browser. A full run dropped from about 10 minutes to under 5.
- Tests start slowest first, by their last run time, so one slow test never holds up the end.
- The run's time zone is chosen so that it's always about noon, after a test failed once near midnight.
- During development, agents run only the related tests. A release runs the tests its change can affect, and the full suite runs when shared code changed and every night. This was the single biggest cost saving in the project.
- A failed test gets one serial retry to separate timing from real failures. Every retry is logged and sent to the test's owner, and a test that needs a retry three nights running becomes a bug.

## Safety rules

- Agents have read-only access to the live game. Only I play.
- A single word from me stops all browser activity by every agent at once, for moments when the game needs my full attention.
- The live script is never overwritten in place. A rollback is the old code published under a new, higher version, and QA checks the restored build like any other.
