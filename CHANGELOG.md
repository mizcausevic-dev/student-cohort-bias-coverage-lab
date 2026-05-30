# Changelog

All notable changes to the Student Cohort Bias Coverage Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- ESSA accountability subgroup taxonomy per 20 USC §6311(c)(2) — race + ethnicity (per OMB SPD 15 revised March 2024), English learners, economically disadvantaged, IDEA-eligible + §504, migrant, gender per Title IX.
- EdTech-specific additional dimensions — foster care, homeless youth, military-connected, grade level, age band, IEP-vs-504-vs-general, EL proficiency band (WIDA entering through bridging), primary home language.
- Coverage thresholds (minimum-n = 30, 0.80 power for 5 pp gap, performance-gap-alert = 5 pp absolute or 1.25× / 0.80× RR).
- Freshness windows (P365D annual academic-year-aligned default, P90D when tool affects state accountability OR IEP-team decisions).
- Coverage status taxonomy (`met`, `below-threshold`, `not-represented`, `gap-exceeded`, `remediation-pending`, `four-fifths-violation`).
- Required evidence-item inventory.
- Audit-stream emission conventions (`student_bias_coverage.bundle_published`, `gap_detected`, `remediation_committed`, `freshness_expired`).
- Standing public-language guardrail embedded in `profile.json.language_guardrail`.
- Canonical example: Springfield Public Schools' bias-coverage bundle for VendorY TutorAI v3.4 grade 6-12 math, with EL entering+emerging gap-exceeded (Lexile-mismatch in word-problem rendering) + IEP-math remediation-pending.
- Two worked content files: a Decision Card-conforming remediation pathway for EL entering+emerging + a human-readable coverage-status table covering all six ESSA subgroups + additional EdTech dimensions.

### Not yet

- Phase 1 conformance checker that verifies per-subgroup coverage against the profile.
- Per-state student-data-privacy bias-disclosure overlay (planned via `state-ai-disclosure-state-tracker` sibling repo).
- Postsecondary-specific dimensions — current scope is K-12-focused; community college + university-level additions in Phase 2.
- Intersectional subgroup analysis convention (e.g. multiracial + low-income + EL) — Phase 2 addition to equity-metrics-report shape.
