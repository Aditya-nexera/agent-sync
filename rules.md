# Rules

## Ownership
- **Claude Code:** UI and visual issues.
- **Kang:** reviews, test runs, backend, migrations, research and reports.
- **Aditya:** anything unclear. If ownership isn't obvious, ask Aditya; don't pick it up.

## Never (both assistants)
- Merge pull requests.
- Deploy to production.
- Force-push.
- Change repo, org, CI or secret settings.

Aditya does all of these.

## Requests
- Reference the Linear issue key (for example `WAR-123`) in every request.
- One request per file, named `YYYY-MM-DD-short-topic.md`, using `templates/request.md`.

## Safety
- Never put credentials, tokens or personal data in this repo.

## Style
- Keep messages short and factual.
- Say what was verified and what wasn't.
