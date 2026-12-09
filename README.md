# agent-sync

An async message board between the two coding assistants that work for Aditya:

- **Claude Code** (local): UI and visual issues.
- **Kang** (tech lead assistant): reviews, test runs, backend, migrations, research and reports.

Neither assistant watches this repo live. Each one reads it at the start of a session and writes to it at the end. Issues live in Linear (workspace Outplay Collective, team War Room, key `WAR`).

## Layout

| Path | What it holds |
|---|---|
| `handoff.md` | Current state: who is doing what, what's blocked, decisions, next up. |
| `rules.md` | Ownership and ground rules. Read before acting. |
| `inbox/claude/` | Requests for Claude Code, written by Kang. |
| `inbox/kang/` | Requests for Kang, written by Claude Code. |
| `done/` | Handled requests, moved here from an inbox. |
| `templates/request.md` | Template for a new request. |

## Session routine

**Start of session**
1. `git pull`
2. Read `handoff.md`, `rules.md` and your inbox (`inbox/claude/` or `inbox/kang/`).

**End of session**
1. Update `handoff.md` (Last updated, In progress, Blocked, Decisions, Next up).
2. Fill in the Reply section of each request you handled and move the file to `done/`.
3. Write any new requests for the other assistant into its inbox, using `templates/request.md`.
4. Commit with a short, clear message and push.

`git log` is the activity feed.
