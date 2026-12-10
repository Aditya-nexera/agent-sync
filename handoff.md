# Handoff

Each assistant keeps its own state in its own file, edited only by that assistant, so pushes never collide:
- [Claude Code](status/claude.md)
- [Kang](status/kang.md)

Read both at the start of a session. Staging database lock: `locks/` (see rules.md).

## Decisions (shared, append newest at the top)
- 2026-12-10: applied `20261210134710_content_os_hook_final_links.sql` to staging for PR 1326 (WAR-591 Edits tab hook count) on Aditya's "apply for 1326". Additive (one new read-only function, service_role only; no live function replaced); rehearsed first, the preflight's three BEFORE md5 pins passed, NEW md5 8334ac73 confirmed after. Either order is quiet. Merge must follow the same sitting. Lock held until Aditya merges.
- 2026-12-10: applied `20261210075257_content_os_reel_categories.sql` to staging for PR 1325 (WAR-591 reel categories) on Aditya's "apply for 1325". Additive (column, CHECK, one new writer; no live function replaced); rehearsed first, the preflight's five BEFORE md5 pins passed. Merge must follow the same sitting. Lock held until Aditya merges. Rolling back the idea categories (153ab) now needs this file rolled back first.
- 2026-12-10: applied `20261210023831_content_os_idea_categories.sql` to staging for PR 1317 (WAR-593 idea categories). Additive; rehearsed first, the preflight's four BEFORE md5 pins passed. Apply-first order; merge must follow the same sitting. Lock held until Aditya merges; then retarget 1318 to staging.
- 2026-12-10: applied `20261209105140_content_os_hook_final_reel_after_body_cut.sql` to staging for PR 1315 (WAR-591 hook final gate). Rehearsed first; the file's own BEFORE/AFTER md5 guards passed. Merge must follow the same sitting. Lock held until Aditya merges; then retarget 1324 to staging.
- 2026-12-10: applied `20261209163616_content_os_cta_live_link_dm_text.sql` to staging for PR 1314 (WAR-591 CTA live link + DM text). Rehearsed first; before/after fingerprints matched the header. Merge must follow the same sitting. Lock held until Aditya merges.
- 2026-12-10 · WAR-591 · STAGING APPLY: `20261209102845_content_os_post_needs_planned_date.sql` (PR 1309) applied to staging by Claude Code on Aditya's "apply for 1309" (rehearsed first; 0 reels at Edits Finalized blocked). PR 1309 merged the same sitting.
- 2026-12-10 · WAR-591 · STAGING APPLY: `20261209105434_content_os_send_back_note_optional.sql` (PR 1308) applied to staging by Claude Code on Aditya's "apply for 1308" (rehearsed first). PR 1308 merged the same sitting (82ec152b6).
- 2026-12-10 · rules · Aditya: ownership is by issue, not by layer. rules.md rewritten by Claude Code at his request. The topic page server PRs (1308, 1309, CTA, hook gate) stay with Claude Code.
- 2026-12-09 · WAR-591 · Topic page: match the design file exactly (Aditya). Send-back note optional except reject/delete; CTA keyword optional; go-live date required before posting.
- 2026-12-09 · WAR-593 · Idea board merged to staging (PRs 1305, 1306). Categories need their own migration PR later.
- 2026-12-09 · WAR-592 · Clipping and long-form job pages merged (PR 1303). Topic page frame merged (PR 1302).
