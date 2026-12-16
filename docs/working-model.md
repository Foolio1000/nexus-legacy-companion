# The working model

How one person and about 25 AI agents share a codebase. Nobody designed this model up front; it grew. Each rule below was added after something went wrong without it, and the table at the end shows the order they arrived in.

## Roles

```
                        ┌──────────────┐
            me  ◄─────► │ Coordinator  │
                        └──────┬───────┘
        ┌──────────────┬───────┴──────┬───────────────┐
  ┌─────▼─────┐  ┌─────▼─────┐  ┌─────▼─────┐  ┌──────▼─────┐
  │  Feature  │  │  Shared   │  │   Core    │  │  Service   │
  │  owners   │  │  owners   │  │ build and │  │   owners   │
  │           │  │           │  │  publish  │  │            │
  └───────────┘  └───────────┘  └───────────┘  └────────────┘
```

**Coordinator.** My single point of contact. It routes each request to the right owner, relays my "build" and "push", and keeps one list of exactly what is waiting on me.

**Feature owners.** About a dozen agents, each owning an area of the game end to end: its tracker rows, modules, notes and tests. Examples are Buildings, Research, Fleet tabs such as Mining and PVE, and Moons and Outposts.

**Shared owners.** Agents that own what every feature uses: look and feel (including the style guide), fleet dialogs, the data model, badges and notifications, and fleet availability. The data model owner signs off every new game read and every new saved key before it is built.

**Core.** Owns the core modules and the build and publish scripts. It is the only agent that writes to the source, builds, runs the release tests, and publishes.

**Service owners.** Requirements (tracker rows and IDs), QA (sign-off on every release and read-only checks of the live game), maintenance, a weekly retrospective, and a daily memory health check.

**One-off agents.** Opened for a single analysis or question and closed when it is delivered.

## Rules that make it work

**Every module has exactly one owner.** Only the owner changes it, by handing Core a patch. Work that needs another owner's file goes to that owner. A roster lists who owns what, and it is the only place that information lives.

**One path to production.** Owners never build a release. They stage a patch and report "ready", and Core lands it exactly or sends it back, then builds everything together. With one script, that means one build at a time and no merge surprises.

**Two gates, two words.** "Build" means code the approved designs. "Push" means release what is built. Neither implies the other, and an earlier approval never carries over to later work. Bugs the agents find themselves are the one exception to "build": they're fixed and go out with the next push.

**Rules become checks.** A rule broken twice becomes an automated check in the build or the pre-publish gate, so nobody has to remember it.

**Questions come with defaults.** An agent that needs a decision proposes one. "Defaults" accepts them all. Where an answer can be inferred from an earlier decision, the agent takes it and says so.

**Status lives in the tracker,** not in agent memory or chat, so any agent can be replaced without losing track of the work.

**Decisions live in documents.** Each kind of knowledge has one home:

| Kind of knowledge | Where it lives |
|---|---|
| How the project runs | Project instructions, read by every agent on every turn |
| How to do a task | Skills, loaded when the task comes up |
| Recurring design decisions | The style guide |
| How the game behaves | One game knowledge document, curated by one owner |
| What each module does | A notes file per module, kept by its owner |
| Lessons from mistakes | A learnings file per owner |
| Lasting preferences | A small shared memory with an index |

**Agents are replaceable.** Each owner keeps its files current enough that a fresh agent can take over. A periodic rollover does exactly that: it harvests lessons, prunes memory, and restarts each role with a clean context.

## How it changed

The project is about ten weeks old. The first weeks produced separate single-purpose scripts, and most of this model took shape after the move to one script in late October.

| When | Problem | Change |
|---|---|---|
| Late Oct | Several separate scripts collided on the same page | One unified script built from modules, with a single Core builder |
| Late Oct | Layouts looked right in tests and wrong on my screen | Every test runs at my real screen size and fails on overlap |
| Early Nov | Installing each build by hand was slow | Continuous delivery with self-updating installs |
| Early Nov | The same design questions kept coming back | A style guide that agents apply without asking |
| Early Nov | Process changes piled up informally | A weekly retrospective. Nothing is adopted until I approve it |
| Early Nov | Releases shipped partial work | A pre-push checklist and a rule that a push waits for work in progress |
| Early Nov | A bug mixed data between planets | One shared source for "which planet is on screen", enforced by a lint |
| Mid Nov | Every agent ran the full test suite | Related tests during development, full suite only at release |
| Mid Nov | Task-based agents overlapped on shared files | Standing owners with a roster, plus check-ins with shared owners |
| Late Nov | Every feature read and saved game data its own way | A data model with one data layer, one storage registry and an owner who signs off each new read |
| Late Nov | Releases went out after an agent said they looked fine | A pre-publish gate and a QA sign-off before every publish |
| Early Dec | Full test runs on every release took about 18 minutes | Scoped tests per release, with a full run and a data-off run every night |
| Early Dec | A release had to be rolled back | A root-cause review and new gates for the kind of change that caused it |
| Early Dec | Owners copying whole files wiped out each other's edits | Owners hand Core small patches that apply exactly or not at all |
| Mid Dec | Agents waited on me to approve fixes for bugs they found | Bugs found by agents ship with the next push without my approval |

## What I do

- Write requirements in plain language.
- Answer design questions, usually by accepting a default.
- Say "build" and "push".
- Look at a short checklist after each release.
- Use the result in the game and report what feels wrong.
- Approve or decline changes to the process itself.

Most of that happens a few minutes at a time.
