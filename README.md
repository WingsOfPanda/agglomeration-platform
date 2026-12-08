# agglomeration-platform

A Claude Code plugin that orchestrates other model CLIs — `codex`, `claude`, `agy`, `opencode` — as
tmux panes you can attach to. You type `/ap:quick`, `/ap:implement`, `/ap:design`, `/ap:explore`,
`/ap:fast-explore`, `/ap:autoresearch` and the rest in a Claude Code session; that session briefs the
workers, verifies what they produce, and finishes the run.

## Install

```text
/plugin marketplace add WingsOfPanda/agglomeration-platform
/plugin install ap@agglomeration-platform
```

## Update

`/plugin` → update `ap` → `/reload-plugins`.

If your Claude Code sets `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE=1`, an update can leave you
on a stale clone that `/plugin marketplace update` cannot recover. Re-add the marketplace once:

```text
/plugin marketplace remove agglomeration-platform
/plugin marketplace add WingsOfPanda/agglomeration-platform
```

## Requirements

- Claude Code, with plugins enabled.
- tmux 3.0 or newer — every worker is a real pane, and an attached run splits the hub's own pane, so
  the hub session must itself run inside tmux; a `--detached` launch only needs the binary on `PATH`.
- At least one model CLI on `PATH`, installed and logged in — `codex`, `claude`, `agy` or
  `opencode`. Workers inherit your existing CLI auth; an unauthenticated CLI shows up as a worker
  that never reports ready (a bootstrap timeout), not a clear error. Run `/ap:check` to see what is
  available.
- node 18.17 or newer — the plugin is one bundle run by `node`.
- Inline shell execution enabled. Each `/ap:*` command expands its directive through `!` lines in
  the command file. With `disableSkillShellExecution` set, those lines are replaced by a placeholder
  and the command has nothing to act on; it will tell you so and stop.
- No Bash `ask` or `deny` permission rule matching `node …/dist/ap.cjs directive …`. Rules are
  evaluated deny, then ask, then allow, so an `allow` rule does not override a matching one, and any
  `/ap:*` invocation then aborts with `Shell command permission check failed`. Remove or narrow the
  rule.

Workers act on your repository unattended and reach the network. Point them only at repositories and
tasks you would trust an unattended agent with.

## The picture

```mermaid
flowchart LR
    subgraph hub["Claude Code session (the hub)"]
        CMD["/ap:* command"] --> CS["dist/ap.cjs"]
    end
    CS <-->|"inbox.md / outbox.jsonl / status.json (atomic file IPC)"| S[("state dir<br/>&lt;repo&gt;/.ap/")]
    CS -->|"tmux split / send-keys"| W1
    CS -->|spawn| W2
    subgraph tmux["tmux panes (attach & watch)"]
        W1["worker: codex TUI"]
        W2["worker: claude TUI"]
    end
    W1 <--> S
    W2 <--> S
```

What your terminal actually looks like mid-run — the hub keeps its pane, every worker is a real
pane with a color-coded border label:

```
┌──────────────────────────────┬──────────────────────────────┐
│ hub — Claude Code            │ amber-mike:codex:topic       │
│ > /ap:design "..."           │  codex TUI, working…         │
│   design review-wait …       │                              │
└──────────────────────────────┴──────────────────────────────┘
```

And the intended flow between commands:

```mermaid
flowchart LR
    E["/ap:explore<br/>survey the landscape"] -->|design-handoff.md| D["/ap:design<br/>buildable design doc"]
    D -->|"docs/ap/specs/&lt;date&gt;-&lt;topic&gt;-design.md"| I["/ap:implement<br/>code on a branch + PR"]
    Q["/ap:quick<br/>small unattended change"] -.->|no research, no doc| PR[(branch / PR)]
    I --> PR
    A["/ap:autoresearch<br/>metric-driven experiment loop"] -.->|findings only| D
    B["/ap:bridge<br/>same, but in another repo"] -.-> PR2[(PR in repo B)]
```

`check` / `list` / `job` / `review` / `stop` are the operational glue around all of it.

---

## Five-minute start

1. Install (above), open a Claude Code session **inside tmux** in the repo you want to work on.
2. `/ap:check` — verifies tmux/state/config, detects model CLIs, lets you pick the provider set.
3. `/ap:quick "rename FooService to BarService and fix all call sites"` — one worker implements
   it unattended on its own branch; the hub briefs, verifies, and (by default) pushes + opens a PR.
   For a first try on a repo you care about, add `--no-finish` — the branch stays local and nothing
   is pushed until you say so.
4. Watch it live: the worker is a tmux pane — click into it or `tmux select-pane`.
5. `/ap:list` shows active workers; `/ap:stop <topic>` tears down and archives.

When the task needs research before code, use the pipeline instead:
`/ap:explore` → `/ap:design` → `/ap:implement` (worked example below). When a run will take
hours, add `--detached` — it moves the whole pipeline into its own tmux session and gives you
your session (and your checkout) back ([details](#detached-jobs---detached)).

---

## Which command do I want?

| You want… | Reach for |
|---|---|
| A small, clearly-specified change made unattended | [`/ap:quick`](#apquick) |
| To survey SOTA / think from multiple angles, **without** committing to a plan | [`/ap:explore`](#apexplore) |
| A small idea, a fast landscape — two workers, one pass, a handoff | [`/ap:fast-explore`](#apfast-explore) |
| A buildable, audited design doc ("design X", "should we adopt X?") | [`/ap:design`](#apdesign) |
| To turn a design doc into code, cross-verified, on a branch | [`/ap:implement`](#apimplement) |
| A run that takes **hours** — without holding your session hostage | [`--detached`](#detached-jobs---detached) + [`/ap:job`](#apjob) |
| A metric-driven experiment loop that never touches real code | [`/ap:autoresearch`](#apautoresearch) |
| The same orchestration, but the work belongs in a *different* repo | [`/ap:bridge`](#apbridge) |
| Health check + pick which model CLIs to use | [`/ap:check`](#apcheck) |
| See / end running workers | [`/ap:list`](#aplist) · [`/ap:stop`](#apstop) |
| Review the problems your past runs recorded | [`/ap:review`](#apreview) |

---

## Commands

### `/ap:quick`

```
/ap:quick "<task text>" [--detached] [--provider codex|claude|agy|opencode] [--no-finish] [--stash-wip]
```

The light pipeline: **one worker implements a clear single-repo change unattended** on its own
`feat/quick-<topic>` branch — no research, no design doc, no interactive gates. The hub writes the
brief, waits, verifies, and finishes.

- **Finishing is the default**: with a git remote, the branch is pushed and a PR opened; without
  one, the branch is kept and your starting branch restored. `--no-finish` keeps it local.
- `--stash-wip` parks any pre-existing uncommitted WIP in an identity-checked git stash before the
  branch forks, so the PR carries only the worker's commits, and restores it at finish.
- You get: the branch/PR, a `SUMMARY.md`, archived worker state, and forensics for `/ap:review`.

`--detached` runs the whole thing as a background job in its own tmux session and worktree —
see [Detached jobs](#detached-jobs---detached).

When the task is fuzzy, contested, or architectural — don't `quick` it; run the pipeline.

### `/ap:explore`

```
/ap:explore <topic — what to survey / think deeply about> [--detached [--budget-hours N]]
```

Deep multi-aspect exploration: N workers research the topic in parallel (with a literature-weight
classifier steering how academic each worker goes), then the hub synthesizes a landscape draft,
runs a confidence gate, and — unless the gate passes — sends **every worker back as an adversary
against the synthesis**, with rebuttal, gap-enrichment, and sign-off rounds. The hub itself never
retrieves; workers are the only searchers.

- You get (in the archived run dir): `landscape-<date>-<topic>.md` (approaches, tradeoff matrix,
  contested claims, citations), `design-handoff.md` (the seed for `/ap:design`), and a
  per-worker contribution scoreboard. The Conclusion is printed to chat.
- The suggested next step is printed verbatim: `/ap:design <archive>/design-handoff.md`.

Explore answers *"what's out there and what should we think?"* — it deliberately does **not**
produce a buildable plan. That's design's job. When the idea is small and the question is only
"is this worth a design doc", run [`/ap:fast-explore`](#apfast-explore) instead.

`--detached` runs it as a background job in its own tmux session, watched from
[`/ap:job`](#apjob): the framing interview is skipped, each grill round parks for you to answer
through `/ap:job relay`, and the result is shown from the run's `present.md`. There is no worktree:
the workers read your **live checkout**, so your edits are visible to them and switching branches
mid-run changes what they read.

### `/ap:fast-explore`

```
/ap:fast-explore <topic — a small idea> [--detached [--budget-hours N]]
```

The short path through explore's own machinery: two pinned workers (`claude` on the literature,
`codex` on the repository's code) research in parallel, cross-verify each other's solo claims, and
the hub writes one landscape doc and the handoff. No confidence gate, no adversary round, no
framing or grill interview — the only questions are a worker's own and the one-time forensics
consent, and a run is minutes rather than an hour.

- You get the same two artifacts in the same archived run dir: `landscape-<date>-<topic>.md` (with
  an explicit "adversary phase not run" note) and `design-handoff.md`, whose `mode=` reads
  `fast-explore`. The Conclusion is printed to chat.
- State, archive and forensics are explore's — `/ap:list`, `/ap:stop` and `/ap:review` see it as an
  explore run.
- For a real survey — several angles, an adversary-tested landscape — use
  [`/ap:explore`](#apexplore).

`--detached` runs it as a background job in its own tmux session, watched from
[`/ap:job`](#apjob); a worker's question parks for you there. There is no worktree: the workers
read your **live checkout**, so your edits are visible to them and switching branches mid-run
changes what they read.

### `/ap:design`

```
/ap:design <topic — what to design, or an explore handoff path> [--detached [--budget-hours N]]
```

The **hub** researches and writes the **deploy-schema design doc** itself (Problem / Goal /
Architecture / Components / Testing / Success Criteria), its Testing section naming the repo's
full-suite command in a `Suite:` bullet that `/ap:implement` runs verbatim; one **reviewer**
(`codex`) attacks it —
every finding with evidence and a concrete fix — and the hub fixes or rebuts each one. One worker,
one worker turn: no second round, no mid-run questions except the reviewer's own. The doc must pass
a mechanical deploy-audit gate (the six exact headings, no placeholders), and it is exported right
after that first audit — before the reviewer is spawned — so nothing later can lose it.

- You get: `docs/ap/specs/<date>-<topic>-design.md` — exported into your repo as the primary,
  discoverable copy — plus the full research trail in the archived run dir.
- Feed it an explore handoff for grounded research, or a raw topic for a fresh investigation.
- Every path the doc's Components section cites must exist in the checkout: the design audit (and
  `implement`'s later audit of it) warns on each one that does not, since a phantom path costs the
  implementing worker a question round. Tag a line `[on-box]` for paths that deliberately live
  elsewhere — a box-local config, a sibling repo — and that line is exempt. The warning never fails
  the run; the deploy-audit gate alone decides pass/fail.

`--detached` runs it as a background job in its own tmux session, watched from
[`/ap:job`](#apjob); the reviewer's question parks for you there. There is no worktree: the job hub
itself writes the doc from your **live checkout**, and its reviewer reads the same one, so your
edits are visible and switching branches mid-run changes what they read. The exported doc lands
uncommitted in your checkout — commit it before `/ap:implement --detached`, which refuses an
uncommitted doc.

### `/ap:implement`

```
/ap:implement [<design-doc-path>] [--detached] [--no-branch] [--topic <slug>] [--max-rounds N]
```

Turns a deploy-schema design doc into code, single-repo. The doc is **audited first** (schema
gate); one worker plans, implements, and self-verifies on `feat/implement-<TOPIC>` while the hub
**cross-verifies with its own independent test re-run** once the read-based cross-verify is clean
— the worker's green log is a claim, not evidence — and drives a bounded fix-loop (default 5
rounds). Worker objections and questions are relayed to you with verified claims attached.

- With no doc path, the newest exported design doc is offered.
- Ends with a scope-conformance check and a summary, then a finish menu —
  **merge / push+PR / keep / discard** — then forensics, teardown, archive.
- The worker pane stays attached the whole run; `tmux select-pane` to watch it code.

### Detached jobs: `--detached`

An attached run holds your session for its whole duration and dies with it. `--detached` hands the
**entire pipeline** — not just the worker — to a **job hub**: a `claude` TUI spawned into a
detached tmux session `ap-<topic>`, which runs the same directive itself and spawns its own worker
beside it. Your session gets the launch back in about a minute and keeps only a cheap watch:
when a job-records directory (`~/.agents/job-records/`, else `~/.claude/job-records/`) exists
and the launch is inside tmux (the job-watch mod's
convention), the job record (`WATCHER=record`), which survives a restart of your session; otherwise
a background shell that costs nothing while it waits, and `/ap:job attach` re-arms it after a
restart while the run itself never notices.

The job hub runs your session's model and effort: `spawn` reads the effort from `CLAUDE_EFFORT` and
the model from your session's newest reply, and prints one line naming both. A value it cannot find
is left to Claude Code's default. The workers the job hub spawns run the worker model (see
[Operating & tuning](#operating--tuning)).

The envelope below is an `implement` or `quick` job's. An `explore`, `fast-explore` or `design` job
has no worktree, branch or finish step: its workers read your live checkout (see those commands).

```
your session (the origin hub)             tmux session ap-<topic> (detached) — one window
  /ap:implement <doc> --detached  ──▶     left:  claude TUI — the job hub, runs the pipeline
  /ap:job status|attach|relay             right: the lead worker's TUI, and on a fanned-out
  …free for other work…                          implement run one more pane per slice worker
                                          (tmux attach -t ap-<topic> to watch them all, live)
```

The unattended envelope is deliberately tighter than an attended run:

- **The run gets its own checkout.** `job start` forks your committed HEAD into a worktree at
  `.ap/worktrees/<topic>` and points the worker there (born on a throwaway `base/<topic>` branch;
  `node_modules` is hardlink-cloned when present, so the suite runs immediately). *Your* checkout
  stays yours for the whole run: edit it, switch branches, start other runs — just don't check out
  the run's own `feat/...` branch, and leave that topic's `.ap` state alone. Your uncommitted work
  stays behind (the launch warns when the tree is dirty). `job stop` removes the worktree — and its
  base branch — when clean, and keeps and names it when not. `--no-worktree` opts out, for a repo
  whose suite only runs in the blessed checkout.
  - *Python repos:* if a user-site `.pth` or an editable install resolves the repo from your main
    checkout, `job start` says so and pins `PYTHONPATH` to the worktree for the worker's pane and
    for the hub's own test re-run, and the brief tells the hub to prefix the same pin on anything it
    runs itself. Undeclared gitignored build products do not come across — the brief says to rebuild
    them in the worktree — and `job stop` keeps a worktree an editable install has been pointed at.
  - *Gitignored build products:* commit a `.ap-provision` at the repo root — one git pathspec per
    line, `#` comments allowed — naming the ignored artifacts a run needs (a compiled extension, a
    native build product). At launch ap enumerates each line with `git ls-files --others --ignored
    --exclude-standard`, so only gitignored files ever cross — never a tracked file, never your
    uncommitted work — and copies them into the worktree (a copy, not a hardlink, so an in-place
    rebuild there cannot write through into your checkout). Every provisioned path is named on
    stderr; a line that matches nothing, is rejected, or fails to enumerate warns and provisions
    nothing.
- **An `implement` job fans out when the plan allows it.** The lead writes `plan.md` with a Slices
  proposal, the job hub groups the tasks (up to 6 slices; there is no flag and no worker count to
  choose), and each slice implements its own tasks in its own worktree at
  `.ap/worktrees/<topic>.<agent>` and its own pane on the right. `integrate` merges the slice
  branches into the run branch and the lead absorbs conflicts, abandoned tasks and out-of-slice
  changes in one more turn. A plan that does not split — a linear dependency chain — runs serially
  with the lead and records `parallel-degraded` in the run's summary (a flag is filed only when the
  fan-out fails, for example a failed plan turn or no slice landing); you lose one plan turn, and
  the job hub skips the plan turn outright for a design whose components do not split.
- **Nothing merges or publishes while nobody is watching.** The finish action is locked to `keep` —
  mechanically, in the finish verbs, not just in prose, and with no flag to loosen it — so the run
  ends on its `feat/...` branch and *you* run the finish menu afterwards. When you do, integrate
  through a **PR, never a local merge**. The reason is stale base, not squeamishness: the hub
  cross-verifies against the commit the run forked from, and main keeps moving under a multi-hour
  job — a PR re-tests against current main, a local merge integrates code nobody checked against it.
  `job stop` prints the exact push + `gh pr create` commands along with how far main has drifted
  since the fork.
- **`--budget-hours` (default 6)** is checked at every round boundary; an exhausted budget writes
  `RESUME.md` and **parks** rather than continuing or discarding.
- **Park-and-relay instead of questions.** Where the attached run would ask you, the job hub
  appends a `question` event and waits. Your session surfaces it (`job wait` / `job status` /
  `job attach` all show it) and `/ap:job relay` delivers your answer; the run resumes where it
  parked.
- Whole-topic `ap stop <topic>` **refuses** while a job is in flight (it would kill the job hub —
  a worker under its own topic); `ap job stop` is the whole-job teardown, and it sweeps the
  detached session only when every pane in it is provably the platform's.

### `/ap:job`

```
/ap:job status|attach|relay|list|stop <topic> [message]
```

The origin session's view of a detached run. Jobs are **started** by `--detached` on
implement, quick, explore, fast-explore or design, not here.
Optional, off unless you opt in: when a job-records directory already exists
(`~/.agents/job-records/`, else `~/.claude/job-records/`; ap never creates it), `job start` also writes `apjob-<topic>.md` there for the job-watch mod to read,
and prints `HANDOFF=<path>`; `job stop` marks it `done`. Launched inside tmux, that record is the
watch (`WATCHER=record`): the mod wakes your session when the job finishes, fails, parks or dies,
so you can restart the session whenever you like. Otherwise (`WATCHER=loop`) the background watch
dies with your session and `/ap:job attach` re-arms it; `attach` from a new tmux pane also claims
the record.

- **`status <topic>`** — one screen: what was launched, hub liveness (three-valued: `alive` /
  `dead` / **`unknown`** — an unverifiable pane is never reported dead), elapsed vs budget, the
  event tail, and any **parked question**.
- **`attach <topic>`** — arms the watch: right after a detached explore, fast-explore or design
  launch, or after your session restarted. Prints the re-arm block (watch command,
  wait command, outbox path) plus the parked state, so a job waiting on you is the first thing
  you see, then `HANDOFF=` (with a job record) and `WATCHER=`. From a new tmux pane it claims the
  record; it arms the loop only on `WATCHER=loop`. The job itself never noticed your restart.
- **`relay <topic> "<answer>"`** — answer a parked question. Refuses (rc 1) when nothing is
  parked — the hub is working or finished, and a write then would clobber its task — and when a
  relay is already recorded against the newest question, so an answer is delivered once.
- **`list`** — every job in this repo (also appended to `/ap:list` as a `DETACHED JOBS` section).
- **`stop <topic>`** — tear down the hub and its workers, sweep the `ap-<topic>` session
  (ownership-gated), print the finish hint, sweep the run's worktree (clean ones only), clear the
  record. An incomplete teardown exits 1 and **keeps** the record — it is the guard that stops the
  next `job start` from adopting a leftover session by name.

### `/ap:autoresearch`

```
/ap:autoresearch <objective> [--metric k=v,...] [--time-budget none|<N>h] [--seed-from <path>] [--autonomous]
```

The heavyweight loop: lock a **measurable metric**, sweep SOTA once, spawn 2–3 persistent `codex`
workers, and adaptively dispatch single-config experiments until a stop condition — target met,
plateau, or budget. **Explore-only: it never touches your real repo.** Promotion to real code is
`/ap:implement`.

What makes it trustworthy is the **research-validity layer** — a worker's self-reported metric is
treated as a claim, not evidence:

- the hub **re-runs each result's scoring step** outside the worker's pane and adjudicates;
- mechanical **sanity/integrity gates** (ceiling, under-run, log-contradiction, config drift);
- **INFEASIBLE vs REFUTED** — a botched run never masquerades as a refuted idea or a false leader;
- an approach-aware **coverage/diversity guard** against converging on one family;
- typed Draft/Improve **operators with lineage**, so a metric delta is attributable;
- an **independent re-implementation inspector** that regenerates a new-best experiment from its
  run-card alone and re-derives the metric — a confident non-reproduction demotes the leader.

You get: per-experiment `result.json`s, a scoreboard, `session-summary.md`, a handoff for design,
and cross-run lessons accumulated under the global state root. `--autonomous` machine-seeds the
metric/budget prompts so the loop never stops to ask.

### `/ap:bridge`

```
/ap:bridge --repo <abs-path-to-other-repo> "<opening task>" [--provider …] [--in-place]
```

Cross-repo work without leaving your session: the hub stays in repo A while **one persistent
worker co-develops in repo B** over open-ended rounds — you review diffs, send refinements, and
the worker's real questions are relayed to you. Finishes as a PR in repo B (default branch mode);
`--in-place` commits directly on repo B's current branch instead.

### `/ap:check`

```
/ap:check
```

Health check — tmux version, pane-border config, state dirs, shipped config, provider CLIs — plus
an interactive picker that selects the **active provider set** used by `/ap:explore` (and
`/ap:fast-explore`); `/ap:design` needs codex in it. The choice persists per machine.

### `/ap:list`

```
/ap:list [<topic>]
```

Show active workers (pane ids + live state from their status files), optionally scoped to one
topic. Read-only; flags a `working` worker as `stale` after prolonged outbox silence.

### `/ap:stop`

```
/ap:stop <topic>  |  /ap:stop <agent> <topic>  |  /ap:stop --all --yes
```

Gracefully end workers — each pane gets a `DONE` banner — and archive their state under the
global archive root. The whole-topic form **refuses while a detached job is in flight** on that
topic (its job hub is a worker under the very topic being torn down); use `/ap:job stop <topic>`
for the whole job, or the per-agent form for one worker.

### `/ap:review`

```
/ap:review
```

Every command files its **forensics** at teardown (spawn failures, the hub's flags against ap and
its reflection) as an issue on the ap tracker, queued locally while
you are offline or before this machine has answered the consent question. `review` surveys the open,
still-**untriaged** `[ap:…]` issues, clusters recurring patterns with their lifetime trend, suggests
one concrete action per cluster — handed off as `/ap:quick`/`/ap:implement` with `Closes #<n>` —
then marks what you reviewed `triaged`. Run it periodically; it is how the platform's own bugs get
found.

---

## Worked example: explore → design → implement

Say you're maintaining a service and suspect its cache layer needs a smarter eviction policy, but
you genuinely don't know the landscape.

```text
/ap:explore survey adaptive cache-eviction policies (ARC, LIRS, TinyLFU, ML-driven) for a
read-heavy KV service; what do modern systems actually ship, and what fits a 10GB in-process cache?
```

Two or three workers research in parallel — panes you can watch — then attack each other's claims.
You end with `landscape-….md` (a tradeoff matrix with citations, contested claims marked) and
`design-handoff.md`. The run prints its own next step:

```text
/ap:design ~/.ap/archive/<hash>/<topic>/_explore-<ts>/design-handoff.md
```

Design's hub writes the doc itself, one reviewer attacks it, and the hub fixes or rebuts what the
review found — one worker turn, no second round. It exports:

```text
docs/ap/specs/2026-08-09-adaptive-cache-eviction-design.md
```

Then:

```text
/ap:implement docs/ap/specs/2026-08-09-adaptive-cache-eviction-design.md
```

The doc is audited, one worker implements it on `feat/implement-adaptive-cache-…` (objecting
before writing code if the design is wrong — objections come to you), the hub re-runs the tests
itself, drives fix rounds if needed, and finishes with merge/PR/keep/discard. Total ceremony you
performed: three commands and a few approvals.

---

## Operating & tuning

All knobs are environment variables read by the bundled CLI — export them in the hub's shell, or
prefix a single command. They survive plugin updates.

**Worker model.** Every claude worker runs the newest Opus (`--model opus --effort high`) and every
codex worker the newest Sol at high effort: on each spawn ap picks the highest-version visible
`gpt-<N>-sol` from codex's `models_cache.json`, and falls back to `gpt-6.1-sol` with a warning when
it finds none. Both are fixed in ap's provider contracts (`worker_model`, compiled into the
bundle); there is no environment variable or flag for them, and the model and effort in your box's
own Claude Code and Codex settings no longer reach workers. `agy` and `opencode` workers are
unchanged.

### The knobs you'll actually touch

| Var | What it does | Default | Notes |
|---|---|---|---|
| `AP_HOME` | Collapse **both** state roots (live state *and* archive/forensics) into one dir | two roots, see below | the test-isolation knob |
| `AP_CONSULT_TIMEOUT_<KIND>` | Per-phase worker wait budget (seconds), before the provider multiplier | research 600 · verify 300 · adversary 600 · experiment 1800 · openq 300 · rebuttal 300 · gap 600 · signoff 300 · drill 600 | kinds: `RESEARCH VERIFY ADVERSARY EXPERIMENT OPENQ REBUTTAL GAP SIGNOFF DRILL`. Explore's cross-verify reuses **`VERIFY`** — there is no `…_CROSSVERIFY`. Design's review turn (`design review-wait`) reuses **`ADVERSARY`**. Invalid values fall through, never NaN. |
| `AP_WAIT_EXTEND_MULT` | Extend an expired wait up to N× while the worker's pane is still alive | `3` (cap 10) | **`1` is the only off-switch** — `0`/unset fall back to 3 |
| `AP_ARTIFACT_GRACE_S` | How long a wait holds after a worker's `done` for its artifact to finish (sentinel or quiescence) | `60` (clamp 10–300) | **`0` disables the artifact-completeness layer entirely** |
| `AP_TURN_CONFIRM_S` | Quiet window a turn/round wait needs after a terminal event before it classifies the turn (quick · implement · bridge) | `20` (clamp 5–120) | **`0` disables the terminal-confirmation layer entirely**; a worker still writing vetoes the classification (at most 2 vetoes) |
| `AP_IMPLEMENT_PREMATURE_DONE_S` | How long an implement turn HOLDS a `done` whose verify report is missing, watching the worker's PANE rather than its outbox | `1800` (one pane-idle window, shared with `AP_WAIT_STALL_S`) | **`0` disables the hold entirely** (a report-less `done` is `TS=failed` at once); a different layer from `AP_TURN_CONFIRM_S`, with its own switch |
| `AP_EXPLORE_DONE_HOLD_S` | How long an explore/fast-explore phase wait HOLDS a `done` whose worker's `status.json` still says busy: the hold ends when the status clears, a newer event lands, or the worker has been silent this long — pane unchanged and no outbox or status write (ap then resets a live worker's status to `idle`) | `120` | **`0` disables the hold entirely** (a busy `done` is classified at once) |
| `AP_WAIT_STALL_S` | Seconds of unchanged pane content, with no outbox event, before a quick/implement/design turn wait ends as `stalled` (the hub nudges an idle worker once); and the origin's `job wait` ends `JS=stalled` when a finished worker turn has waited that long on a silent job hub | `1800`; `0` disables (one pane-idle window, shared with `AP_IMPLEMENT_PREMATURE_DONE_S`) | quick, implement, design |
| `AP_QUICK_TURN_TIMEOUT_S` | quick's turn wall-clock | `14400` (4 h) | the old name `AP_QUICK_TURN_TIMEOUT` still works when `_S` is unset |
| `AP_IMPLEMENT_TURN_TIMEOUT_S` | implement's turn wall-clock | `14400` | |
| `AP_DUET_TURN_TIMEOUT_S` | bridge's round wall-clock | `14400` | the old name `AP_DUET_TURN_TIMEOUT` still works when `_S` is unset |
| `AP_ULTRACODE` | `=0` strips the `ultracode` keyword from **claude** workers' nudges | on for claude | per-dispatch prefix works: `AP_ULTRACODE=0 …` |

### The rest

| Var | What it does | Default |
|---|---|---|
| `AP_IMPLEMENT_TEST_TIMEOUT_S` | cap on the hub's independent test re-run | `1800` |
| `AP_IMPLEMENT_VERIFY_MAX_S` | worker-reported suite duration above which the hub skips its re-run (`VERDICT=skipped`) | = test timeout |
| `AP_IMPLEMENT_PLAN_TURN_TIMEOUT_S` | wall-clock for implement's plan and grill turns (parallel runs), instead of the 4 h turn budget | `3600` |
| `AP_AUTORESEARCH_AUTONOMOUS` | `=1` ≡ `--autonomous` | unset |
| `AP_AUTORESEARCH_EXPERIMENT_TIMEOUT_OVERRIDE` | per-experiment wall-clock (flag → env → config → 1800) | — |
| `AP_AUTORESEARCH_KEEP_INTERMEDIATE` | `=1` keeps intermediate checkpoints at finalize | prune |
| `AP_AUTORESEARCH_SIZE_WARN_GB` | art-dir size warning threshold | `2` |
| `AP_PROBE_S` / `AP_STUCK_S` / `AP_RESCAN_EVERY_S` | autoresearch liveness monitor cadence (explicit `0` honored here) | `900` / `1800` / `30` |
| `AP_STALE_THRESHOLD_S` | `/ap:list` stale-worker threshold | `180` |
| `AP_JOB_WAIT_TIMEOUT_S` | one `job wait` blocking budget (a timeout is not a failure — re-arm) | `3600` |
| `AP_BANNER_FAST` | `=1` skips the DONE-banner countdown | unset |

### Where your state lives

There are **two roots**:

```
<your-repo>/.ap/                     # LIVE state, per repo (auto-gitignored with "*")
  state/<repo-hash>/<topic>/
    <agent>-<provider>/              # one worker: identity.md, inbox.md, outbox.jsonl,
    _quick/ _design/ _implement/     #   status.json, pane.json
    _explore/ _autoresearch/ _bridge/    (per-command art dirs)
    _job/                            # detached-job record: job.json, cursor.txt, panes.json
  worktrees/<topic>/                 # a detached run's isolated checkout (job stop removes it when clean)

~/.ap/                               # GLOBAL, survives teardown
  archive/<repo-hash>/<topic>/…      # archived workers + run dirs (_quick-<ts>, _design-<ts>, …)
  forensics/queue/…                  # records waiting to be filed as issues (+ map.txt run -> issue)
  issues-consent                     # your one-time yes/no for the tracker
  providers-active.txt               # your /ap:check choice
  autoresearch-memory/               # cross-run lessons
```

`<repo-hash>` is `sha256(realpath(cwd))`. `AP_HOME` overrides both roots at once.

### Reading a stuck or surprising run

- **A send is refused with "worker not idle" / rc 3** — the worker's status says a turn is still
  in flight. Wait, or force it back with `implement reset-status <topic> <agent>`.
- **`STILL_WRITING=<agent>`** — a validator refused to consume an artifact the platform can't
  prove finished; re-run that phase's `*-wait`. Workers signal completion by ending artifacts with
  an `END_OF_ARTIFACT` line; non-compliant-but-finished files are accepted once they stop growing.
- **`guard-override-idle` / `artifact-quiescent-no-sentinel` / `stash-wip-kept` flags** — recovery
  layers doing their job (a guard dispatched a verifiably-free worker past a stale timeout tag; an
  artifact was accepted on quiescence; quick kept your WIP safe in a stash). They all land in
  forensics — `/ap:review` is the intended way to read them, with lifetime trend attached.
- **`turn-confirm-veto` flags** — a worker emitted `done`/`error` and kept writing, so the wait
  refused the premature verdict and re-armed for the turn's real end (`AP_TURN_CONFIRM_S`).
  The companions `turn-confirm-cap` (still writing after the veto cap) and `turn-confirm-deadline`
  (the re-arm outlived its budget) mean the turn was accepted UNCONFIRMED — read those two as
  "check this run by hand".
- **A wait outlived its budget but the pane is alive** — that's `AP_WAIT_EXTEND_MULT` extending;
  a dead pane fails fast instead.
- **A turn ended `TS=stalled`** — the pane sat unchanged for `AP_WAIT_STALL_S` with no event; the
  directive's arm runs `nudge`, which re-points an idle worker at its inbox and leaves a busy one
  alone.
- **`stop <topic>` refuses: "a detached job is in flight"** — intentional, not stuck: the topic
  form would kill the job hub mid-run. The message names both remedies (`ap job stop <topic>` /
  per-agent stop).
- **`job relay` refuses: "nothing is parked" / "already answered by a relay"** — intentional: the
  hub is mid-task or finished, or the newest question already has your answer. The parked check, read
  through the relay cursor, is the only gate protecting its inbox from a clobbering write, and the
  same read is why `status` shows `PARKED=no`.
- **`job status` says `LIVENESS=unknown`** — the platform cannot prove the hub's pane either way
  (e.g. no ownership nonce). Unknown is **not** dead: check `tmux attach -t ap-<topic>` before
  concluding anything.
- **`job wait` said `JS=stalled`** — a worker turn finished and the job hub emitted nothing for
  `AP_WAIT_STALL_S`; the directive nudges the hub once and then reports. `tmux attach -t <SESSION>`
  shows what the hub's pane says.

## Diagnostics

When ap itself fails — a worker pane that dies at spawn or mid-turn, a worktree, verb or directive
that misbehaves — it files one GitHub issue per run on this repository, with the run's metadata (the
topic's slug, hostname, username, paths, providers, repository origin) and, for a spawn failure, the
pane's last screen lines. The task text you typed, your repository's code and the worker's output
are not sent. It asks once per machine before the first filing; answer "Never on this machine" or
run `/ap:review consent no` to keep records in a local queue instead, and `/ap:review consent yes` to
change your mind (also the fix for a machine that answered on 0.6.0 or 0.6.1 while it could not
reach the tracker). Report anything else here by hand: Issues are open.

## License

Proprietary — see `LICENSE`. You may download, cache and run this artifact unmodified;
redistribution, modification, derivative works and extraction of the text embedded in the bundle are
not permitted. Copyright (c) 2026 WOP.
