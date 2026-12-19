# Context: weekly continuous-improvement review (Kishen Raval)

This repository's session runs Kishen's Saturday `weekly-continuous-improvement-review` (trig_01DpWVHZCoVFDgKJSN8aWxE6, 10:00 EAT) and the reminders it sets. The trigger's stored prompt governs every run; this file adds what earlier runs learned. Last updated 19 Dec 2026.

## Where things are (OneDrive, driveId `b!a5iyc_7yqEO0QcqhUcuIjpjr2cIfJPlNhAp1FTyq03M6CejBkAUzQ54ZGhu-5VZp`)

| Item | Item id |
|---|---|
| `Claude/Shared Skills/` | 01XDSR5V655AYDP6TLGFFZKI32UVA3NZTW |
| `Claude/Shared Skills/_maintenance/` (reports, release records) | 01XDSR5VZSHTYWHKUGQFAIFK5O2JPQTWKD |
| `Claude/Shared Skills/_releases/` (backups) | 01XDSR5V3IOMJ53WWD4FAI4EBVULCTG6LO |
| Rules of Engagement `SKILL.md` | 01XDSR5V7YN2JMPJ7S4ZFJO5TXDDZ5BJYN |
| Group MD Email `references/triage-learning.md` | 01XDSR5V3DCH2XCGCDSZDZRN53LGJFTESU |
| `Claude/Email loop/scoreboard.md` | 01XDSR5VYWEE5UG2YJ75HKQBWGBTVHEHYR |
| Root `CLAUDE.md` (over 40 KB: never rewrite through the connector) | 01XDSR5V2RSMBBK2IUGFAZCQ5IN56D4ZYN |
| 12 Dec report | 01XDSR5V5FZL5SZQIAWFB3YHUDX7BWQNUU |
| 19 Dec report | 01XDSR5V5BD7HS3UK4LVAK7LLCRABY55QF |
| `references/triage-learning 2026-12.md` (weekly email sections) | 01XDSR5VYO6JBEPQBTOVDINDU5AIGVCB4N |

## Lessons from earlier runs

1. **The Codex skills sync runs on Saturdays at about 10:05 EAT.** It writes `_maintenance/<date> skills sync.md` and the Save packages in `Claude/Skills to save <date>/`, with a numbered `00 What changed.md`. Check `_maintenance` after 10:05 before reporting the sync as missing. Do not touch the Codex list. If this run changes a skill after the sync, put only that skill's replacement package in a subfolder named "Saturday review - replaces item N", with a short read-me.
2. **The daily learner writes `scoreboard.md`.** Re-read it immediately before writing. If it changed during the run, do not write it; put the coverage row in the report annex instead. This happened on 12 Dec.
3. **Worker restarts.** A call that comes back as "did not run" may or may not have run. Re-read the target (size and SHA-256) before retrying. On 12 Dec, restarts held the report for about 19 hours. If the deadline is missed, say so at the top of the report.
4. **Uploads.** Send a file by reference (`sha256:<hex>:<absolute path>`) with `expectedBytes`, then read it back with `?as=file` and compare the size and SHA-256. `parentItemId` must be a folder id, never a file id.
5. **A routine that posts into its own session** (the Nightly refresh, the folder-context roll-up and the cleanup) can only have its prompt changed from that session. `update_trigger` from here is refused. Give Kishen the exact old and new text to paste.
6. **Permission prompts.** The allow list in `.claude/settings.json` already covers the OneDrive writes and draft tools and is on the default branch. On 15 Dec Kishen asked for regular approvals to be always-approve, yet the prompt still appeared. The likely remaining causes are outside the repository: the connector's per-tool setting in claude.ai, or the session mode (Auto).

## Open items as of 18 Dec 2026

Kishen answered the 12 Dec review on 18 Dec; the results are appended to the 12 Dec report. Still open:
- Q3 Loya: ruled 18 Dec. The penalty clock runs from the advance payment, with a 15-day grace period. Inspection notice stays 14 days and drawing review stays 10 working days. The R5 draft to Abhinay (Cc Mohit) challenges Loya's cuts. Still unruled: the 25/25/50 payment and Loya's notice of revised rates.
- The term sheet row 8 fallback still says "grace ≤ 2 weeks" against the new 15-day standard.
- Company-mailbox scan: connector added; ran 19 Dec. Its prompt still says "never a grace period" (19 Dec approval 6).
- 19 Dec review: approvals 1–10 and Q1–Q5 wait for Kishen's reply (report section 4). Proposed T34–T36 and B90 are not in force.
- The CHANGELOG and rules.md text for Q1–Q5 waits for the Mac session (`_maintenance/2026-12-18 release record (capex Q1–Q5).md`).
- Triage rules are numbered to T33; the next rule is T34. triage-learning.md is 40,538 B, at the 40 KB limit: put further rules in a release record.
