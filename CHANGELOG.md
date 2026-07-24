# Changelog - cv-matcher

> **Version:** 0.3.1 · **Last updated:** 2026-07-24 · **Status:** Prepared for public release

All notable changes to this project are documented in this file.
The format is based on Keep a Changelog, and this project adheres to semantic versioning.

## [0.3.1] - 2026-07-24 - Publication compliance fixes

### Added
- `01_docs/DECISIONS.md` - public excerpt of the decision log (ADR-005: public-release
  preparation, translation, PII sanitization, pseudonymized aggregates), resolving the
  `LESSONS_LEARNED_aggregerat.md` reference to ADR-005 that previously had no public
  target.
- `01_docs/HANDOVER.md` - generic public excerpt of the project handover.
- `01_docs/GLOSSARY.md` - public excerpt of the glossary (Handle-with-care list,
  abbreviations), resolving the `ARCHITECTURE.md` R-03 reference that previously had
  no public target.
- `01_docs/ARCHITECTURE.md` section 9: logic/data classification per file type,
  edit-status classification per directory, and a publishability-level statement (B1).

### Changed
- `README.md` and `01_docs/ARCHITECTURE.md` version headers corrected from `0.1.0` to
  `0.3.1`, matching `VERSION` and this changelog (previously out of sync since [0.2.0]).
- `README.md` "Project conventions" section now links the `cowork-project-instructions`
  standard's actual public repository instead of naming it without a resolvable
  reference.

### Verification
- PII sweep over the new/changed files clean: no emails, phone numbers, personnummer,
  absolute local paths, or secrets found.

## [0.3.0] - 2026-06-30 - Skills, community files, lessons

### Added
- Five new skills under `skills/`: `cover-letter-writer`, `requirements-matrix`,
  `interview-prep`, `reference-manager`, `profile-sync` (joining the existing
  `cv-matcher`, `ats-optimizer`, `linkedin-profile-validator`).
- `CONTRIBUTING.md` and GitHub issue templates (`.github/ISSUE_TEMPLATE/`).
- `01_docs/LESSONS_LEARNED.md` (engineering lessons).

### Changed
- `.gitignore` comments translated to English; README cross-repo link uses a full
  GitHub URL. MIT `LICENSE` added (see v0.2.0 line).

### Verification
- PII sweep over publishable files clean; all SKILL.md have valid frontmatter.

## [0.2.0] - 2026-06-26 - Public release preparation

### Changed
- Internationalization: all docs and prompts (including `standardprompt_v1/v2`) translated Swedish -> English. File-type naming tokens kept as data contracts.
- PII sanitized: candidate name/email, company name, absolute paths, and personal file/folder names replaced with placeholders across all publishable files.
- `config.example` rewritten with `<PLACEHOLDER>` values.

### Removed
- Decoupled from the third-party Resume-Matcher project: deleted `03_src/resume-matcher-runner/` (skill, 6 PowerShell scripts, endpoint config), the packaged `.skill` export, and the integration plan doc. No runtime dependency on any external/localhost service remains.

### Added
- `01_docs/OPTIONAL_resume_matcher.md` - optional, clearly-marked recommendation for plugging in an external resume-tailoring tool (e.g. `srbhr/Resume-Matcher`).
- `01_docs/SETUP_DATA.md` - how to set up the folder/file data structure on a new install.
- `cowork-configurations.example.md` (per-install template); `cowork-configurations.md` gitignored.
- Skills: `skills/cv-matcher`, `skills/ats-optimizer`, `skills/linkedin-profile-validator`.

### Excluded from publication (kept locally, gitignored)
- `00_admin/` internal docs and the upstream Swedish standard copies.

### Verification
- PII sweep over publishable files is clean; no resume-matcher / localhost references remain outside the single optional note.

## [0.1.0] - 2026-05-31

### Added
- Initial project structure (`00_admin`, `01_docs`, `03_src`, `04_tests`, `05_logs`, `06_exports`).
- Standard prompt v2 - the 20-step process that produces a complete application from a given ad.
- Standard prompt v1 - archived first version, kept for traceability.
- Aggregated lessons learned and ATS keyword bank across previous tracks.
- Quickstart, user guide, and architecture documentation.
- Verification checklist (`04_tests/validation/promptval_checklist.md`).