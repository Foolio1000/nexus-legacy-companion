# Nexus Legacy Companion

A browser userscript for the space strategy game Nexus Legacy, and a case study in running a software project with a team of AI agents.

I wanted the game's interface to do more of the bookkeeping for me, so I started specifying improvements and directing Claude agents to build them. About ten weeks later the result is a 47,000-line script with more than 600 browser tests, a style guide and a release process that still takes two words from me.

This repository describes the product and how it was built. The source code lives in a private repository.

| | |
|---|---|
| Timeline | About ten weeks, starting at version 0.1 in early October 2026, with development ongoing. |
| Releases | 250 versions of the unified script in 53 days (Oct 25 to Dec 16, 2026) |
| Delivered requirements | About 1,720, each with an ID that follows it from idea to release note |
| Source | About 47,000 lines of JavaScript in 138 modules, built into one userscript |
| Automated tests | 621 browser tests, plus a second full run with the data layer switched off, before a release can be published |
| Team | One person as product owner, about 25 AI agents with standing roles |
| Routines | About 30 scheduled jobs that run on their own. Product: nightly test runs, live checks, flaky-test tracking, code reviews and game-data sync. Framework: retrospectives, rollover, memory health, mirror and drift checks, and monitors that watch the routines |

Since the first version of this write-up on November 15:

| | Nov 15 | Dec 16 |
|---|---|---|
| Releases of the unified script | 127 | 250 |
| Requirements delivered | about 960 | about 1,720 |
| Lines of source | about 34,000 | about 47,000 |
| Modules | 110 | 138 |
| Browser tests | 288 | 621 |

## What the script does

Nexus Legacy is a browser game about running a space empire: planets, moons, fleets, research, trade and combat. A mid-game account means dozens of timers and hundreds of small decisions a day, spread over many screens.

The script runs inside the game page and extends the game's own interface rather than replacing it. It adds tables, buttons, badges and dialogs in the game's own look, and each feature can be switched on or off.

### Badges

Every item in the game's menu gets a single badge that counts what's waiting on you: an idle shipyard, a full storage, a dig site ready, a fleet that needs a decision. Badges are counted from the data the game already loads, clear on the action that resolves them, and link to the exact planet and tab. Routine notifications are silenced, so a badge only shows up when something needs you.

### Table View

Card-heavy pages (buildings, research, artifacts, shipyard, fleets, moons, reports) gain a Table View built on one shared renderer: the same fonts, colours, buttons, sorting and filters everywhere, remembered per table, and fast with thousands of rows.

### Fleet launches

One shared fleet dialog serves every mission: attacks, transfers, mining, PVE, patrols and artifact deliveries. It fills in defaults, shows fleet slots, travel time, fuel and arrival, and warns before a costly mistake. One click mode sends routine missions with the defaults and still opens the dialog if anything looks wrong.

### Fleet activity

Active missions, reports, Genesis, Salvage Patrol, Xenoarchaeology, Mining and other PVE modes each get a tab with a sortable table and the next decision called out. Battle reports show losses and gains at a glance.

### Moving resources

A Transfer tab works out which planets, moons and outposts are over or under their thresholds and proposes the shipments. Saved routes and a "bring missing resources" button cover the common cases.

### Command Center

One page shows fleets, resources, research and build queues for every planet, with return-on-investment figures for buildings and research.

### Alliance

An "Ask for help" bar under your active building and research sends the game's own help request in one click, then shows how many allies are on site or en route and how much time they've saved.

### Attacks

When an attack is incoming, a banner shows what's at risk and offers the two or three useful responses. Station defense and offense pages track every contested station, with the reinforcement numbers already worked out.

### Intel

Spy reports become sortable tables with a change-since-last-report view, and a target list keeps notes, timers and the latest report for each target.

### Updates

The script updates itself, shows a small bar when a new version is available, and links to the release notes. A second bubble shows which build of the game itself is running, and turns amber for a day when the game updates.

## How it is built

Each feature area is its own numbered module. A build script joins them in order, wraps each in its own scope so names can't collide, stamps the version, and checks the result. A small core gives every module the same tools: a feature registry with an on/off switch and error isolation per feature, a watcher that re-applies changes when the game redraws, shared styles, settings, a table renderer and a fleet dialog.

All game data goes through one data layer. It listens to the data the game page already loads and shares it between features, so most features make no requests of their own. Each dataset has one entry that says where it comes from and how fresh it must be, and everything the script saves in the browser is listed in one storage registry. A data owner signs off every new read or saved key before it is built.

Each of the 621 tests loads the built script into a headless browser against a mock of the game page, at the screen size I actually play at, and checks behavior and layout. A style check fails the build on overlapping elements, misaligned numbers or rows that wrap. Lint passes enforce rules that came out of real bugs. If any test fails, the build is deleted.

A release is still one command, but it only runs after a pre-publish gate passes and a QA agent signs off. Installed copies update themselves.

More detail: [the pipeline](docs/pipeline.md).

## How the work is organized

I act as product owner. I write requirements, answer design questions, and decide when to build and when to release. The agents do the rest.

I didn't design the working model that lets about 25 of them share one codebase. It grew: almost every rule below was added after something went wrong without it, and it still changes most weeks. Here's where it stands today:

- A coordinator takes my requests, routes each to the right owner, and reports status as a single list of what needs me.
- Standing owners each own a set of modules. Feature owners cover areas of the game. Shared owners cover what every feature uses: look and feel, fleet dialogs, the data model, fleet availability and badges.
- Owners never edit the source directly. They hand Core a patch, and Core applies it exactly or sends it back.
- One Core agent is the only one that builds and publishes, so there's one path to production.
- A QA agent signs off every release before it's published, and checks it in the live game afterwards.
- A tracker holds every requirement and its status. Nothing is built without an approved row.
- A style guide records every recurring design decision I make, so I'm asked once.
- Nothing new is coded until I say "build", and nothing ships until I say "push". Bugs the agents find themselves are fixed without asking me and ship with the next push.

More detail: [the working model](docs/working-model.md).

## The routines

About thirty scheduled jobs run without me asking. They fall into two groups: one keeps the product safe to ship, the other keeps the AI team running and healthy.

**Product (NL Companion).** A full test run and a run with the data layer switched off happen every night against the live release, and a QA agent checks every release in the live game. Tests that needed a retry are logged and sent to their owners. Each owner reviews what shipped in its area on a fixed weekly or fortnightly slot, and game data is synced every day.

**Framework (how the AI team runs).** A retrospective looks across the whole project every Monday, and a summary of the week's findings reaches me on Friday. A weekly rollover restarts each role with a clean context. Memory is checked, mirrored and compared against its originals every night. A monitor checks every morning that each job ran and succeeded, and a watchdog checks the monitor.

Reviews and audits only recommend: nothing they find changes the code or the process until I approve it.

The full list, with what each one does and why: [the routines](docs/routines.md).

## What I learned

- Early on, a new agent was opened for each task, and their work overlapped on shared files. Giving every module exactly one standing owner removed most of the rework.
- Owners copying whole files into the source once wiped out each other's edits. Switching to small patches that apply exactly or not at all ended that.
- Each time I answered the same design question twice, the answer went into the style guide. The agents stopped asking and the interface became consistent.
- "Build" and "push" each mean one precise thing, so I can approve work in seconds without reading a paragraph first.
- Running the full suite on every release stopped scaling. Running only the tests a change can affect, plus a full run every night, cut release time without losing coverage.
- The pre-publish gate is a list of rules that were each broken twice and then turned into automated checks.
- One release had to be rolled back. The review that followed added gates so the same kind of change can't ship untested again.
- The process grew rather than being designed: each problem added a rule, and rules broken twice became checks. A standing retrospective, with nothing adopted until I approve it, kept that growth deliberate.

## Release history

[Release highlights](RELEASES.md) summarizes the project by milestone, from version 0.1 through 250 versions of the unified script.

## Notes

This is a personal fan project. It is not affiliated with or endorsed by the makers of Nexus Legacy. Details about other players, game internals and source code are intentionally left out of this repository.
