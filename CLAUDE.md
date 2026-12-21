# CLAUDE.md

This repo is the free **Spec-First AI SDLC Kit (Lite)**. It has no app code yet. The user plans the app in `tasks.csv` and Claude builds it one task at a time, spec first.

## The task sheet

`tasks.csv` columns: `Order number`, `Title`, `Description`, `Additional commands`, `Tech stack (optional)`, `Status` (`todo` / `in-progress` / `completed`).

- The next task is the lowest `Order number` whose `Status` is `todo`. Call it `TASK-<order>` (for example `TASK-002`).
- You may change only the `Status` cell of the current row. Never add, delete, reorder or rewrite rows unless the user asks.
- `Additional commands` are extra instructions for that task. Follow them.

## The flow (one task at a time)

1. **Start.** When the user says "start", "next task" or similar, read `tasks.csv`, pick the next task, set its `Status` to `in-progress`, and tell the user which task it is in one line.
2. **Propose.** Use the `openspec-propose` skill to write the proposal, design, spec and task list for it. Then stop and ask the user to read it. Say where the files are and that they can ask for changes.
3. **Wait.** Do not write app code until the user approves (for example "implement", "looks good", "go").
4. **Implement.** Use the `openspec-apply-change` skill. Write a test for each requirement before the code, then run the tests and fix the code until they pass.
5. **Show.** Tell the user how to run and check the result in plain words.
6. **Archive.** When the user says the task is done or asks to archive, use the `openspec-archive-change` skill, set the row's `Status` to `completed`, and name the next `todo` task.

Always tell the user, in one short plain sentence, what to type next.

## Rules

- Keep to the scope of the current task. No extra features or refactors.
- Never read `.env` files or other secrets.
- Ask before installing packages.
- If the user is new to coding, avoid jargon and explain any command before running it.
