# Routing Flow

This document defines how tasks are classified, routed, budgeted, and escalated. Treat the numbers as starting defaults; tune them to the model window, cost profile, and risk of the project.

## Routing Decision Matrix

| Task class | Typical examples | Default lane | Verification | Escalate when |
| --- | --- | --- | --- | --- |
| Read / summarize | Read a known file, extract symbols, summarize logs or docs, inventory a directory | Fast | Spot-check cited paths and claims against source | Source is contradictory, missing, or the question needs architectural judgment |
| Mechanical edit | Rename, formatting, small test updates, copy tweaks, adding a bounded helper | Fast | Diff review + targeted test or linter | Change crosses module boundaries or touches public APIs or schemas |
| Execution from a plan | Apply steps already approved by a deep planner or human | Fast | Follow the plan's acceptance checks exactly | A step is ambiguous, fails verification, or exposes an unplanned dependency |
| Prompt / policy authoring | Draft a brief, tighten instructions, generate a handoff summary | Fast | Read back for constraints, placeholders, and token budget | Policy changes affect routing, permissions, or safety behavior |
| Debugging with known cause | Reproduce a failure already diagnosed, add logging, rerun a check | Fast | Reproduce before/after + failing test or trace | First fix attempt fails to change the symptom |
| Root-cause analysis | Unknown crash, flaky behavior, failed regression after a broad change | Deep | Minimal reproduction + evidence-backed hypothesis + check | (Already in the deep lane) |
| Architecture / ambiguous spec | New subsystem, conflicting requirements, migration strategy | Deep | Written plan, invariants, explicit non-goals, review checklist | (Already in the deep lane) |
| Cross-cutting change | Refactor shared interfaces, dependency upgrades, schema changes | Deep | Plan + staged diff + full relevant checks | (Already in the deep lane) |
| High-risk review | Security boundary, auth flow, data deletion, performance-critical path | Deep | Threat or failure analysis + explicit `PASS` / `HOLD` / `FAIL` | (Already in the deep lane) |
| Final review | Review a completed handoff before merge or release | Deep (reviewer) | Recheck only the report's claims and cited evidence | Review finds unverified claims or missing evidence |

## Default Lanes

- **Fast lane** — low-cost, low-latency executor for bounded work. Optimize for throughput and small diffs.
- **Deep lane** — high-capability planner or reviewer for ambiguity, global reasoning, and risk. Optimize for decision quality, not token volume.
- **Split pattern** — deep plans → fast executes → deterministic checks run → deep reviews only if the gate is `HOLD` or `FAIL` or the change is high risk.

## Context Budgets

Budgets count input tokens unless noted. Compact or split the task before crossing the hard cap.

| Stage | Target | Hard cap | Compaction rule |
| --- | --- | --- | --- |
| Intake brief | 500–1,000 | 1,500 | Keep goal, constraints, non-goals, acceptance checks, and file pointers only |
| Fast-lane session | 60% of model window | 70% of model window | Replace raw exploration with a bullet summary before continuing |
| Deep-lane session | 60% of model window | 75% of model window | Preserve decisions, constraints, invariants, and unresolved questions; drop raw dumps |
| Review packet | 1,500 | 2,500 | Include handoff report, final diff summary, and check results — never full logs unless a specific failure requires an excerpt |
| Handoff document | 400 | 800 | Link to artifacts using repo-relative paths instead of pasting them |

### Cache-Aware Ordering

Order prompts from most stable to most volatile so shared prefixes stay cacheable:

1. System and safety policy
2. Project facts and conventions (for example, an agent policy file)
3. Task brief and acceptance checks
4. Current plan or handoff state
5. Fresh logs, command output, and file excerpts

Rules of thumb:

- Keep the policy and project-facts block identical across tasks in the same project.
- Do not rewrite earlier sections to correct a later one; append a dated correction or start a new session with a clean prefix.
- Batch independent read-only checks into one turn when practical so their outputs share the same cached prefix.
- Keep volatile output truncated at the tool boundary (head/tail, counts, relevant excerpts) rather than dumping it into context and asking for a summary afterward.
- If a session's own notes must be summarized, place the summary in a new session instead of mutating a cached block.

## Escalation Rules

Escalate from fast lane to deep lane when any trigger below fires. An escalation packet must contain the brief, what was tried, the exact evidence (command, exit code, excerpt), and one narrowed question.

1. **Two failed attempts** — The same verification fails twice for a reason the executor cannot explain with evidence.
2. **Ambiguity** — Requirements conflict, acceptance criteria are missing, or two plausible interpretations lead to different designs.
3. **Blast radius** — The change touches shared interfaces, public APIs, schemas, dependency manifests, build or release config, or more than the task's agreed file limit (default: 5 files or 200 changed lines).
4. **Unknown territory** — The system is unfamiliar, the failure is not reproducible from the given evidence, or the executor cannot locate the relevant code after a bounded search.
5. **Risk sensitivity** — The task involves auth, secrets, payments, data deletion, migrations, concurrency, or performance-critical paths.
6. **Gate failure** — Verification reports `FAIL`, or `HOLD` without a clear, bounded explanation.
7. **Explicit request** — A human or the policy asks for deep-lane review.

### De-escalation

After a deep-lane plan is written with concrete steps and acceptance checks, return execution to the fast lane. The deep lane reviews the resulting handoff rather than doing routine edits itself.

### Non-Escalation Cases

Do not escalate for formatting, renames, straightforward test additions, reading already-identified files, summarizing one log, or rerunning a known check. If the fast lane can name its next verification step, it probably should just run it.

## Gate Outcomes and Next Moves

| Verdict | Meaning | Next move |
| --- | --- | --- |
| `PASS` | Acceptance checks ran and met the threshold or expected result | Ship or hand off with evidence attached |
| `HOLD` | Checks are incomplete, borderline, or a non-fatal anomaly needs judgment | Narrow scope, rerun once, or request a targeted review; do not silently ship |
| `FAIL` | A required check failed or a hard threshold regressed | Stop, escalate with evidence, fix, and rerun the full check |

## Parallelism and Session Rules

- Read-only investigation may run in parallel only if the agents do not write to the same tree or compete for the same benchmark resources.
- Never run two benchmarks or two edits against the same target at once.
- Use separate worktrees or directories for parallel writers, then merge through explicit review.
- Before a rerun after a timeout or crash, inspect workspace status and leftover processes; never apply the same edit or start the same run twice.
- Start a fresh session for a new task class; do not carry a long planning transcript into routine execution.
