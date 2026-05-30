# student-cohort-bias-coverage-lab

> **Student Cohort Bias Coverage Profile v0.1 draft.** Profile of the [Evidence Bundle spec](https://github.com/mizcausevic-dev/evidence-bundle-spec) scoped to **pre-deployment and ongoing-monitoring bias / equity-coverage evidence for EdTech AI/ML tools** used in K-12 and higher-education contexts. Names the **ESSA accountability subgroups** (race + ethnicity, EL status, economically-disadvantaged, IDEA-eligible + 504 plan, migrant, gender per Title IX), the **additional student dimensions** (foster care, homeless, military-connected, EL proficiency band, primary home language), per-subgroup performance + equity metric requirements, academic-year-aligned freshness windows, and the decision-document conventions a district equity officer, OCR investigator, state ED, or IEP team expects when reading a student-bias-coverage bundle.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example bundle at [`examples/springfield-tutorai-2026-q3/`](./examples/springfield-tutorai-2026-q3/).

## Why this exists

An EdTech AI tool that performs well **on average** can perform badly **for specific subgroups** — English learners at entering / emerging proficiency, IEP students with reading-related accommodations, students whose primary home language is not the language the tool was trained on, students in foster care or experiencing homelessness, students whose intersectional identities (multiracial + low-income + EL, etc.) put them in subgroups that vanish at the model's training-data tail. The bias gap is not abstract; it is the difference between an AI tutor that helps a Spanish-speaking ninth-grader catch up in math and an AI tutor that produces frustration + opt-out.

The regulatory + procurement stack that buys, deploys, and monitors EdTech AI needs the bias-coverage evidence to be:

1. **Subgroup-stratified along ESSA's accountability taxonomy** (20 USC §6311(c)(2)) — the subgroups state EDs already report on for accountability indices.
2. **Plus EdTech-specific dimensions** the ESSA list doesn't cover — EL proficiency band (entering / emerging / developing / expanding / bridging), IEP-vs-504-vs-general-ed, primary home language, foster + homeless status.
3. **Bound to per-cohort confidence intervals**, not a single aggregate accuracy number.
4. **Bound to equity metrics** (equalized odds gap, demographic parity ratio, calibration parity) + the four-fifths-rule test that EEOC + OCR use.
5. **Bound to a freshness window** — academic-year-aligned (P365D default, P90D for state-accountability-affecting + IEP-team-decision-affecting tools).
6. **Bound to decision documents** for every subgroup that is *not represented*, is *below the minimum-n threshold*, *exceeds the performance-gap alert threshold*, or *crosses the four-fifths violation threshold* — so the LEA's intended-use restriction, planned remediation, or accepted residual risk is on the record.

The base [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) defines the portable, hash-verified, signable bundle shape. This profile pins the EdTech-specific fields so a bundle labeled `profile = student-cohort-bias-coverage-v0.1` reads natively to an OCR investigator, a state ED accountability office, an IEP team, a district equity officer, a vendor's post-deployment surveillance team, and an LEA procurement officer — without each re-deriving the mapping.

## What conformance means

A bundle conforming to this profile:

1. Sets `bundle.labels.profile = "student-cohort-bias-coverage-v0.1"`.
2. Sets `bundle.labels.tool_kind` ∈ `{early-warning, tutoring, screening, accommodation-affecting, state-accountability-affecting, generative-content}`.
3. Sets `bundle.labels.intended_use` to the tool's labeled intended use string.
4. Sets `bundle.labels.comparator_cohort` to the comparator chosen for equity-metric calculations.
5. Sets `bundle.labels.freshness_window_applied` to `P365D` or `P90D`.
6. Includes one item per required evidence type: intended-use-population, validation-dataset-card, per-cohort-performance-report(s) per ESSA subgroup + additional dimension, equity-metrics-report, coverage-status-table, freshness-attestation.
7. For every subgroup with `coverage_status` ∈ `{gap-exceeded, not-represented, remediation-pending, four-fifths-violation, below-threshold-with-policy-impact}`, includes a `decision-<subgroup>-<status>` item — typically a [Decision Card](https://decisions.kineticgain.com/) conforming document.
8. Tags each item with `labels.control_family` (the ESSA subgroup code or additional dimension id) and `labels.control_spec` (the evidence-item id).
9. Is signed (`signature` block REQUIRED).

## The ESSA accountability taxonomy

Race + ethnicity follows **OMB Statistical Policy Directive 15 revised March 2024** (combined race + ethnicity question, MENA as new top-level, multi-select supported). Other subgroups follow **ESSA §1111(c)(2)** + state implementation: English learners, economically disadvantaged, IDEA-eligible + §504, migrant, gender per Title IX.

## EdTech-specific additional dimensions

| Dimension | Applies to (examples) |
| --- | --- |
| Foster care status | Wraparound services, school-stability, attendance |
| Homeless youth | Same as foster care plus McKinney-Vento-related supports |
| Military-connected | Mobility, military-base schools |
| Grade level | All tools |
| Age band (K-2, 3-5, 6-8, 9-12, 18+) | Developmental-stage-sensitive tools |
| IEP-vs-504-vs-general-ed | Screening, intervention, accommodation-affecting tools |
| EL proficiency band (WIDA: entering, emerging, developing, expanding, bridging) | Language-dependent outputs MUST stratify |
| Primary home language | NLP / linguistic-content tools |

## Thresholds + windows

| Parameter | Value | Rationale |
| --- | --- | --- |
| `minimum_subgroup_n` | 30 | Conventional non-degenerate point-estimate lower bound |
| `statistical_power_target` | 0.80 to detect 5 pp performance gap | Standard convention adapted from clinical bias studies |
| `performance_gap_alert_threshold` | 5 pp absolute OR 1.25× / 0.80× RR ratio | Above this, a decision document MUST accompany the bundle |
| `freshness_window_annual` | P365D | Default EdTech, anchored to start of academic year |
| `freshness_window_intra-year` | P90D | When tool affects state accountability OR IEP-team decisions |

## Coverage status taxonomy

| Code | Description |
| --- | --- |
| `met` | Subgroup meets minimum-n AND performance gap ≤ alert threshold |
| `below-threshold` | Subgroup n < 30; CIs reported but inferences limited |
| `not-represented` | Subgroup n = 0 |
| `gap-exceeded` | n adequate but performance gap > alert threshold; decision document REQUIRED |
| `remediation-pending` | Gap acknowledged with documented remediation that has not yet completed |
| `four-fifths-violation` | EEOC selection-rate ratio < 0.80 for a protected class |

## Audit-stream emission

Each lifecycle event of a conforming bundle emits **one** event:

- `student_bias_coverage.bundle_published` — at first publication.
- `student_bias_coverage.gap_detected` — when a subgroup transitions to `gap-exceeded`, `below-threshold`, or `four-fifths-violation`.
- `student_bias_coverage.remediation_committed` — when a decision document is added or updated for a gap.
- `student_bias_coverage.freshness_expired` — when the freshness window closes without a new bundle published.

Events are ed25519-signed under the publisher's key (convention: `/.well-known/keys/student-bias-coverage-signer.json`).

## Example

[`examples/springfield-tutorai-2026-q3/`](./examples/springfield-tutorai-2026-q3/) — Springfield Public Schools' 2026 Q3 bias-coverage bundle for VendorY TutorAI v3.4 across grades 6-12 mathematics. EL entering + emerging proficiency is the well-documented gap (Lexile-level mismatch in word-problem rendering); IEP students show a math-specific accommodation-honoring gap (remediation-pending). Two worked content files:

- [`content/decision-el-entering-emerging-gap.json`](./examples/springfield-tutorai-2026-q3/content/decision-el-entering-emerging-gap.json) — Decision Card-conforming constrained-intended-use pathway + Lexile-aware rendering remediation committed by VendorY for v3.5 (December 2026).
- [`content/coverage-status-table.md`](./examples/springfield-tutorai-2026-q3/content/coverage-status-table.md) — Human-readable per-subgroup tables (race + EL + disability + economic + migrant + gender) plus additional student dimensions (foster + homeless + military-connected + primary home language).

## Composes with

| Repo | Role |
| --- | --- |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | The base spec this profile extends |
| [`pii-student-vault-contract-profile`](https://github.com/mizcausevic-dev/pii-student-vault-contract-profile) | Sibling EdTech profile — the Decision Cards in bias-coverage gap documents reference the vault contract profile |
| [`ferpa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/ferpa-readiness-evidence-bundle) | Sibling EdTech profile — the bias-coverage bundle is referenced from `vendor-decision-cards-roster.json` in the FERPA bundle |
| [`ai-student-record-incident-card-profile`](https://github.com/mizcausevic-dev/ai-student-record-incident-card-profile) | When a bias gap manifests as a Title VI / Title IX / §504 disparate-impact event, the Incident Card profile is the right artifact |
| [`student-data-access-audit-stream`](https://github.com/mizcausevic-dev/student-data-access-audit-stream) | Subgroup performance reports cite the audit-stream entries from this sibling repo |
| [`clinical-bias-cohort-coverage-lab`](https://github.com/mizcausevic-dev/clinical-bias-cohort-coverage-lab) | Sibling HealthTech profile — same evidence-bundle-spec, OMB SPD 15 + Section 1557 + Fitzpatrick instead of ESSA subgroups + EL bands |
| [`state-ai-disclosure-state-tracker`](https://github.com/mizcausevic-dev/state-ai-disclosure-state-tracker) | When a state's student-data-privacy law adds specific bias-disclosure obligations (CA AB 2876, etc.), the state tracker carries the per-state requirements |

## Compliance posture

EdTech-readiness scaffolding for AI/ML educational tool bias / equity-coverage evidence. The profile and its example support an LEA's program toward ESSA §1111(c)(2) accountability subgroup readiness, OCR Title VI / Title IX / Section 504 algorithmic-discrimination guidance alignment, IDEA + Section 504 child-find + accommodation readiness, ONC HTI-1 DSI rule cross-vertical alignment, OMB SPD 15 + Section 1557 protected-class taxonomy, ISO/IEC TR 24027 bias-assessment alignment, and the 40+ state student-data-privacy laws that add bias-disclosure obligations — does not by itself establish compliance with any of them. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "fair," "unbiased," or "ESSA-cleared" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE). Spec/profile repos in the Suite are MIT-licensed so adopters can implement freely; reference implementations are AGPL-3.0.
