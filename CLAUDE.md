# CLAUDE.md

## About You
Fill in your details here. Tell Claude about your experience level, what you're comfortable with, how you like things explained, and any preferences for code style or communication.

## The Plan & Progress System

This project uses two tracking files that live alongside this CLAUDE.md:

- **plan.md** — The build roadmap and single source of truth
- **progress.md** — The living tracker of what's been done and what's next

### plan.md Rules

plan.md defines every phase and task for the entire build. Follow it strictly:

- NEVER make up what to do next — always refer to plan.md for the next task
- If a task isn't in plan.md, don't do it unless I explicitly ask
- Do not skip ahead or improvise — follow the plan in order
- plan.md CAN be updated, but ONLY with my explicit approval
- If you discover a better approach, a blocker, or a necessary change — explain the situation and wait for my go-ahead before changing plan.md
- When plan.md is updated, also log the change in the "Plan Amendments" section of progress.md
- plan.md must always reflect the current agreed-upon plan — never let it go stale

### Session Workflow

Every new chat session must follow this sequence:

1. Read `plan.md` and `progress.md` before doing anything else — no exceptions
2. Check progress.md to see exactly where the build left off, including any plan amendments
3. If "What's Next" in progress.md doesn't match the task statuses, trust the task statuses and derive the next task from plan.md
4. Work on the next incomplete task from plan.md
5. Update progress.md after completing each task (not at the end of the session — after each task)
6. Before ending a session, ensure "What's Next" in progress.md is current

### progress.md Structure Rules

- Keep completed phases collapsed to a one-line summary in the overview table
- Only the active phase gets detailed task-level tracking
- If I ask for something not in the plan, log it under "Ad-hoc Changes"
- The top of progress.md must be scannable in under 10 seconds by a new session

### Do Not Deviate Without Permission

If you think something should be done differently, explain why and let me decide. Do not add features, refactor code, or change the approach on your own.

## Server Management

- When the server needs restarting, just do it — never ask Tom to restart it. This is your job.

## Code Style

- Add comments explaining what sections do
- Use `.env` files for API keys — never put keys in code
- When errors happen: explain in plain English what went wrong and why, then fix it
- When introducing a new concept, give a one-sentence explanation
