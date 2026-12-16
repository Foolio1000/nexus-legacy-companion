# Release highlights

The project began at version 0.1 in early October 2026, about ten weeks before this page was last updated. It started as a handful of small scripts and was rebuilt as one unified script, version 0.5, on October 25. That script shipped 247 versions by December 16. This page summarizes the work by milestone. The full notes are written for players and list every change with its requirement ID.

## The first scripts (v0.1 to v0.4)

*Early October to Oct 24*

The detailed release notes begin with v0.5, so this phase is only outlined here.

- Five single-purpose scripts, each built and installed separately: a general interface cleanup, a task dashboard, a PVE dashboard, a PVP helper and an empire overview.
- They showed the ideas were worth having, and that extending the game's own pages worked better than separate dashboards.
- As they grew they began changing the same parts of the page and loading the same data twice, and every new feature risked breaking another script.

## One unified script (v0.5.0 to v0.5.60)

*Oct 25 to Nov 1*

- A core with a feature registry, a settings screen and a per-feature on/off switch replaced the separate scripts that had started to collide.
- The left menu, top banner and options panel were rebuilt in the game's own look.
- Buildings, Research and Shipyard got compact list views, filters and hide buttons.
- An Evacuate action moves ships and cargo out of harm's way, and the galaxy map got a systems table.
- Command Center: one page for the whole empire, with a to-do list, buildings, research and fleet composition.
- Each older script was replaced feature by feature, with a logged decision for every overlap.

## Delivery and scale (v0.5.61 to v0.5.100)

*Nov 2 to Nov 6*

- Continuous delivery (v0.5.68): builds publish themselves and installed copies auto-update. An in-game bar announces new versions with a link to the notes.
- Ready to share (v0.5.80): hard-coded numbers became settings, account-specific defaults were removed, and comments are stripped from the published script.
- A Transfer tab works out what each planet, moon and outpost needs or can spare, with saved routes.
- A badge registry gives every menu item one count, a hover that lists the causes, and a click that goes to the right place. Badges clear on the action that resolves them.
- An attack banner shows what's at risk, and a Fire Sale dialog and a station defense page bring the response down to a few clicks.
- Active wormhole runs are tracked, with a badge when one is waiting for a decision.
- Spy reports became sortable tables with previous and next, plus a quick-spy launcher.
- The full test suite became a required build step and style checks joined the build. The largest module was split into smaller files, and an error log was added to the settings screen.

## Consolidation (v0.5.101 to v0.5.116)

*Nov 6 to Nov 12*

- Release notes (v0.5.101) switched from one line per requirement to short grouped summaries for players.
- PVE moved into Fleet (v0.5.101): Pirates, Surveys, Debris, Mining and Ruins became Fleet tabs with Table View, and the old standalone dashboard was retired.
- One click mode launches routine missions with defaults. The dialog still opens if anything is off, and the riskiest mission types always open it.
- A bug that could mix data between planets was fixed at the root (v0.5.102), with a lint check added to the build so it can't return.
- Station defense, rounds 2 to 6: sections for at-risk, covered and resolved stations, reinforcement numbers from a shared combat model, recall buttons, and a matching page for our own attacks.
- Routine game messages are marked read silently, and each badge type has its own switch.
- Moons got a rebuilt scans table, thresholds for what each moon should keep, and one-click collection.
- The test suite was reorganized to run in parallel on a shared browser, more than halving its run time while it kept growing.

## Polish and standards (v0.5.117 to v0.5.126)

*Nov 12 to Nov 15*

- A target list page, with filters per section, timed hides, notes, and the latest report one click away.
- Our own attack and spy dialogs fill in the nearest source planet, fuel, travel time and arrival.
- The game's combat simulator fills itself from a spy report and your own fleet.
- One table standard (v0.5.124): every table in the script follows the same header, body, sorting and filter rules, with checks in the test suite.
- Times everywhere read in UTC, replacing a mix of local and server times.
- In Market, an Open Orders tab shows every open order on every hub in one read.
- Shared fleet availability (v0.5.126): one event-driven store replaced several timers that each counted free fleet slots their own way.
- Features were adapted to work on a second game server with different internals.

## Shared foundations (v0.5.127 to v0.5.183)

*Nov 16 to Nov 29*

- One table renderer (v0.5.134 to v0.5.135): every table in the script moved onto a shared renderer, with a lint that fails the build on a table that doesn't use it. Tables with thousands of rows draw only what's on screen.
- Standards for buttons, colours, times, planet links and section spacing, each written into the style guide and checked by tests.
- PVE and Mining launches moved onto the shared fleet dialog, and new Fleet tabs arrived for Genesis, Xenoarchaeology and Salvage Patrol.
- A redesigned Leader page with its own tabs, and a single crew table.
- A data model (v0.5.168 onward): one data layer for every game read, one registry for everything the script saves, a memory cap, and a data owner who signs off each new read or key.
- Fleet tracking was rebuilt on the data the game already loads, replacing several separate timers.

## Gates and scale (v0.5.184 to v0.5.215)

*Nov 29 to Dec 7*

- Scoped testing (v0.5.191): a release runs the tests its change can affect, the full suite runs when shared code changes, and a full run plus a run with the data layer switched off happens every night.
- A pre-publish gate (v0.5.192): the build must match the source exactly, every item needs a test, every fix needs a test that fails on the old build, and the release notes must cover every item once. QA signs off before anything is published.
- A release was rolled back for the first time (v0.5.210), with the old code published under a new version number. The review that followed added the gates that would have stopped it.
- Owners stopped editing the source directly (v0.5.214). They hand Core a patch, and a landing script applies it exactly or sends it back.
- PVP attack and raid dialogs, a Fire Sale box on every attack banner, and a Fleet Slots strip in every fleet dialog.

## Game updates and polish (v0.5.216 to v0.5.246)

*Dec 8 to Dec 16*

- Genesis Core rows, alerts and an attack dialog, and a Fleet Reports table with losses and gains.
- A Research Artifacts table with study, transcend and, later, one-click delivery of collection artifacts to a hub.
- Every Fleet badge is now counted from the game's own data, and a dig site ready badge was added.
- The Empire page was renamed Command Center, and one date and time format now applies everywhere.
- Bugs the agents find themselves now ship without waiting for me (v0.5.241). The first release under that rule carried 20 of them.
- A game build bubble shows when the game itself has updated, so a change in behavior can be traced to the game or the script.
- An "Ask for help" bar under the active building and research sends alliance help requests in one click.
- Dig sites got a fleet template per entrance type, and the game's own Send dig button now opens our dig dialog with it.

## By the numbers

| | |
|---|---|
| Unified script versions | 247 in 53 days |
| Requirements delivered | About 1,720 |
| Busiest release | 49 requirements (v0.5.101) |
| Tests on Nov 6 | About 120 |
| Tests on Nov 15 | 288 |
| Tests on Dec 16 | 621 |
