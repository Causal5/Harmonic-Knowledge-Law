# HKL data qualification standard, v0.1

**Status:** Proposed research procedure on `ai/evolution`, 2 December 2026. Not adopted, not a Registry amendment, and not a publication to `main`. This qualifies evidence before interpretation; the [published empirical review procedure](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/main/Release/Examples/empirical-review-procedure.md) still governs computed Registry flags.

**TL;DR.** Qualify a study against an exact claim, not against its prestige or usefulness to HKL. A source that qualifies for one claim can fail the next. Strength in one area cannot compensate for missing evidence in another. Preserve useful observations, but do not promote them into results they cannot support.

## 1. Map the evidence before picking a result

Write the decision or claim in one sentence. Identify the object, quantity, units, population or spatial boundary, time window and lag, intervention or exposure, and comparator if the claim requires one. State what would change the conclusion and what observation would count against it. Lock the inclusion criteria, coverage and data-quality tolerances, exclusions, and decision rule before inspecting the outcomes where feasible. Choose thresholds from the measurement error and the decision at stake, not from what happens to pass. For already seen outcomes, mark the exercise retrospective or exploratory. Date amendments and preserve the original rule.

Log the search terms, sources, dates, inclusion/exclusion reasons, and inaccessible material. Include conflicting and null studies under the same rule as favorable ones. Distinguish independent studies from repeated reports or analyses of the same dataset. For each study, record the strongest claim it can support and the next measurement or design feature needed for a stronger claim. A targeted search is not a systematic review unless its coverage warrants that description.

## 2. Qualify each claim against five gates

| Gate | Minimum question the evidence must answer |
| --- | --- |
| **Provenance and access** | Who collected it, for what purpose, where, and under what protocol? Cite the original source, version, and exact evidence location. Identify accessible data, methods, and code; log restrictions and corrections. Disclose funding or affiliation when available. A published summary can qualify a claim about what was reported without qualifying an independent replication claim. |
| **Measurement and construct fit** | What was directly measured? Separate field observations, participant accounts, proxies, derived values and modeled estimates. Record instruments, units, calibration or validation, detection limits, and transformations as relevant. A proxy qualifies only for its validated use and scale. |
| **Coverage and comparability** | Are sample selection, denominator, timing/cadence, site or cohort boundaries, missingness, and exclusions documented and fit for this claim? Compare like with like, or justify and document the crosswalk. Do not silently replace missing, unreported, or below-detection values with zero. |
| **Inference and alternatives** | Does the design distinguish the asserted mechanism or cause from credible alternatives? State the comparison, pathway evidence, model assumptions or counterfactual appropriate to the claim. Document what could falsify it. A trend or association does not, by itself, identify the intervention effect. |
| **Uncertainty and auditability** | Can the conclusion be traced to records and, if computed, independently recalculated at the relevant precision? Report uncertainty and the sensitivity to material assumptions, windows, exclusions and missing inputs. If these can reverse the conclusion, disclose the instability and withhold the stronger claim. |

Mark each gate **met**, **unmet**, **unknown**, or **not applicable**, with a reason. A required unmet or unknown gate blocks the claim **as worded**. Do not average the gates into a score, or mark a gate not applicable simply because the information is missing.

## 3. Give a disposition, not a study grade

- **Qualified:** Required gates are met for the exact claim and stated scope.
- **Qualified to narrower wording:** State the narrower claim verbatim and the condition preventing promotion. Keep the original stronger claim unqualified.
- **Not qualified:** A required gate fails or cannot be verified. Separate a measurement result inconsistent with the claim from the absence of a usable measurement. Neither automatically falsifies the underlying theory.
- If evidence qualifies a contradiction, retain it as such. Do not downgrade it because it is inconvenient.

Record what kind of claim this is: **description**, **associated response**, **pathway/connection**, **quantity**, or **attribution**. These are claim types, not an automatic ladder. A dye detection may establish a connection without determining volume; a regional volume estimate may say nothing about one intervention.

## Reusable evidence record

`Claim ID | exact wording | claim type | site/population and window | protocol/version and lock or retrospective date | source/locator and data availability | measured vs inferred | comparator/alternatives | gates and reasons | uncertainty | disposition and admissible wording | blocking datum or next test | reviewer/date`

When evidence shifts, append the revised disposition and reason. Keep the earlier record. A verifier should be able to check the gate decisions without reconstructing the search or accepting the author's interpretation on trust.

**First application:** [Runoff storage versus aquifer recharge](runoff-storage-recharge-qualification-pilot.md). For the general planning precedent, see [EPA Data Quality Objectives guidance](https://www.epa.gov/quality/guidance-systematic-planning-using-data-quality-objectives-process-epa-qag-4). That guidance is a reference, not a claim that this proposed HKL procedure is an EPA standard.
