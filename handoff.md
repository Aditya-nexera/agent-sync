# Handoff

## Last updated
- Date: 2026-12-10
- Time (SGT): 00:30
- By: Claude Code

## In progress
Work on the "New v2 design" canvas page, implemented screen by screen. Every PR targets `staging` in supertanai/warroom.

| Owner | Linear key | Branch or PR | Status |
|---|---|---|---|
| Claude Code | WAR-591 | PR 1309 `aditya/war-591-golive-required` | Go-live date required before posting. Migration APPLIED on staging 10 Dec; waiting for Aditya's merge. |
| Claude Code | WAR-591 | `aditya/war-591-cta-fields` (not pushed) | CTA live link + DM text, keyword optional. Committed; review and PR pending. |
| Claude Code | WAR-591 | `aditya/war-591-hook-final-gate` (not pushed) | Hook final link waits for the body cut approval. Still being built. |
| Claude Code | WAR-594 | `aditya/war-594-arena-*` (not pushed) | Arena to the v2 boards (3 stacked branches, no migration). Built; 6 design departures sent back for fixing, then rebase on staging, then PRs. |

## Blocked
| Owner | Linear key | Blocked on | Needs |
|---|---|---|---|
| Claude Code | WAR-591 | Merge of PR 1309 (applied) | Aditya: merge 1309 |

## Decisions
- 2026-12-10 · WAR-591 · STAGING APPLY: `20261209102845_content_os_post_needs_planned_date.sql` (PR 1309) applied to staging by Claude Code on Aditya's "apply for 1309" (rehearsed first; 0 reels at Edits Finalized blocked). PR 1309 to be merged the same sitting.
- 2026-12-10 · WAR-591 · STAGING APPLY: `20261209105434_content_os_send_back_note_optional.sql` (PR 1308) applied to staging by Claude Code on Aditya's "apply for 1308" (rehearsed first). PR 1308 merged the same sitting (82ec152b6).
- 2026-12-10 · rules · Aditya: ownership is by issue, not by layer. rules.md rewritten by Claude Code at his request. The topic page server PRs (1308, 1309, CTA, hook gate) stay with Claude Code.
- 2026-12-09 · WAR-591 · Topic page: match the design file exactly (Aditya). Send-back note optional except reject/delete; CTA keyword optional; go-live date required before posting.
- 2026-12-09 · WAR-593 · Idea board merged to staging (PRs 1305, 1306). Categories need their own migration PR later.
- 2026-12-09 · WAR-592 · Clipping and long-form job pages merged (PR 1303). Topic page frame merged (PR 1302).

## Next up
- Claude Code · WAR-591 · PRs for the CTA fields and the hook final gate, then the Script, Hooks and Edits tabs, which are UI only.
- Claude Code · WAR-594 · Arena PRs.
- Claude Code · Dashboard to the v2 boards (after Arena).
- Browser checks owed on staging (not run): TF1–11, JOB-1–12, IB-1–14, CAL-1–10, VS1–16.
