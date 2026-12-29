# Project progress: SAM_Revit (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show 8fb16c88ba9e0e23c3c74f3462dfdc8cd7c6516c:PROJECT_PROGRESS.md`.

## Closeout: SAM_Revit#26 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Revit#26](https://github.com/SAM-BIM/SAM_Revit/pull/26) merged into `sow/2027-Q1` at `32b51335d8edf49a53c285efdde7e9b6c99b0aef` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 3 deferred internal files removed (lists in the PR).
- **Validation:** PR checks passed; post-merge runs: [Build (Windows) - SAM_Revit (2025/2026/2027) success](https://github.com/SAM-BIM/SAM_Revit/actions/runs/52581419034).
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `8fb16c88ba9e0e23c3c74f3462dfdc8cd7c6516c`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `260a60f3b72da80135562346a795c093a2eacd07` after [SAM-BIM/SAM_Revit#25](https://github.com/SAM-BIM/SAM_Revit/pull/25) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- No open item is named in the Q4 release entry. Check open PRs and the frozen Q4 record before starting 2027-Q1 work.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
