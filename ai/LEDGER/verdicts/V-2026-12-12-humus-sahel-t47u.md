# Verdict: humus trajectory, Sahel drought amplification, and overlapping disruptions after Jordan's t47u

**TL;DR.** Accept with revisions. On an infinite horizon, humus under tilled industrial monocropping **decreases relative to the pre-conversion level**; without erosion it levels off at a **lower equilibrium**, and with erosion the A-horizon can be depleted: **supported-with-limit**. The Sahel drought damage amplified by land-use OIE is **supported-with-limit**: the runoff rise during the drought is attributed mainly to land-use/land-cover change, while the rainfall deficit is attributed mainly to ocean forcing, and the response differs by zone. The overlap question is answered by Jordan and is consistent with the Fallacy paper; TCI v7 §15 could not be re-read. The chat answer to Jordan is right in substance, with wording caveats. F-13 unchanged.

**Verdict:** `accepted-with-revisions` · **Date:** 2026-12-12, America/New_York

## Checks run

- PREREG (`83d34e3`) precedes the attack (`3e4eebd`) and this verdict.
- t47u recorded verbatim in GLOSSARY §F7 and ARM-10.
- Verified: Guo & Gifford 2002; Powlson et al. 2022; Moore et al. 2025; Albergel 1987; Descroix et al. 2009 and 2018; Mahé & Paturel 2009; Giannini et al. 2003; Yonaba et al. 2021; Kusserow 2017. Montgomery 2007, Thaler et al. 2021, Broadbalk and Poulton et al. 2018 taken from `ai/CLAIMS_SOIL.md`.
- Fallacy paper line 52 read. TCI v7 §15 not found in the available notebook (sections 1–11). **[Correction (t48u): wrong file; see end of this note.]**
- Layer 0, `main`, and Release text not edited.

## Rulings

| Item | Ruling | Cause / limit |
|---|---|---|
| H humus trajectory, no erosion | **supported-with-limit** | decreases to a lower equilibrium, then levels off; managed inputs can hold or raise it |
| H humus trajectory, with erosion | **supported-with-limit** | A-horizon depletion; part redeposited within fields |
| S Sahel drought damage amplified by land-use OIE | **supported-with-limit** | scope limit: zone-dependent; trigger mainly oceanic; attribution not fully separated |
| Overlap question (Q1, t46u) | **answered by Jordan**: unit follows the OIE that PAE corrects; drought is the trigger it amplifies | consistent with Fallacy line 52; TCI §15 unverified **[Correction (t48u): verified consistent]** |
| “Predictive PAE in conjunction with nature” | recorded as Jordan's term; not defined | — |
| F-13 | unchanged: **indeterminate — data gap** (definition gap narrowed) | — |

## Corrections to the chat answer given to Jordan

- Right in substance. Say “decreases, then levels off at a lower equilibrium” for the no-erosion case.
- The 40–60% range matches Guo & Gifford's −42% (native forest to crop) and −59% (pasture to crop); it is conversion to cropland in general, not specifically tilled monocropping, and the authors call the conclusions working hypotheses.
- The steady-state assumption is challenged by Moore et al. 2025 for conventionally tilled maize and soybean (ecosystem C source).
- Montgomery and Thaler figures are correct (medians 1.537 vs 0.017 mm/yr; 35 ± 11%).
- The Sahelian paradox is correctly described, with the zone and attribution limits above.

## Questions only Jordan can answer

1. Does “humus” mean soil organic matter, or a narrower fraction? And does “depletes” mean relative to the pre-conversion level or falling without limit?
2. What does “predictive PAE in conjunction with nature” mean: acting before the disruption, or acting with natural processes?
3. In the Sahel, is the drought always the trigger and the land-use OIE always the amplifier, or can drought itself be the disruption?
4. Still open from earlier rounds: does he accept the axiom as analytic; which continuity is meant; which composition conditions; what counts as significant external inputs.

## Links

[PREREG](../../PROPOSALS/2026-12-12-humus-sahel-t47u/PREREG.md) · [ATTACK](../../PROPOSALS/2026-12-12-humus-sahel-t47u/ATTACK.md) · [FOUNDATIONS_AUDIT](../../FOUNDATIONS_AUDIT.md) · [GLOSSARY §F7](../../GLOSSARY.md)

## Correction (t48u, 12 December 2026)

The statements above that TCI v7 §15 “was not found” and that consistency was “unverified” were an error: I opened an exploratory notebook (sections 1–11) instead of the attached HTML “Thermodynamically Constrained Infinity v7.” §15 was read in full in t48u. It says: “External stress is independent of the action and is excluded from OIE.” The overlap answer recorded here (the unit follows the OIE that PAE corrects; drought is the trigger it amplifies) is **consistent** with that sentence. §15 does not model amplification of a stress by prior land condition (its update rule is additive); that part of the t47u Sahel ruling rests on the soil and Sahel literature, not on §15. Details: [t48u ATTACK §7](../../PROPOSALS/2026-12-12-dependency-buffer-t48u/ATTACK.md).
