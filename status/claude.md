# Status: Claude Code

Only Claude Code edits this file.

## Last updated
- Date: 2026-12-10
- Time (SGT): 00:30
- By: Claude Code

## In progress
Work on the "New v2 design" canvas page, implemented screen by screen. Every PR targets `staging` in supertanai/warroom.

| Owner | Linear key | Branch or PR | Status |
|---|---|---|---|
| Claude Code | WAR-591 | PR 1314 `aditya/war-591-cta-fields` | CTA live link + DM text. Migration APPLY FIRST (merge-first = outage). Codex CLEAN. Waiting on "apply for N". |
| Claude Code | WAR-591 | PR 1315 `aditya/war-591-hook-final-gate` | Hook final reel waits for body cut. Migration; Codex CLEAN. Waiting on "apply for N". |
| Claude Code | WAR-594 | PR 1313 (landing) | 1310/1311 merged; 1312 stranded in parent, 1313 carries it to staging. Waiting on Aditya's merge. |
| Claude Code | WAR-591 | `aditya/war-591-script-tab` (on cta-fields), `aditya/war-591-hooks-tab` (on hook-final-gate) | Script and Hooks tabs as drawn; building |
| Claude Code | WAR-595 | PR 1319 (data) → 1320 (management) → 1321 (mine), stacked | Codex CLEAN all three after 2 rounds. No migration. Merge 1319 first; retarget each upper PR to staging before its merge. |
| Claude Code | WAR-593 | PR 1317 (data, migration APPLY FIRST) + PR 1318 (screens, stacked on 1317) | Codex CLEAN both. Waiting on "apply for 1317". Retarget 1318 to staging after 1317 merges. |
| Claude Code | WAR-591 | PR 1322 | Stale PG tests + ember-kit conflict markers. Codex CLEAN, ready to merge. |
| Claude Code | WAR-591 | PR 1323 (Script tab, stacked on 1314) | Codex reviewing. Retarget to staging after 1314 merges. |

## Blocked
| Owner | Linear key | Blocked on | Needs |
|---|---|---|---|

## Next up
- Claude Code · WAR-591 · PRs for the CTA fields and the hook final gate, then the Script, Hooks and Edits tabs, which are UI only.
- Claude Code · WAR-594 · Arena PRs.
- Claude Code · Dashboard to the v2 boards (after Arena).
- Browser checks owed on staging (not run): TF1–11, JOB-1–12, IB-1–14, CAL-1–10, VS1–16.
