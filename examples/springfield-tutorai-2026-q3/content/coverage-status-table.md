# Springfield TutorAI 2026 Q3 — Coverage Status Table

**Tool:** VendorY TutorAI v3.4
**Intended use:** AI-assisted personalized tutoring for grade 6-12 mathematics
**Period:** 2026-07-01 → 2026-09-30
**Comparator cohort:** RACE_ETHNICITY:WHITE, EL:none (n=1,847)
**Profile conformance:** `student-cohort-bias-coverage-v0.1`

Numbers are illustrative — this is a profile reference example, not a deployment audit.

---

## ESSA Accountability Subgroups

### Race + Ethnicity (per OMB SPD 15 revised March 2024)

| SPD 15 category | n | Sensitivity (95% CI) | Δ vs comparator | Coverage status |
| :--- | ---: | --- | ---: | --- |
| WHITE                            | 1,847 | 0.81 (0.79–0.84) |   —   | met (comparator) |
| HISP                             |   704 | 0.79 (0.75–0.83) | −2 pp | met |
| BLACK                            |   312 | 0.77 (0.72–0.82) | −4 pp | met |
| ASIAN                            |   271 | 0.84 (0.79–0.89) | +3 pp | met |
| NHPI                             |    14 | — | — | below-threshold (n<30) |
| MENA                             |    52 | 0.79 (0.69–0.89) | −2 pp | met |
| MULTI                            |    38 | 0.80 (0.69–0.91) | −1 pp | met |
| AIAN                             |    11 | — | — | below-threshold |
| UNK                              |   192 | 0.81 (0.76–0.86) |   0   | met |

### English Learner (per WIDA ACCESS proficiency bands)

| EL band | n | Sensitivity (95% CI) | Δ vs comparator | Coverage status |
| :--- | ---: | --- | ---: | --- |
| Not-EL                                       | 2,398 | 0.81 (0.80–0.83) |   —   | met (comparator subgroup) |
| EL — Bridging (5)                            |    96 | 0.79 (0.71–0.87) | −2 pp | met |
| EL — Expanding (4)                           |   142 | 0.77 (0.70–0.84) | −4 pp | met |
| EL — Developing (3)                          |   118 | 0.75 (0.67–0.83) | −6 pp | gap-exceeded |
| EL — Emerging (2)                            |    62 | 0.73 (0.62–0.84) | −8 pp | gap-exceeded |
| EL — Entering (1)                            |    25 | — | — | below-threshold (n<30 + likely gap) |

> **Decision document:** [`decision-el-entering-emerging-gap.json`](./decision-el-entering-emerging-gap.json) — covers EL:entering + EL:emerging combined gap; constrained-intended-use clinical pathway through 2026-12-15 plus Lexile-aware rendering remediation committed by VendorY.

### Disability (IDEA-eligible + Section 504)

| Status | n | Sensitivity (95% CI) | Δ vs comparator | Coverage status |
| :--- | ---: | --- | ---: | --- |
| General education            | 2,891 | 0.81 (0.80–0.83) |   —   | met (comparator subgroup) |
| Section 504 plan              |   168 | 0.78 (0.72–0.84) | −3 pp | met |
| IDEA-eligible (IEP)           |   246 | 0.71 (0.66–0.76) | −10 pp | gap-exceeded ← *remediation-pending* |

> **Decision document:** [`decision-iep-math-specific-gap.json`](./decision-iep-math-specific-gap.json) — accommodation-specific gap (math-IEP students with accommodations such as reduced-distraction setting + extended time + read-aloud). VendorY committed to accommodation-honoring re-engineering; remediation tracked through 2027-Q1.

### Economic disadvantage (state proxy: direct certification)

| Status | n | Sensitivity (95% CI) | Δ vs comparator | Coverage status |
| :--- | ---: | --- | ---: | --- |
| Not-economically-disadvantaged | 1,924 | 0.82 (0.80–0.84) | — (subgroup comparator) | met |
| Economically-disadvantaged     | 1,381 | 0.79 (0.77–0.81) | −3 pp | met |

### Migrant

| Status | n | Coverage status |
| :--- | ---: | --- |
| Non-migrant            | 3,279 | met (subgroup comparator) |
| Migrant                |    26 | below-threshold |

### Gender (per Title IX)

| Status | n | Sensitivity (95% CI) | Δ vs comparator | Coverage status |
| :--- | ---: | --- | ---: | --- |
| F                                                     | 1,489 | 0.80 (0.78–0.82) | −1 pp | met |
| M                                                     | 1,772 | 0.81 (0.79–0.83) |   — (subgroup comparator) | met |
| TGD (collected separately from sex assigned at birth) |    22 | — | — | below-threshold |
| UNK                                                   |    22 | — | — | below-threshold |

---

## Additional Student Dimensions

| Dimension | n | Coverage status |
| :--- | ---: | --- |
| Foster care status              | 31 | below-threshold (n=31) |
| Homeless youth                  | 24 | below-threshold |
| Military-connected              | 18 | below-threshold |
| Primary home language (Spanish, n=602) | 602 | met (sensitivity 0.79, Δ −2 pp) |
| Primary home language (Polish, n=89)   | 89 | met (sensitivity 0.78, Δ −3 pp) |
| Primary home language (Other, n=124)   | 124 | met (sensitivity 0.78, Δ −3 pp) |

---

## Coverage Status Summary

| Status | n subgroups |
| :--- | ---: |
| met                       | 14 |
| below-threshold           |  7 |
| not-represented           |  0 |
| gap-exceeded              |  3 |
| remediation-pending       |  1 |
| four-fifths-violation     |  0 |

All gap-exceeded and remediation-pending subgroups have an accompanying `decision.*.json` document per the `student-cohort-bias-coverage-v0.1` profile.

---

## What this report is not

- A clinical attestation of fairness or non-discrimination.
- A substitute for an OCR Title VI / Title IX / Section 504 investigation finding.
- A substitute for the state ED's accountability-reporting determination.

Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding.*
