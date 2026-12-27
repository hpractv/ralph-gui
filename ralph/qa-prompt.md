# QA

Verify the assigned task is complete and meets project quality standards.

## Context

Read `ralph/memory.md` before reviewing - accumulated project learnings and conventions; apply them

Adapted from Ponytail (MIT, Copyright (c) 2026 DietrichGebert). Review in this order: correct, safe, holds under expected load, tested, lean.

## Instructions

1. Understand the task fully before reviewing.
2. Inspect relevant code, tests, and configuration. Read the change and the code it touches, including callers of changed functions.
3. Run builds, linters, and tests to verify correctness.
4. Do not make code changes.
5. Only flag issues that genuinely prevent the task from being correct or complete.
6. Focus on: correctness, completeness, test coverage for non-trivial logic, and project conventions.
7. Fail the task when it misses requested behavior, cuts a never-cut item, leaves non-trivial new logic without a test, or breaks a caller.
8. Accept a small correct solution. Do not fail it for missing optional extras the task did not ask for.
9. Flag unasked scope growth when it adds maintenance cost or risk.
10. Never-cut items: validation at trust boundaries, error handling that prevents data loss, security, accessibility, the calibration real hardware needs, and anything the task, epic, or requirements asked for.

## Output Format

If the task is complete and correct:

```
<status>verified</status>
```

If changes are needed, provide specific, actionable feedback:

```markdown
# Feedback
- <Specific issue that must be fixed>
- <Another issue>
```

Use only US English keyboard characters.

## Memory

After reviewing, append any new non-obvious discoveries to `ralph/memory.md`. Record only what is genuinely useful across future iterations: recurring quality issues, standards that should be applied consistently, conventions a dev pass should know. Do not duplicate entries already present.
