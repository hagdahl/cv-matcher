# HANDOVER - cv-matcher

> **Version:** 1.0 (public excerpt) · **Last updated:** 2026-07-24

> This is a trimmed public excerpt of the project handover, generic enough
> to be safe for a public audience. It does not include specific
> application-track counts, employer names, or private data-source paths -
> those live in the private working copy's `00_admin/HANDOVER.md`, which is
> not published (see `.gitignore`, "Publication exclusions").

---

## Purpose

Produce complete job applications (CV, cover letter, requirements matrix,
screening answers, references, lessons learned) tailored per ad, from a
candidate's CV master and a versioned master prompt. See `README.md` and
`01_docs/ARCHITECTURE.md` for the full picture.

## Picking up this project in a new session

1. Read `README.md` for an overview.
2. Read `01_docs/SETUP_DATA.md` to set up the folder/file conventions and
   point `config.local` at your own data sources.
3. Read `01_docs/cv-matcher_quickstart.md` for the operational steps.
4. For a new ad: run `01_docs/standardprompt_v2.md`.
5. After a run: validate against `04_tests/validation/promptval_checklist.md`.

## Environment assumptions

- Windows with PowerShell 5.1 or 7, or any OS capable of running the
  assistant session manually (v0.1: no Python dependency).
- No data is stored in this repository; all data sources are external,
  configured via `config.local` (see `config.example`).

## Key files

| File | Role |
|---|---|
| `01_docs/standardprompt_v2.md` | Master prompt - currently in effect |
| `01_docs/cv-matcher_quickstart.md` | Entry point for a new session |
| `01_docs/LESSONS_LEARNED_aggregerat.md` | Cross-cutting lessons (pseudonymized) |
| `01_docs/ATS_keywords_aggregerat.md` | ATS keyword bank, frequency per term |
| `04_tests/validation/promptval_checklist.md` | Verification checklist |
| `01_docs/DECISIONS.md` | Public decision-log excerpt (ADR-005) |
| `config.local` | Where your data sources are (not published) |

## Known limitations of this public excerpt

Detailed operational handover - specific tracks, deadlines, data-source
inventories - is kept in the private working copy for privacy reasons and is
intentionally not reproduced here.