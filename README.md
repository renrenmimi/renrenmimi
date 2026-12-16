<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="./assets/header-neon-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-neon-light.svg">
  <img alt="Weiren Feng — frontend / full-stack engineer, open to new-grad through mid-level roles in the SF Bay Area or Irvine, CA." src="./assets/header-neon-light.svg">
</picture>

<div align="center"><a href="https://renrenmimi.github.io/"><img alt="Open portfolio" src="./assets/dock-portfolio.svg" width="32.5%"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/fengweiren"><img alt="Open LinkedIn" src="./assets/dock-linkedin.svg" width="32.5%"></a>&nbsp;&nbsp;<a href="mailto:feng.weir@northeastern.edu"><img alt="Send email" src="./assets/dock-email.svg" width="32.5%"></a></div>

I build web apps end to end, and I turn what I learn into something you can click.

That habit turned into a set of interactive course sites. When I could not find a good
explanation of how an AI agent works, I built one that shows the `messages` array
growing in real time. Same for data structures, algorithms, Redis, TypeScript, and APIs.

**Open to frontend / full-stack roles — new grad through mid-level — in the SF Bay Area or Irvine, CA.**

---

### Things I've shipped

**[PetNote](https://petnote.vercel.app)** · pet-centric social app, multi-owner by design

Two people can co-manage one pet profile, which is where most of the difficulty is. Account
deletion writes a TTL tombstone, so a second open tab cannot bring the profile back. Counters
stay correct through a three-state `counted` marker that survives at-least-once and
out-of-order delivery, rather than by clamping at zero — clamping would hide a miscount
instead of fixing it. Invite codes are re-validated inside the transaction, so two people
redeeming the same code cannot both succeed.

<sub>`React 19` `Firebase` `Cloud Functions` `Tailwind 4` — 690+ commits</sub> · [live](https://petnote.vercel.app) · [repo](https://github.com/renrenmimi/PetNote)

**[AgentTape](https://agenttape.vercel.app)** · replay a Claude Code session that already happened

Drop a transcript on the page and step through the run: the messages array as it grew, the step
that blew up the context, and whether that payload is still being re-sent every turn since.
Compare two runs side by side, or index every session on the machine at once — all of it parsed
in your browser, so nothing is uploaded. `agenttape check` runs the same expectations from the
command line and exits non-zero when one breaks, so it can sit in CI.

<sub>`Next.js 15` `TypeScript` `Canvas` `File System Access` — 3 dependencies</sub> · [live](https://agenttape.vercel.app) · [repo](https://github.com/renrenmimi/AgentTape)

**[ToneDown](https://tone-down.vercel.app)** · a live tone coach for heated conversations

Acoustic and semantic signals combined into one score every two seconds, and every reminder opens
into a timeline explaining why it fired. The reducer never calls `Date.now()`; every transition
reads the timestamp off a `TICK` event instead, which is what lets the demo replay from a script
and keeps its 163 tests deterministic. Falls back from Groq Whisper to Web Speech to raw
loudness, so it still works with the network off.

<sub>`React` `TypeScript` `Groq` `Vitest` `Playwright`</sub> · [demo](https://tone-down.vercel.app/demo) · [repo](https://github.com/renrenmimi/ToneDown)

**[GreenLane](https://greenlane-beryl.vercel.app)** · immigration timeline tracker

Ten years of visa bulletin history, wait-time estimates, and official regulatory news.
The data covers US visa bulletins back to October 2015 and every Canadian Express Entry draw
since 2015. A scheduled job checks for new draws and rules; the State Department now blocks
scripted requests, so each new bulletin is imported by hand.

<sub>`Next.js 16` `Static generation` `Python` `GitHub Actions`</sub> · [live](https://greenlane-beryl.vercel.app) · [repo](https://github.com/renrenmimi/greenlane)

**[KOVA Flooring](https://www.kovaflooring.com)** · brand site and dealer portal, shipped for a client

The public brand site is statically exported, so there is no server to
run and Firebase never reaches the public bundle. Behind a login sits a dealer portal where each
dealer sees pricing for their own tier next to live inventory, plus an admin console for editing
price per product per tier and importing stock by CSV.

<sub>`Next.js 15` `Static Export` `Firebase Auth` `Firestore` `Cloudflare`</sub> · [live](https://www.kovaflooring.com)

**[Repo Time Machine](https://repo-time-machine.vercel.app)** · a playable history of a public GitHub repository

Three views over any public repository: Replay walks the default branch commit by commit, Compare
puts any two commits or tags side by side, and Insights tracks how size and structure moved. File
trees are rebuilt from checkpoints and diffs, with exact and reconstructed states labelled
separately. The GitHub token stays on the server, and a synthetic 16-commit demo runs without
spending GitHub quota.

<sub>`Next.js 16` `TypeScript` `GitHub REST API` `Vitest` `Playwright`</sub> · [live](https://repo-time-machine.vercel.app) · [repo](https://github.com/renrenmimi/RepoTimeMachine)

**[TaxLot](https://taxlot.vercel.app)** · investment tracking and tax estimates

Track investment lots, explain realized gains, and check wash sales across a household's
accounts. Import transaction CSVs, reconcile them against brokerage statements, and try a sale
before making it. A standalone TypeScript engine handles the calculations without depending on
the UI or the system clock. The bilingual Expo app keeps data in your browser, with versioned
backups and a single-writer guard so a second tab cannot overwrite your changes.

<sub>`TypeScript` `React Native` `Expo` `IndexedDB` `Jest`</sub> · [live](https://taxlot.vercel.app)

**[iCanDoIt](https://github.com/renrenmimi/iCanDoIt)** · a native macOS day planner

Attach a reward to each task; clear them all and the app throws confetti. Built with SwiftUI and
SwiftData as a plain Swift package. Two hidden flags do the testing: `--snapshot` renders every
screen offscreen to PNG without asking for screen-recording permission, and `--selftest` asserts
what screenshots can't prove, like drag-and-drop placement and schema backfill.

<sub>`SwiftUI` `SwiftData`</sub> · [repo](https://github.com/renrenmimi/iCanDoIt)

### Learning tools I built

Interactive courses and practice tools, with progress kept in the browser where applicable.

| | |
|---|---|
| [**BoxArrow**](https://boxarrow.vercel.app) | Bilingual system design through diagrams you can operate: follow requests across clients, servers and databases, then explore the tradeoffs behind the architecture |
| [**AgentLab**](https://agent-lab-blond.vercel.app) | 14 stops on tool-using agents: the messages array grows, and every turn re-sends all of it |
| [**DrillLab**](https://drill-lab-three.vercel.app) | 80 lessons across five tracks, then 105 recall questions, 148 exercises, 25 coding problems and 7 timed builds, ordered by six guided plans |
| [**DataData**](https://data-data.vercel.app) | 14 chapters of data structures: memory diagram first, then an animation you can step or predict, then Java/Python/JS side by side |
| [**AlgoAlgo**](https://algo-algo.vercel.app) | 13 chapters of algorithms: decision trees, DP tables and binary-search intervals replayed step by step, plus a race that bills each sort in comparisons and moves |
| [**APIer**](https://apier-eta.vercel.app) | HTTP → REST → GraphQL, against a mock API and request inspector that run in your own browser |
| [**TSer**](https://tser.vercel.app) | 12 chapters of TypeScript, with the real `tsc` running in a Web Worker and answering your edits |
| [**RedisVisual**](https://redis-visual.vercel.app) | Redis data structures, caching patterns, operations, review questions and a fault simulator in eight stops |
| [**Bug&nbsp;Museum**](https://bugmuseum.vercel.app) | six anonymized cases: reproduce the failure, compare fixes and run the regression test |
| [**SwiftLab**](https://renrenmimi.github.io/SwiftLab/) | takes iCanDoIt apart and rebuilds it, starting from one line of Hello world |

<sub>AgentLab's responses are recorded in `lib/scenarios/`, so it runs without an API key. Each
wrong answer in its exercises comes with an explanation of why it is wrong.</sub>

### Games and experiments

**[CyberFan](https://renrenmimi.github.io/CyberFan/)** — four cartoon appliances drawn in
1940s cel style, with working gears and no audio files: every sound is oscillators and
filtered noise, and the airflow is aimed at the camera instead of across it.

**[Renren Across Tabs](https://renrenmimi.github.io/renren-across-tabs/)** — open multiple browser
rooms and send a cartoon Renren from one tab to another. No account, no backend — just browser
tabs talking.

**[Avatar Dash](https://renrenmimi.github.io/avatar-dash/)** — a six-level platformer across three
worlds starring the dog in my avatar, with variable-height jumps, coyote time, buffered input, a
Dog Mode, and a best time and a ghost kept for every level.

Also: a [Dota-flavored snake](https://renrenmimi.github.io/dota-snake/) that calls your
killstreaks and keeps a record for each of four rank tiers,
[Gomoku](https://renrenmimi.github.io/Gomoku/) against a negamax opponent with alpha-beta pruning
and iterative deepening, a [neon Pong](https://renrenmimi.github.io/NEON-HOVER-PONG/) you steer by
hovering, [tank battles](https://renrenmimi.github.io/Tank/), two quick-draw duels for one
keyboard ([split-screen](https://renrenmimi.github.io/1v1/) and
[western](https://renrenmimi.github.io/1v1--2/)), an
[iaido duel](https://renrenmimi.github.io/IAI-SAMURAI-STRIKE/) decided inside a single window, a
[gravity-collapse survival](https://renrenmimi.github.io/SINGULARITY-Gravity-Collapse/) that
remembers your best runs, a [fluid sim](https://renrenmimi.github.io/fluid-simulation/), an
[n-body gravity sandbox](https://renrenmimi.github.io/particle-galaxy/),
[fireworks](https://renrenmimi.github.io/firework/), and a handful of cognitive drills. Most are a
single HTML file — open it in a browser.

---

### Reach me

[Portfolio](https://renrenmimi.github.io/) · [LinkedIn](https://www.linkedin.com/in/fengweiren) · [Email](mailto:feng.weir@northeastern.edu)

---

© 2026 Weiren Feng. All rights reserved. Published for reading and portfolio purposes; not
licensed for reuse, modification, or redistribution.
