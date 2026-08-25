# Capability Status — (a)/(b)/(c)

Reader-facing honesty layer over
[work/roadmaps/CAPABILITY_CHECKLIST.md](https://github.com/BigCatMellow/MAPS_Lean/blob/main/work/roadmaps/CAPABILITY_CHECKLIST.md).
Back to [[Home]].

The three-way labelling below is the one this project's own blind committee
review asked for, because "implemented" was hiding two very different states:

- **(a) implemented and production-wired** — real code, tested, and something in
  `runtime/` actually calls it on a real path.
- **(b) implemented and tested only** — real code and real tests, but no
  production call site invokes it yet.
- **(c) scaffolding / design only** — a type, an enum value, a design note, or a
  primitive with no behaviour behind it.

The checklist's own three status labels (`DONE` / `IN PROGRESS` /
`NOT STARTED`) are shown alongside, since that is the vocabulary the repo uses.
**Both are dated snapshots.** Verified against `main` at `f02ed62` on
2026-08-24; re-verify before relying on any row.

---

## Core control plane

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| SQLite task truth, claims, leases, reviews, policy state (`runtime/state/`) | 6.1 `DONE` | **(a)** | Foundational; the `maps` CLI (`python -m runtime.cli`) drives it end to end. |
| Provider-neutral Harness API + hcom adapter (`runtime/harness/`) | 6.2/6.3 `DONE` | **(a)** | One adapter exists (hcom). `runtime/helpers/ollama.py` and `aider.py` are deliberately *not* wrapped. |
| Hook registry + `CANONICAL_RUN` guard | 6.4 `IN PROGRESS` | **(a)** for `CANONICAL_RUN`, **(c)** for the rest | `HookEvent.BEFORE_EXTERNAL_ACTION` and `BEFORE_DESTRUCTIVE_ACTION` are declared enum values with **zero** registered guards. A design for the destructive/external guard merged as PR #161; no code yet. |
| Run/session/helper/recovery lineage (`runtime/state/run_lineage*.py`) | 6.6 `DONE` | **(a)** | `trace_task` reconstructs lineage; exposed via `python -m runtime.cli trace`. |
| Execution integrity: staleness, Git-scope proof, run budgets (`runtime/integrity/`) | 6.18 `DONE` | **(a)** | |
| Deterministic `maps flow` lifecycle ops | 6.21 `IN PROGRESS` | **(a)** for `flow start` / `flow review-start`; **(c)** for the rest | Record / recover / release / handoff flows are unimplemented. |
| LangGraph routing + policy capability envelopes (`runtime/routing/`, `runtime/policy/`) | 6.24 `IN PROGRESS` | **(b)** partly | `evaluate_assignment` now takes an optional environment report and rejects `INCOMPATIBLE`, but reports are *caller-supplied only* — no production source or cache, and missing/`DRIFTED`/`UNKNOWN` reports do not gate. |

## Recovery (RnS)

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| `RecoverySupervisor.tick()` resume routing through `HarnessService` | H5 / 6.5 `IN PROGRESS` | **(b)** | The *body* of `tick()` genuinely routes resume through the harness (PR #160). But **nothing in `runtime/` ever constructs a `RecoverySupervisor` or calls `.tick()`** — only `tests/`. Re-verified by grep on `f02ed62`. PR #162 designed the trigger loop; implementation not landed. |
| Environment-compatibility evidence on recovery | E5 `IN PROGRESS` | **(b)** | `_advisory_environment_evidence` surfaces compatibility evidence and its own docstring says it is "purely advisory context, never consulted by any branch in `tick()`". The exit gate ("incompatible replacement cannot silently resume") is **not** met. |
| Immediate validation tiers (`runtime/environment/validation.py`) | H4 / E4 / 6.5 `IN PROGRESS` | **(b)** | Executor + Hook-callback factory exist and are tested. No production call site runs a validation tier — not even the new resume path, deliberately. |

## Skills

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| Skills format + hash-verified activation (`runtime/skills/format.py`) | S2 / 6.8 `DONE` | **(a)** | |
| Catalog + provenance + trust state | S3 `DONE` | **(a)** as a read model | |
| Static quality/security gate (content lint) | S5 `DONE` | **(a)** | Lint only — not the SEC4 quarantine lifecycle. |
| Selection eval harness + EXP-A corpus | S4 `DONE` / L4 `IN PROGRESS` | **(b)** | EXP-A was actually run (precision 0.889, recall 0.889, one false activation, one miss). EXP-B..E unrun. |
| Context Builder Skill selection | S6 / 6.9 `IN PROGRESS` | **(a)** for metadata surfacing, **(c)** for loading | `_select_skills` surfaces matched catalog entries as attributed evidence; `load_skill` is never called, so **no Skill body is ever loaded into context**. Progressive disclosure is not real yet. |
| Skill lifecycle / quarantine (`runtime/skills/lifecycle.py`) | SEC4 / 6.10 `IN PROGRESS` | **(b)** | Pure transition-validation primitive. Unpersisted: no durable per-Skill state, no operator-authority wiring, no capability manifest. |
| Capability Packs | S7 / 6.12 `NOT STARTED` | **(c)** | Gated on S6. |

## Environment & reproducibility

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| `EnvironmentSpec` schema + real fixture | E1 / 6.13 `DONE` | **(a)** | |
| Fingerprint + compatibility evaluation | E2 / 6.14 `DONE` | **(a)** | |
| Run binding of spec hash / fingerprint | E3 `DONE` | **(a)** | |
| Git worktree isolation | E6 / 6.16 `IN PROGRESS` | **(a)** convention + **(b)** runtime evidence | The workflow convention is live and enforced socially (`playbook/WORKTREE_ISOLATION.md`). Run manifests now bind worktree identity and `verify_git_run()` reports mismatches, and dispatch can require the binding — but automated allocation/cleanup and `EnvironmentSpec`/adapter integration are missing, and pass #7 flagged that a *real production dispatch call site* still needs proving. |
| Snapshot / rehydration | E7 / 6.17 `NOT STARTED` | **(c)** | Gated on E6. |

## Security

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| Threat model + adversarial regression baseline | SEC1/SEC2, 6.23 `DONE` | **(a)** | Real tests run in CI. |
| Security hooks breadth | SEC3 / 6.4 `IN PROGRESS` | **(c)** beyond `CANONICAL_RUN` | See above. |
| Memory/learning security — operator-only lesson promotion | SEC5 / L5 / 6.30 `DONE` | **(a)** | Candidate lessons cannot become active guidance without operator promotion. |
| Memory trust classes (`runtime/trust.py::MemoryTrustClass`) | 6.22 `IN PROGRESS` | **(b)** | Full 11-member vocabulary + correspondence mappings + Context Builder annotation exist. **No gate anywhere consults `MemoryTrustClass` to make a decision.** |
| Credential broker | SEC6 / 6.25 `NOT STARTED` | **(c)** | `TRIGGERED`; no triggering condition recorded. Do not start it. |
| Incident → frozen case *workflow* | SEC7 `IN PROGRESS` | mechanism **(a)**, process **(c)** | The frozen-case format and evaluator exist; no doc defines the repeatable operational step that turns a real incident into a frozen case. |

## Learning & evaluation

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| Portable Run Record v1 | L1 / 6.26 `DONE` | **(a)** | |
| Incident taxonomy + frozen regression corpus | L2 / 6.27 / 6.28 `DONE` | **(a)** | `IncidentClass` is a read-only projection; it does not gate lifecycle or authority. |
| Three-layer eval harness | L3 / 6.29 `DONE` | **(a)** for layers 1–2, observational for layer 3 | That is the phase's own stated exit gate, so it counts as met. |
| Harness configuration identity (`harness_config_ref`) | L6 `IN PROGRESS` | **(b)** | Hash is computable and representable on `ExecutionBinding`, but **no production call site persists it**, so "each evaluated run can identify its configuration" is not yet true. |
| Comparative harness evaluation / proposal-only refinement / fork-replay | L7/L8/L9, 6.31/6.32 `NOT STARTED` | **(c)** | Depend on L6 being wired. |
| Semantic retrieval (`runtime/context_retrieval_semantic.py`) | 6.33 `IN PROGRESS` (evaluation-only, by design) | **(b)** | `runtime/README.md` states explicitly it is "not a production path". This matches roadmap §7.7 (semantic retrieval rejected by default pending frozen evidence) — it is a *decision*, not a gap. Excluded from core CI; has its own `semantic-eval-tests` workflow. |
| Mission / multi-task goal object | 6.34 `NOT STARTED` | **(c)** | Matches the roadmap's own decision not to build one. |

## Portable deployment

| Subsystem | Checklist | (a)/(b)/(c) | Notes |
|---|---|---|---|
| D0 audit, D1 installer targeting, D2a file convention, D2b sibling adapter, D2c pilot selection plan | all `DONE` | **(c)** | All five are `DONE` *as design/planning artifacts*. **No portable-deployment runtime code exists.** `scripts/install_maps.sh` cannot target a repo other than the one it ships in. |
| D3 first real external pilot | `NOT STARTED` | **(c)** | Blocked on an explicit operator target decision. Do not infer a pilot target. |
| D4/D5/D6 | `NOT STARTED` | **(c)** | `TRIGGERED` / out of scope. |

---

## Correctly gated — do not "helpfully" start these

Pass #7 §5c lists work that is blocked on purpose. Starting it is not
initiative, it is scope violation:

- **6.35/D3** portable-deployment pilot — needs an operator target decision.
- **6.25/SEC6** credential broker — `TRIGGERED`, no trigger recorded.
- **6.17/E7** sandboxes/rehydration — gated on 6.16 maturing.
- **6.12/S7** Capability Packs — gated on S6 reaching `DONE`.
- **6.31–6.34** — `EVIDENCE-GATED` / `NOT STARTED` by explicit roadmap decision.
- Deleting top-level `legacy/` — requires explicit operator approval, still not
  given.

Pass #7 also records an unresolved *procedural* concern worth knowing: several
`TRIGGERED`-tagged items (6.19, 6.20, 6.21) received implementation-shaped PRs
without a recorded triggering event. That gap is "dormant, not resolved."
