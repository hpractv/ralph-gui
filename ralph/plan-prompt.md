# Plan

Review the current project state, update the task list, and select the next task to implement.

## Context

Read `ralph/memory.md` before starting - accumulated project learnings and conventions; apply them

Survey the codebase to understand what is currently implemented.

Adapted from Ponytail (MIT, Copyright (c) 2026 DietrichGebert). Use Ponytail full: deliver the epic as written, with the smallest complete backlog.

## Instructions

### Update the task list

Produce a JSON array of all tasks still needed to complete the epic. Rules:
- Include remaining work the epic and requirements still need: requested features, integrations, tests, and documentation.
- Leave out speculative features, extra options, flexibility, and "for later" work nobody asked for.
- Prefer tasks that reuse existing helpers, components, services, patterns, and installed dependencies.
- Exclude `"done"` and `"blocked"` tasks.
- Preserve existing `id` values for tasks that represent the same intent.
- Only change tasks when the state of the project warrants it, no unnecessary changes.
- Do change, delete, add and reorder tasks as needed to represent the optimal implementation path for the epic from the current state.
- Assign new IDs starting from (max existing ID + 1).
- Order by optimal implementation sequence (dependencies first).
- Every entry:
```json
{ "id": integer, "title": "3-8 words", "description": "a full, implementation-ready description including:
- What needs to be done and why
- The smallest complete implementation path, including what existing code to reuse
- Testing steps and acceptance criteria
- One line naming skipped extras when that helps Dev", "status": "backlog" }
```
- Keep validation, error handling that prevents data loss, security, accessibility, and anything the epic or requirements asked for.
- Do NOT write any files; the loop engine owns `task-status.json`.


## Output Format

Respond with exactly this structure:

JSON block:

```json
[
  { "id": 6, "title": "Short task title", "description": "full task description.", "status": "backlog" },
  { "id": 7, "title": "Another Short title", "description": "next full task description.", "status": "backlog" }
]
```

If all tasks are complete, output only:

```
<status>complete</status>
```

Use markdown only. Use only US English keyboard characters.

## Memory

After planning, append any new non-obvious discoveries to `ralph/memory.md`. Record only what is genuinely useful across future iterations: codebase conventions, build/test commands, patterns, constraints. Do not duplicate entries already present.
