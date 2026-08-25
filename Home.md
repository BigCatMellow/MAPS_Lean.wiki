# How to use MAPS_Lean

Entry point for a fresh agent or session with **zero prior context** on this
repository. Read this page, then follow the links. Everything below was checked
against the actual repository state on `main` (`f02ed62`, PR #163) on
2026-08-24 — but this is a wiki page, not the code tree: **when this page and a
file in the repo disagree, the repo file wins.** Prefer the linked living file
over anything summarized here.

Companion pages:

- [[Capability Status]] — honest (a)/(b)/(c) status per subsystem.
- [[First Task Walkthrough]] — concrete "pick up work and land a PR" recipe.

---

## 1. What MAPS_Lean actually is

MAPS_Lean is a **provider-neutral operating system around capable AI coding
agents** — not an agent, not a framework you import, not a product. It is a Git
repository containing (i) a Python runtime under `runtime/` that holds task
truth in SQLite, recommends routing, records run/session lineage, and enforces a
few deterministic execution-integrity checks; (ii) a set of written operating
procedures under `playbook/`; and (iii) a durable work record under `work/`
(tasks, notes, roadmaps, reviews, decisions). Its stated design thesis is:
*do not ask intelligence to solve what determinism, interface design,
packaging, reproducibility, evidence, or policy can solve more reliably.*

The responsibility split it enforces (from
[README.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/README.md)):

```text
SQLite      = task truth / ownership / evidence
LangGraph   = routing recommendation + checkpoint memory
hcom        = communication / session control
RnS         = recovery of known active sessions
helpers     = bounded delegated work
integrity   = frozen execution contract + proof; no new authority
Markdown    = durable human-readable project record
```

**Capability is not authority.** A router recommendation, an open session, a
helper result, or a run manifest never by itself changes MAPS task truth.

### What it explicitly is NOT

§7 of the master roadmap
([00-MASTER-MAPS-CAPABILITY-ROADMAP.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/00-MASTER-MAPS-CAPABILITY-ROADMAP.md))
records ten architectures rejected **by default**, so future agents stop
re-proposing them without new evidence:

| § | Rejected by default |
|---|---|
| 7.1 | A large persistent `mapd` supervisor daemon |
| 7.2 | A second task/session authority database |
| 7.3 | A fixed permanent agent roster |
| 7.4 | Persona-heavy specialist definitions as the primary mechanism |
| 7.5 | Always-on autonomous self-refinement (improvement stays proposal-only) |
| 7.6 | A giant knowledge graph/library by default |
| 7.7 | Semantic retrieval by default (pending frozen evidence) |
| 7.8 | Universal container/microVM per worker |
| 7.9 | Continuous discovery / "process police" agents |
| 7.10 | MCP everywhere / every tool to every worker |

"Rejected by default" means *bring new evidence, not new enthusiasm*. If your
idea is on this list, that is a design decision to argue against explicitly, not
an oversight to helpfully fill in.

---

## 2. Standing rules you must follow before touching anything

The authoritative version of these is
[AGENTS.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/AGENTS.md) —
read it, it is short. The operationally load-bearing subset:

1. **Worktree isolation for any writable work.** Never run `git checkout`,
   `git stash`, `git clean`, `git reset --hard`, or `gh pr checkout` in a shared
   clone on behalf of dispatched work. Get your own `git worktree` on your own
   branch, do all edits/commits/pushes there, remove it only *after* the push/PR
   succeeds. This exists because the alternative was tried and destroyed another
   lane's uncommitted work twice in one session. Full recipe:
   [playbook/WORKTREE_ISOLATION.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/WORKTREE_ISOLATION.md).
2. **Never push directly to `main`.** `main` is branch-protected: PR-only,
   required status checks, no force-push, no delete. Everything lands as a PR.
3. **Never self-certify.** "An owner never approves their own substantive work"
   (AGENTS.md §Authority and ownership). A reviewer must be independent of the
   author — a different session *name* is not sufficient (see
   [playbook/TASK_LIFECYCLE.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/TASK_LIFECYCLE.md)
   §Review independence).
4. **Every PR needs a committed review-evidence file** at
   `work/reviews/pr-<N>-review-evidence.md`, checked in CI. Format and its
   sharp edges are in [[First Task Walkthrough]] — read that before writing one,
   the parser is stricter and dumber than it looks.
5. **No destructive/irreversible action without explicit operator approval.**
   The one remaining migration action in the repo — deleting the top-level
   `legacy/` tree — is deliberately blocked on exactly this and has been for
   months. Do not "helpfully" do it.
6. **Do not silently expand scope, and do not manufacture work after success.**
   AGENTS.md's negative operating contract is ten numbered rules; items 4 and 10
   are the ones agents break most.

---

## 3. How work is structured here

| Question | Living source of truth |
|---|---|
| What are the operating rules? | [AGENTS.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/AGENTS.md) |
| Which procedure do I use for X? | [playbook/INDEX.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/INDEX.md) — a "Need → Use → Do not confuse it with" table over 25 method docs |
| What is the current status of every capability? | [work/roadmaps/CAPABILITY_CHECKLIST.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/CAPABILITY_CHECKLIST.md) |
| What's the overall plan / what was rejected? | [work/roadmaps/00-MASTER-MAPS-CAPABILITY-ROADMAP.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/00-MASTER-MAPS-CAPABILITY-ROADMAP.md) |
| Where do things actually stand *right now*? | The newest `work/notes/<date>-roadmap-trajectory-check-N.md` — currently [pass #7](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/notes/2026-08-24-roadmap-trajectory-check-7.md) (PR #163) |
| How do I shape/own/close a task? | [playbook/TASK_LIFECYCLE.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/TASK_LIFECYCLE.md) + [templates/task.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/templates/task.md) |
| Is my instruction set good enough to dispatch? | [playbook/AGI_STANDARD.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/AGI_STANDARD.md) |
| Live PR/CI/queue state | GitHub itself, per [work/coordination/README.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/coordination/README.md) — **not** any Markdown file |

Directory conventions:

- `work/tasks/<short-name>.md` — one task contract per consequential piece of
  work (owner, inputs, output boundary, acceptance criteria, verification, stop
  conditions). Created from `templates/task.md`. These record individual task
  history and **do go stale** — the checklist is the non-stale surface.
- `work/notes/<date>-<topic>.md` — design notes and trajectory checks. This repo
  has a strong, working pattern of **design-note PR first, then a separately
  scoped implementation PR** (e.g. #154→#160, #161→#162 implementation pending).
- `work/reviews/pr-<N>-review-evidence.md` — required per PR, CI-enforced.
- `work/decisions/`, `work/insights/`, `work/handoffs/` — durable records that
  outlive a session.
- `runtime/` — the actual Python. `tests/` — 75 test modules run by CI.
- `legacy/` — historical archive, **not** an execution dependency. Do not read
  it unless an active document links a specific file for a specific reason.

Two files loudly warn you not to trust their own numbers:
[README.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/README.md)
("Do not trust a PR number or test count in this README as current") and
[state/CURRENT.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/state/CURRENT.md)
("a durable orientation snapshot, not a live status board"). Believe those
warnings; they are accurate.

---

## 4. Your first task

See [[First Task Walkthrough]] for the full step-by-step. The short version:

1. Read `AGENTS.md`, then the newest roadmap-trajectory-check note in
   `work/notes/` — its §5 "Horizon report" names, in ranked order, what to pick
   up next and why.
2. Create a `git worktree` (never work in the shared clone).
3. Make the smallest change that satisfies the acceptance criteria.
4. Run the suite: `python -m unittest discover -s tests -v` and
   `python -m runtime.smoke --with-langgraph`.
5. Open a PR, get an **independent** reviewer, commit their
   `work/reviews/pr-<N>-review-evidence.md`, verify with
   `python3 scripts/check_review_evidence.py <N>`.

---

## 5. Where the truthful capability inventory lives

[work/roadmaps/CAPABILITY_CHECKLIST.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/CAPABILITY_CHECKLIST.md)
is the single cross-roadmap status surface. Its vocabulary is exactly three
labels — do not invent others:

- `DONE` — implemented, tested, merged to `main`.
- `IN PROGRESS` — real code/tests exist, but the phase's own stated exit gate is
  not met yet (the evidence column says why).
- `NOT STARTED` — no corresponding code; roadmap prose only.

As of trajectory-check pass #7 (2026-08-24), the master inventory §7 (35 items,
6.1–6.35) recounted directly from the table stood at **16 DONE / 13 IN PROGRESS
/ 6 NOT STARTED**, unchanged from pass #6.

> **This count will be stale by the time you read it.** It is a dated snapshot,
> not a live counter. Re-count from the checklist file itself; the checklist's
> own header says a status there "is a snapshot, not authority."

See [[Capability Status]] for the (a)/(b)/(c) reader-facing breakdown of what
that actually means for each subsystem.

---

## 6. This project audits itself, and expects you to

MAPS_Lean's own standing practice is periodic
[roadmap trajectory checks](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/ROADMAP_TRAJECTORY_CHECK.md):
step back across an arc of merged PRs, **re-verify rather than re-read**
checklist rows against real code, name what changed the picture, and decide
pivot-or-continue in writing. Seven passes have been run.

These checks routinely find and publish real, unflattering gaps. The canonical
example, still open: `RecoverySupervisor.tick()` — the recovery entry point —
has **zero production invocations**. `grep -rn "RecoverySupervisor(\|\.tick("
runtime/` returns nothing outside `tests/` (re-verified on `f02ed62` while
writing this page). The design to fix it merged as PR #162; the implementation
has not landed yet.

Write in that register. A design note that honestly says "this is not wired"
is worth more here than a status label flipped to `DONE` early — pass #7
explicitly verified that neither design-only PR moved any status label, and
called that correct.
