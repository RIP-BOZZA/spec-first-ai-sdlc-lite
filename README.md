# Spec-First AI SDLC Kit (Lite)

**Stop vibe coding. Build apps with Claude Code the way real teams do: plan it, spec it, then code it.**

You write what you want in a spreadsheet. Claude turns each task into a short spec, you check it, then Claude writes the code and the tests. Free, open source, and small enough to read in five minutes.

▶️ **Watch the full build (21 min, free):** https://www.youtube.com/watch?v=TZCTeUjRL0g

---

## Why spec-first?

Vibe coding fails in two ways:

1. **The AI forgets.** You ask for one thing, get another, ask for a fix, and it forgets what you asked before.
2. **Nobody tests.** The code "looks done" but nothing checks it.

Spec-first adds one step. Before any code, the AI writes down what it will build. You read it and fix it if needed. Then the AI codes against that spec and writes tests that prove it.

## How it works (4 steps)

| Step | You type | What happens |
|---|---|---|
| 1 | `start` | Claude picks the next task from `tasks.csv` |
| 2 | `propose` | Claude writes a plan: what it will build, which files, which tests. **You read it.** |
| 3 | `implement` | Claude writes the tests, then the code, and runs the tests until they pass |
| 4 | `archive` | The task is marked `completed` and its spec is saved. On to the next task |

## What you need

- [Node.js](https://nodejs.org) 22.20 or newer (`node --version` to check)
- [Claude Code](https://claude.com/claude-code), in the terminal or in VS Code (needs a paid Claude plan)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec) (free, open source)

## Quick start

```bash
# 1. Install OpenSpec
npm install -g @fission-ai/openspec@latest

# 2. Get this starter
git clone https://github.com/RIP-BOZZA/spec-first-ai-sdlc-lite.git my-app
cd my-app

# 3. Set up OpenSpec in the project (pick Claude Code when asked)
openspec init
```

Then:

1. Open `tasks.csv` and write your own tasks, one row each, in plain English. Keep `Status` as `todo`. (It comes with a 3-task expense tracker so you can try it first.)
2. Open the folder in VS Code (or run `claude` in the terminal).
3. Type **`start`** and follow what Claude tells you.

## Writing good tasks

| Column | What to write | Example |
|---|---|---|
| Order number | The order to build in | `1` |
| Title | The feature, in a few words | `Add an expense` |
| Description | Who wants it, what, and why. Add the rules | `As a user I want to add an expense... Amount must be more than 0.` |
| Additional commands | Extra instructions for this task | `Save expenses in the browser` |
| Tech stack (optional) | What to build it with | `HTML, CSS and plain JavaScript` |
| Status | Always `todo`. Claude updates it | `todo` |

One feature per row. Small tasks give better results than big ones.

---

## Want the full kit?

This Lite version is the core idea. The **Spec-First AI SDLC Kit** is the complete setup used in the video:

| | Lite (free) | Full kit |
|---|---|---|
| Task sheet (CSV) flow | ✅ | ✅ |
| Spec before code with OpenSpec | ✅ | ✅ |
| Step-by-step playbook PDF for beginners (setup, Windows and Mac, glossary) | | ✅ |
| Specialist agents: architect, front-end, back-end, data engineer | | ✅ |
| Workflow skills: story intake, test-first implementation, code review against the spec, ship | | ✅ |
| Safety guard that blocks risky commands (force push, `rm -rf`, reading secrets) | | ✅ |
| Optional save points with Git | | ✅ |
| GitHub Issues, markdown stories and Azure DevOps (Jira and Linear coming soon) | | ✅ |
| Email support | | ✅ |

**Get it:** [$14 on Gumroad](https://specfirst.gumroad.com/l/yukref?utm_source=github) · 🇮🇳 [₹499 on Topmate (UPI)](https://topmate.io/spec_labs/2461507)

## Questions?

Open an issue here, comment on the [YouTube video](https://www.youtube.com/watch?v=TZCTeUjRL0g), or email specfirstlabs@gmail.com.

If this helped you, a ⭐ helps other people find it.

## License

MIT. OpenSpec is a separate open source project by Fission AI and is not part of this repo.
