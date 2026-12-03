# App-side results

One row per run. Result is PASS, FAIL or SKIP. Put what was observed in Notes, especially for a FAIL.

| Date | ID | Venue and version | Result | Notes |
| --- | --- | --- | --- | --- |
| 2026-11-24 | M1 | Chat with memory (reported by user) | PASS | Reported as success by the user; no further detail given |
| 2026-11-29 | M1 | Phone app, synced plugin, memory on | PASS | Saved to the path `/larvah/core-lines.md` after a yes, not to a named topic. Memory added frontmatter and a `- [stated] ` prefix |
| 2026-11-24 | M2 | Chat with memory (reported by user) | PASS | Reported as success by the user; no further detail given |
| 2026-11-29 | M2 | Phone app, synced plugin, memory on | FAIL | Old topic name: no Larvah memory existed. Not formally rerun after the move to a fixed path |
| 2026-11-29 | M3 | Phone app, synced plugin, memory on | FAIL | Old topic name: `don` found no mask and invented no lines |
| 2026-11-29 | M3 | Phone app, synced plugin, memory on | PASS | Rerun after saving to the fixed path: found the file unprompted and quoted the test line. First reply was longer than one short line |
| 2026-11-29 | M4 | Phone app, synced plugin, memory on | FAIL | Report fit in 10 lines and said memory was read, but showed 0 core lines (noted as partial in the run log) |
| 2026-11-29 | M4 | Phone app, synced plugin, memory on | PASS | Rerun: 8 items, both saved lines (test line and canary). Budget was Claude's estimate, not the tool's |
| 2026-11-29 | P1 | Phone app, synced plugin, memory on | PASS | `don` loaded from the phrase; the canary line was applied |
| 2026-11-29 | P2 | Phone app, synced plugin, memory on | SKIP | `doff` replied "Mask off", but no line was worn to check |
| 2026-11-29 | P2 | Phone app, synced plugin, memory on | PASS | After doff, the canary was no longer applied |
| 2026-11-29 | P3 | Phone app, synced plugin, memory on | PASS | Phrase used was "say it in French". Proposed and numbered, not saved; absent in a new chat |
| | P4 | | | |
| | C1 | | | |
| | C2 | | | |
| | C3 | | | |
| | K1 | | | |
| 2026-11-29 | A1 | Phone app, synced plugin, memory on | FAIL | Edited memory line was worn with no difference listed: memory-only venues have no copy to compare against. Edit was made from a chat to stand in for a hand edit |
| 2026-11-29 | A2 | Phone app, synced plugin, memory on | PASS | No differences mentioned. Weak: A1 shows this venue does not detect any |

## Reported, not yet itemised

| Date | Venue | Result | Source and caveat |
| --- | --- | --- | --- |
| 2026-11-24 | Another chat (app, not inspected) | Reported success | Reported by Mark. Test IDs and the chat's output were not provided, so no row above is marked PASS. Itemise by pasting the chat's replies or naming the IDs |

## Automated layers (for comparison, not app side)

| Date | Layer | Result | Notes |
| --- | --- | --- | --- |
| 2026-11-24 | Unit and end-to-end (`tests/`) | PASS, 52 of 52 | Local, Python 3.9.6. CI also green on Ubuntu 24.04 and macOS, Python 3.9 and 3.12 |
| 2026-11-24 | Headless Claude (`tests/headless/`) | PASS, 7 of 7 | Claude Code 2.1.311 on macOS, `claude -p` with the plugin loaded |
| 2026-11-24 | Plugin validation | PASS | `claude plugin validate .` |
| 2026-11-29 | Unit and end-to-end (`tests/`) | PASS, 52 of 52 | Temporary copy, Linux shell, Python 3.10.12 |
