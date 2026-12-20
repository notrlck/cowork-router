# cowork-router

> **Note:** Modern agent harnesses (such as T3 Code) now subsume manual handoff documents. This repository is kept as an architectural reference artifact for routing and caching boundaries.

Multi-agent routing and orchestration for practical software work: send each task to the cheapest model that can complete it safely, keep sessions small and auditable, and verify every result with evidence before handing it off.

## Routing at a glance

```text
                         +-----------------------------+
   Task / brief -------->|   Intake and scope check    |
                         +--------------+--------------+
                                        |
                        +---------------v---------------+
                        | Classify: read / edit / reason|
                        | size, ambiguity, blast radius |
                        +-------+---------------+-------+
                                |               |
                 small, clear    |               |  wide, ambiguous,
                low blast radius |               |  or high risk
                                v               v
                    +-------------------+  +----------------------+
                    | Fast / low-cost   |  | Deep-reasoning       |
                    | executor model    |  | planner / reviewer   |
                    +---------+---------+  +-----------+----------+
                              |                        |
                              +-----------+------------+
                                          v
                          +-------------------------------+
                          | Verify: tests, diff, logs,    |
                          | explicit PASS / HOLD / FAIL   |
                          +--------------+----------------+
                                         |
                       +-----------------+-----------------+
                       v                 v                 v
                     PASS              HOLD              FAIL
                  ship / hand      narrow scope,    escalate to deep
                     off           retry once       model or human
```

## Why Route Between Fast and Deep Models

Different tasks have different reasoning needs. Paying deep-reasoning prices for mechanical work wastes latency, quota, and attention; using a fast model for ambiguous architecture or risky debugging produces confident mistakes. A router keeps the two lanes honest:

- **Fast / low-cost lane** handles well-scoped, easily checked work: reading a known file, summarizing logs, mechanical edits, renames, formatting, test reruns, and executing an already-approved plan.
- **Deep-reasoning lane** handles ambiguity and leverage points: turning vague requirements into a plan, cross-cutting refactors, root-cause analysis after a failed check, security or performance trade-offs, and final review of a handoff.

The pairing is deliberate: a fast executor can carry most of the token volume while a deep planner or reviewer receives a compact brief and the evidence, not the entire session. That keeps the expensive lane focused and gives the cheap lane a clear definition of done.

## Session Hygiene

Long-lived sessions rot: stale assumptions accumulate, cached prefixes get rewritten, and contradictory instructions hide in old turns. Keep each unit of work isolated.

- **One task per session or worktree.** Start from a clean state and a known base revision. Never reuse a session for an unrelated follow-up.
- **Check what a previous run already did** before rerunning anything: workspace status, changed files, and leftover processes.
- **Never run duplicate work concurrently.** Two agents editing or benchmarking the same target invalidate each other's results.
- **Keep a stable cached prefix.** Put durable policy and project facts first, the task brief next, and volatile logs or file dumps last. Do not edit the prefix mid-session.
- **Compact deliberately.** Summaries preserve decisions, constraints, file paths, and evidence; raw exploration noise does not need to stay in context.
- **Hand off through artifacts.** A short written handoff beats replaying an entire transcript, and it gives the next agent a verifiable contract.

## Safety Guardrails

- **Read before write.** Inspect the target, confirm the scope, and state the intended change before editing.
- **Confine the blast radius.** Work inside the task folder; ask before touching files outside it or changing shared configuration.
- **Keep shells predictable.** Pin the shell environment, prefer a command-checking safety net, and avoid chained destructive commands without explicit approval.
- **Never expose secrets.** Do not send credentials, tokens, `.env` files, or private data to free or third-party endpoints. Redact sensitive values from logs and prompts.
- **Make failures explicit.** A timeout, empty log, or missing check is `HOLD` or `FAIL`, never a silent pass.
- **Escalate on evidence.** Escalate when checks fail twice, requirements are ambiguous, or blast radius is wide — and include the evidence collected so far.

## Operating Loop

1. **Intake** — Restate the goal, constraints, non-goals, and acceptance checks in a short brief.
2. **Classify** — Score read / edit / reason load, ambiguity, and blast radius using the [routing matrix](architecture/routing-flow.md).
3. **Route** — Pick the fast or deep lane and record the expected verification.
4. **Execute** — Make a small change or produce a concrete plan; keep volatile output out of the cached prefix.
5. **Verify** — Run the check, inspect the diff, and assign `PASS`, `HOLD`, or `FAIL`.
6. **Hand off or escalate** — Use the [handoff template](examples/COWORK-handoff-template.md) when another agent takes over.

## Repository Map

```text
cowork-router/
├── README.md
├── architecture/
│   └── routing-flow.md           # Decision matrix, context budgets, escalation rules
├── policies/
│   └── agent-policy-template.md  # Reusable CLAUDE.md-style policy template
├── examples/
│   └── COWORK-handoff-template.md # Structured multi-agent handoff template
├── LICENSE
└── .gitignore
```

## Design Goals

- **Predictable routing** — Defaults should be explainable in one sentence and driven by task shape, not model preference.
- **Auditable orchestration** — Every handoff names what changed, what was verified, and what remains uncertain.
- **Reusable templates** — Copy a policy, replace the bracketed placeholders, and apply it to any project without carrying personal or environment-specific details.
- **Failure-aware defaults** — Escalation is cheap compared with a confidently wrong result.
