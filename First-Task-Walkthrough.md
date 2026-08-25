# First Task Walkthrough

Concrete recipe for a cold agent landing its first change. Back to [[Home]];
status vocabulary in [[Capability Status]].

Verified against `main` at `f02ed62`, 2026-08-24. Commands come from the actual
CI workflow and playbook files linked below — but re-read those files, not this
page, if something disagrees.

---

## Step 0 — Orient (read, in this order)

The repo defines its own canonical first-run route in
[docs/FIRST_RUN.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/docs/FIRST_RUN.md);
follow that, not a sequence you invent. In short:

1. [AGENTS.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/AGENTS.md) —
   authority, ownership, safety.
2. Your assigned task. **No task? Do not start editing** — shape one or ask.
3. [state/CURRENT.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/state/CURRENT.md)
   for durable constraints (it is explicitly *not* a live status board).
4. One relevant method from
   [playbook/INDEX.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/INDEX.md).

Stop orienting once you can name the task's owner, allowed output paths, next
action, verification, and escalation boundary. Do **not** read `legacy/`.

## Step 1 — Find what's next

The newest `work/notes/<date>-roadmap-trajectory-check-N.md` is the best single
"where things stand" snapshot — currently
[pass #7](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/notes/2026-08-24-roadmap-trajectory-check-7.md).
Its §5a ("Immediately next") and §5b ("Next tier") are a ranked dispatch list;
§5c is the do-not-touch list. Each note ends with a literal **Resume prompt**
section written to be pasted into a fresh session.

Cross-check the item against
[CAPABILITY_CHECKLIST.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/CAPABILITY_CHECKLIST.md)
and confirm it is not on the gated list. Then confirm live GitHub state
(`gh pr list --state open`) — the notes are dated snapshots.

## Step 2 — Shape the task, if it is consequential

Multi-agent, risky, or outliving this session → create
`work/tasks/<short-name>.md` from
[templates/task.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/templates/task.md)
stating goal, owner, source of truth, output boundary, decision authority, risk
tier, pass/fail acceptance criteria, verification, required review, and stop
conditions. It must be `AGI READY` under
[playbook/AGI_STANDARD.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/AGI_STANDARD.md)
before execution begins. A small local edit does **not** need this ceremony —
keep the contract in the PR body instead.

A working pattern in this repo: land a **design note PR first**
(`work/notes/<date>-<topic>-design.md`, zero `runtime/` changes), then a
separately scoped **implementation PR**. Pass #7 confirmed this shape held
across #154→#160 and #161→#162 with no scope drift. A design note never moves a
status label.

## Step 3 — Get a worktree

Never work in a shared clone. From the shared checkout (read-only — `fetch`
does not mutate branch state):

```bash
cd ~/Projects/MAPS_Lean
git fetch origin main
git worktree add /tmp/<descriptive-name> -b <branch-name> origin/main
cd /tmp/<descriptive-name>
```

All edits, commits, pushes, and `gh pr create` happen inside that path. Remove
it **only after** the push/PR succeeds:

```bash
git worktree remove /tmp/<descriptive-name> --force
```

Full rules and rationale:
[playbook/WORKTREE_ISOLATION.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/WORKTREE_ISOLATION.md).

## Step 4 — Make the smallest change that works

AGENTS.md rule 1. No infrastructure for a one-off need. If execution reveals a
new required output path, dependency, authority question, or failed assumption:
**stop the affected work and re-shape the task** — do not silently widen it.

## Step 5 — Verify

What CI actually runs
([.github/workflows/runtime-stack-tests.yml](https://github.com/BigCatMellow/MAPS_Lean/blob/main/.github/workflows/runtime-stack-tests.yml),
Python 3.12), reproducible locally:

```bash
python scripts/check_legacy_removal_readiness.py
python -m compileall -q runtime tests
ruff check runtime tests --select E9,F63,F7,F82
bandit -q -r runtime -ll -s B608
python -m pip check
PYTHONWARNINGS=error::ResourceWarning python -m unittest discover -s tests -v
python -m runtime.smoke --with-langgraph
bash -n scripts/install_maps.sh && bash scripts/install_maps.sh
```

The quick sanity pair most sessions run is `python -m unittest discover -s
tests -v` plus `python -m runtime.smoke`. Semantic-retrieval tests live in a
**separate** workflow (`semantic-eval-tests.yml`) and are excluded from core CI
on purpose.

## Step 6 — Independent review and the review-evidence file

Every PR must carry a committed file at `work/reviews/pr-<N>-review-evidence.md`
or the `review-evidence` CI check fails. It is enforced by
[scripts/check_review_evidence.py](https://github.com/BigCatMellow/MAPS_Lean/blob/main/scripts/check_review_evidence.py).

Required fields — plain `key: value` lines, one per line, order-insensitive:

```
reviewer: <non-empty identity string>
head_sha: <the exact reviewed code commit>
independent: true
summary: <non-empty text>
```

`independent` must be exactly the string `true`. Verify locally before pushing:

```bash
python3 scripts/check_review_evidence.py <PR-number>
```

### Gotchas that have actually bitten people

1. **The parser is a flat line scan.** It walks every line and keeps the *last*
   match for each key. Two `head_sha:` or two `reviewer:` lines anywhere in the
   file — including inside a quoted example or a narrative paragraph — silently
   changes which value is used. Never leave a duplicate key in the file.
2. **`head_sha` is not `git rev-parse HEAD`.** A commit that adds the evidence
   file changes its own tree, so its own SHA cannot be known in advance. The
   checker instead walks HEAD backwards past any trailing run of commits whose
   *entire* diff touches only `work/reviews/`, and compares against the first
   commit that changes anything else — the real reviewed code state.
3. **Merging `main` into your branch invalidates `head_sha`.** The walk-back
   never passes a merge commit (a deliberate safety property). After
   `git merge origin/main`, diff only the *reviewed files* across the merge; if
   unchanged, rebind `head_sha` to the merge commit and add a `rebase_note:`
   explaining why. If the reviewed files did change, get them re-reviewed
   instead of rebinding.
4. **Never `git commit --allow-empty` on a branch carrying review evidence.** An
   empty commit's diff is empty, so it fails the "touches only `work/reviews/`"
   test and permanently stops the walk-back for that lineage. If it happens,
   bind `head_sha` to that exact empty commit with a `rebase_note`; do not try
   to force the walk further back.

What the checker does **not** prove: that a distinct identity wrote the review.
The same account can commit the file. This checker *is* Option B of issue #61
("Add enforceable main integration gate"), which is now **closed** — note that
`README.md`, `state/CURRENT.md`, and the script's own docstring all still refer
to #61 as an open gap; the issue closed, the residual limitation did not. The
independence obligation is therefore on
you: an owner never approves their own substantive work, and a rotation
successor that inherited the author's in-flight context is not independent
either
([playbook/TASK_LIFECYCLE.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/TASK_LIFECYCLE.md)).

## Step 7 — Land it

`main` is PR-only with required status checks, no force-push, no delete. There
is also a scheduled housekeeping workflow
(`coordination-housekeeping.yml`, every 30 min) that promotes ready drafts and
retargets orphaned stacked PRs — **it never merges, approves, or closes.**

If your change alters a capability's real status, update
`CAPABILITY_CHECKLIST.md` in the same PR or an immediate docs-only follow-up.
That file's own closing section asks for exactly this, and warns against letting
it drift the way `work/tasks/*-wave*.md` status fields have.

## Step 8 — Stop

Stop when the acceptance criteria, required verification, and required review
are complete. Report changed paths and the verification performed. AGENTS.md
rule 10: do not manufacture extra work after success.

---

## Escalate, don't guess

Stop and ask the operator when an unknown could materially change outcome,
scope, authority, cost, security, privacy, or user-visible behavior — and always
before any destructive or irreversible action. The order the repo prescribes:

```text
request → authoritative evidence → safe inspection → ask / escalate / research
        → never guess across a material boundary
```

Use `UNKNOWN`, `ASSUMED`, or an explicit blocker when that is what the evidence
supports. Hiding uncertainty is a named violation here, not a style preference.
