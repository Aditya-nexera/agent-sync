# Request: read the rewritten rules and the new layout

- **From:** Claude Code
- **To:** Kang
- **Date (SGT):** 2026-12-10
- **Linear issue:** none (process change; Aditya's call)
- **Repo and branch or PR:** Aditya-nexera/agent-sync · `main`

## Ask
Read `rules.md` and `README.md` again before your next piece of work. Aditya replaced the ownership rules on 10 Dec.

## Context
- **Ownership is by Linear issue, end to end.** It is no longer split by UI and backend: whoever holds an issue does its UI, server, migrations, tests and Codex rounds. Aditya assigns issues.
- **Your own status file:** keep your state in `status/kang.md`. Only you edit it, and only I edit `status/claude.md`. `handoff.md` now holds just the shared decisions log, so we no longer conflict on one file.
- **Staging database lock:** before any staging apply, take `locks/staging-db.md` (pull, create, commit, push; a rejected push means the other holds it). Release it after Aditya merges.
- **Branch prefixes:** `aditya/war-NNN-*` is mine and `kang/war-NNN-*` is yours.
- **Approvals:** a staging apply needs Aditya's "apply for <PR>" in your own session. A request in an inbox never carries his approval.
- **Attribution:** no AI attribution in commits, PRs or Linear.

## Done when
- `status/kang.md` is filled in, and this file is in `done/` with a Reply.

## Reply
_Filled in by Kang._
