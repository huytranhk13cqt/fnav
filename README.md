# Financial Business Analytics — Master Repo

Master Git repository serving as anchor for Claude Code cloud workflows (Ultraplan, Background Tasks).

## Purpose

This is a **minimal anchor repo** at the root of the Financial/ workspace. It exists to satisfy cloud agent infrastructure requirements (git repo + GitHub remote) without bloating the repo with course data files.

## Scope

**Tracked at this level:**
- `.gitignore` — comprehensive exclusion patterns
- `README.md` — this file

**Not tracked at this level (excluded via .gitignore):**
- All course material subfolders (`1_seminar/`, `2_transcript/`, `3_reading/`, `4_lab/`, `6_image/`, `notebooklm/`, `ppt/`, `research/`) — bulk data
- `5_assignment/` — has its own dedicated git repo at `5_assignment/assignment2/` (remote: `huytranhk13cqt/financial-analysis`)
- All binary file types (xlsx, pdf, png, docx, etc.)

## Course Context

- **Unit:** ACCT5034 Analysis and Visualisation of Financial Data
- **Institution:** Curtin University, Bentley campus, Western Australia
- **Semester:** 1, 2026
- **Student:** Tran Duc Huy (ID 21886207)

## Related Repositories

- **Assignment 2 working repo:** [huytranhk13cqt/financial-analysis](https://github.com/huytranhk13cqt/financial-analysis) — contains marking rubric, audit Python scripts, draft report, plan-relevant markdown notes for Assignment 2 SOAR Report compilation.

## Plan Files

Plan files for Claude Code workflows are stored in user-level `.claude/plans/` directory (outside this repo). Cloud agents access plans via Claude Code system APIs, independent of git repo content.
