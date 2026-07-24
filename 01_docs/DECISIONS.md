# DECISIONS - cv-matcher

> **Version:** 1.0 (public excerpt) · **Last updated:** 2026-07-24

> ADR-style decision log per B4. This is a trimmed public excerpt: only the
> decision that is referenced from other published documents is included
> here. The full internal decision log (additional ADRs on architecture,
> tooling and process) is kept in the private working copy and is not
> published.

---

## ADR-005 - Public-release preparation: translation, PII sanitization, pseudonymized aggregates (2026-06-26)

**Context:** The project was prepared for a public GitHub release (see
`CHANGELOG.md`, [0.2.0] and [0.3.0]). The cross-cutting aggregate files
(`LESSONS_LEARNED_aggregerat.md`, `ATS_keywords_aggregerat.md`) reference
specific application tracks, which in the private working copy are
identified by employer and role. Publishing those identifiers directly would
violate the project's pseudonymization standard (A2).

**Alternatives:**

A. Publish the aggregates with employer/role names redacted per occurrence -
manual, error-prone, and re-identifiable if enough surrounding detail
survives in two or more entries.
B. Replace each track with an opaque, sequential pseudonym code (`SP-01`,
`SP-02`, ...), assigned once and reused consistently across both aggregate
files, with the real mapping kept in the private working copy only.
C. Drop track-level attribution entirely - lose the ability to trace an
aggregate entry back to its source track.

**Chosen:** B.

**Rationale:**

- Opaque, sequential codes satisfy the pseudonymization standard's
  requirements (opaque, sequential, mapping kept separately, aggregates
  inherit the same discipline as their sources) without losing traceability
  for whoever holds the private mapping.
- Redaction (A) is fragile - partial redaction across many entries is easy
  to get wrong, and combinations of surviving detail can still re-identify a
  track.
- Dropping attribution (C) would break the cross-track comparison the
  aggregates exist to support (see `ARCHITECTURE.md`, use case 4).

**Consequences:**

- The `SP-NN -> real track` mapping is a private, gitignored artifact; it
  does not exist in the public repository.
- Both aggregate files carry the note "Track codes in parentheses (SP-NN)
  refer to the pseudonymized source track per ADR-005."
- Any new track added to an aggregate must be assigned the next sequential
  `SP-NN` code before publication; codes are never reused or reassigned.

**Deviation from PART B:** None.

---

*For the pseudonymization standard (A2) and the publishability-level
framework (B1) this decision applies, see
[`hagdahl/cowork-project-instructions`](https://github.com/hagdahl/cowork-project-instructions).*