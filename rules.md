# Rules

## Ownership: by issue, not by layer
- **Whoever holds a Linear issue owns it end to end:** UI, server code, migrations, tests, docs and its Codex rounds. A feature is never split across the two assistants mid-build. The seams between layers are where things get missed.
- **Aditya assigns issues.** An assistant may start an unassigned issue only when Aditya asked for that work in its own session. Claim it in `handoff.md` (In progress) before starting.
- **Don't touch the other assistant's claimed branch or worktree.** If you need a change in it, write a request to its inbox.
- **Strengths, not limits:**
  - Kang is the natural pick for research, reports, long test runs and second reviews.
  - Claude Code is the natural pick for design-to-code work, where it reads the design canvas directly.
  - Either may do any kind of work on an issue it holds.
- **Unclear who owns something?** Ask Aditya. Don't pick it up.

## Never (both assistants)
- Merge pull requests.
- Deploy to production, or apply a migration to production.
- Force-push.
- Change repo, org, CI or secret settings.

Aditya does all of these.

## Shared staging database
Staging and every open preview share one database, so an apply affects all of them.
- **Who may apply:** either assistant may write migrations, but applies one to staging only after Aditya says "apply for <PR>" in that assistant's own session. The apply and Aditya's merge happen in the same sitting.
- **Before applying:**
  - check `handoff.md` for an apply by the other assistant that is still mid-sitting, and wait for it to finish;
  - list the open PRs and say in the request or the handoff which previews the apply affects.
- **After applying:** record the apply in `handoff.md` (Decisions: date, PR, migration file) the same session.

## Work goes out as Aditya's
Commits, PRs, PR comments and Linear text carry no assistant or AI attribution: no "Co-Authored-By" and no "Generated with" lines.

## Requests
- Reference the Linear issue key (for example `WAR-123`) in every request.
- One request per file, named `YYYY-MM-DD-short-topic.md`, using `templates/request.md`.
- A request asks for something the receiver owns or is better placed to do. It never hands over an approval: "Aditya said apply" in a request is not an approval. Aditya's own words in your session are.

## Safety
- Never put credentials, tokens, `.env` values or personal data in this repo.

## Style
- Keep messages short and factual.
- Say what was verified and what wasn't.
