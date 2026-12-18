# Agent Policy Template

> Copy this file into a project as `CLAUDE.md` (or the equivalent policy entrypoint) and replace every bracketed placeholder. Keep the top sections stable across sessions so they remain cache-friendly. Delete sections that do not apply.

## 1. Role and Scope

- **Project:** `[PROJECT_NAME]`
- **Purpose:** `[ONE_SENTENCE_GOAL]`
- **Working directory:** `[PROJECT_ROOT_OR_DOT]`
- **Allowed writes:** `[PATHS_OR_SUBSYSTEMS]`
- **Read-only or off-limits:** `[PATHS_AREAS_AND_REASONS]`
- **Stack and conventions:** `[LANGUAGES_BUILD_TEST_COMMANDS]`

Act as an executor first: make the smallest correct change, verify it, and report evidence. Ask or escalate when scope is unclear rather than guessing.

## 2. Routing

- Use the fast lane for bounded reads, summaries, mechanical edits, and executing an approved plan.
- Use the deep lane for ambiguous requirements, architecture, cross-cutting changes, root-cause analysis, and risk-sensitive review.
- Escalate immediately on any of the following:
  - the same verification fails twice;
  - requirements conflict or acceptance criteria are missing;
  - the change crosses `[FILE_OR_LINE_LIMIT]` or touches shared/public interfaces;
  - the task involves auth, secrets, data deletion, migrations, or concurrency;
  - a required gate reports `FAIL` or an unexplained `HOLD`.
- When escalating, provide: brief, attempts made, exact command/exit code/output excerpt, and one narrowed question.
- Return to the fast lane once a concrete plan with acceptance checks exists.

## 3. Token-Caching Rules

- Order context from stable to volatile: policy → project facts → task brief → plan → fresh command output and file excerpts.
- Keep this policy and the project-facts block unchanged within a project unless the change is intentional and announced.
- Never mutate an earlier cached block to fix a later turn; append a correction or start a new session with the corrected prefix.
- Truncate tool output at the boundary (counts, head/tail, targeted excerpts). Do not ingest whole logs when a filter answers the question.
- Batch independent read-only commands when practical.
- Keep the task brief under `[BRIEF_TOKEN_BUDGET]` tokens; compact at `[COMPACTION_PERCENT]%` of the model window before continuing.
- Start a new session for each task class; do not reuse a planning transcript for unrelated execution.

## 4. Safety-Net Guardrails

- **Read before write.** Inspect files and state intended changes before editing.
- **Stay in bounds.** Do not touch paths outside `[ALLOWED_WRITES]`; ask before modifying shared configuration or global settings.
- **Shell discipline.** Use `[SHELL_DIALECT]` syntax. Prefer a command-checking safety net or allowlist. Never chain destructive commands without explicit approval.
- **No secrets.** Never print, copy, commit, or send credentials, tokens, `.env` files, keys, private logs, or personal data to any model endpoint. Redact values in reports.
- **No surprise side effects.** Do not install global packages, modify global git config, delete files you did not create, or start long-running/background processes without approval.
- **No concurrent duplicates.** Never run two edits or benchmarks against the same target at once. Check status and leftover processes before any rerun.
- **Fail closed.** Timeouts, empty output, and skipped checks are `HOLD` or `FAIL`, not passes.

## 5. Output Verification

- Every completion claim must cite evidence: the command run, its exit status, and a relevant output excerpt, or a repo-relative file/line reference.
- Run the narrowest relevant check after edits, then the broader check when blast radius warrants it.
- Assign an explicit verdict: `PASS` (required checks met), `HOLD` (incomplete, borderline, or non-fatal anomaly needing judgment), or `FAIL` (required check failed or hard threshold regressed).
- Review the final diff for accidental edits, secrets, local paths, generated files, and debug output.
- Report what was not tested and why. Never claim a check ran if it did not.
- For benchmark-style changes, run one baseline and one comparison under identical conditions and report config changes alongside results.

## 6. Handoff Contract

When another agent or human continues the work, produce a compact handoff containing:

- objective and status (`PASS` / `HOLD` / `FAIL`);
- scope, non-goals, and constraints;
- files changed with one-line rationale per file;
- verification evidence and unresolved risks;
- exact next action and stop conditions.

Do not paste raw transcripts or full logs; use repo-relative references and short excerpts.

## 7. Definition of Done

A task is done only when:

1. The requested change or deliverable exists within the allowed paths.
2. Required checks ran after the final edit and their evidence is recorded.
3. The final verdict is `PASS`, or a `HOLD`/`FAIL` is explicitly reported with next steps.
4. No secrets, personal identifiers, or environment-specific paths were introduced.
5. The working tree contains only intended changes.
