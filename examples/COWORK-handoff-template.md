# COWORK Handoff Template

Use this template whenever work moves between agents, lanes, sessions, or humans. Keep it short and evidence-based: a handoff is a contract, not a transcript. Replace bracketed placeholders and delete sections that do not apply.

```markdown
---
handoff_id: TASK-000
from_role: fast-executor        # e.g. fast-executor | deep-planner | deep-reviewer | human
to_role: deep-reviewer
lane: fast-to-deep              # e.g. fast-to-deep | deep-to-fast | human-to-agent
verdict: HOLD                   # PASS | HOLD | FAIL
workspace: branch-or-worktree   #[BRANCH_OR_ISOLATED_WORKTREE]
---

# Handoff: <short task title>

## Objective

<One or two sentences describing the requested outcome.>

## Status

- **Verdict:** `PASS` | `HOLD` | `FAIL`
- **Summary:** <What is actually complete, and what is not?>

## Scope

- **Completed / in scope:** <bullets>
- **Non-goals:** <bullets>
- **Constraints:** <policy, compatibility, performance, or budget limits>

## Context and References

- `<repo-relative/path>` — <why it matters>
- `<command or artifact id>` — <where to find evidence>
- **Assumptions:** <anything the next agent must confirm>

## Changes Made

| File | Change | Rationale |
| --- | --- | --- |
| `<repo-relative/path>` | <one-line change> | <why> |

## Verification Evidence

| Check | Command | Result | Evidence |
| --- | --- | --- | --- |
| `<check name>` | `<exact command>` | `PASS` / `HOLD` / `FAIL` | <exit code + short excerpt or report reference> |

**Not tested / gaps:** <what was skipped and why>

## Open Questions and Risks

- <risk or ambiguity, with impact and suggested owner>
- <none — write "None known" if genuinely empty>

## Next Action

1. <single concrete next step for the receiving agent>
2. <optional follow-up check>

**Stop conditions:** <when the receiving agent should stop and escalate rather than continue>

## Session and Cache Notes

- <fresh session required? stable prefix to reuse? token budget for this handoff?>
```

## Filled Example

```markdown
---
handoff_id: TASK-014
from_role: fast-executor
to_role: deep-reviewer
lane: fast-to-deep
verdict: HOLD
workspace: task-014-cache-key
---

# Handoff: Stabilize cache key for report exports

## Objective

Make report export cache keys deterministic across runs and add a regression test.

## Status

- **Verdict:** `HOLD`
- **Summary:** Key generation is deterministic for string fields; helper test passes. The timestamp field still falls back to wall-clock time when omitted.

## Scope

- **Completed / in scope:** `src/cache_keys.py`, `tests/test_cache_keys.py`
- **Non-goals:** Changing export storage layout or API response shapes.
- **Constraints:** Must remain compatible with existing cached entries for seven days.

## Context and References

- `src/cache_keys.py` — canonical key builder
- `tests/test_cache_keys.py` — new targeted regression test

## Changes Made

| File | Change | Rationale |
| --- | --- | --- |
| `src/cache_keys.py` | Sort mapping keys before serialization | Avoid insertion-order drift |
| `tests/test_cache_keys.py` | Add deterministic-key regression test | Lock in behavior |

## Verification Evidence

| Check | Command | Result | Evidence |
| --- | --- | --- | --- |
| Targeted tests | `python -m unittest tests.test_cache_keys -v` | `PASS` | exit 0; 4 tests passed |
| Full suite | `python -m unittest discover -s tests` | `HOLD` | exit 0; skipped integration tests require a local dataset |

**Not tested / gaps:** Integration tests requiring external data were not run.

## Open Questions and Risks

- Should an omitted timestamp use a fixed sentinel or fail validation? Choosing wrong could change cache hit rates.

## Next Action

1. Deep reviewer: decide sentinel-vs-error behavior and return an execution note for the fast lane.

**Stop conditions:** Any change to export API shapes or stored cache entry format requires human approval.

## Session and Cache Notes

- Start a fresh reviewer session; keep handoff under 600 tokens and avoid pasting full test logs.
```
