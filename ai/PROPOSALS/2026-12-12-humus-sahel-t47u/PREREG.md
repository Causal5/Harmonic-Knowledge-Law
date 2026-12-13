# Humus trajectory, Sahel drought amplification, and overlapping disruptions — pre-registration after Jordan's t47u (step A)

**TL;DR.** Jordan asks whether humus increases or decreases on an infinite trajectory under tilled industrial monocropping. He says PAE mostly corrects OIE, but predictive PAE can be applied “in conjunction with nature,” and that the Sahel drought after monocropping cash crops caused damage because water absorption was lacking and runoff was slowed less, from the OIE of disrupting transhumance and monocropping. This file fixes the recording rules and the claim criteria before scoring. It also lists the figures in the chat answer given to Jordan, which will be verified.

## Jordan's words (t47u, 12 December 2026), verbatim

> “Industrial till Monocropping given the fact that it REQUIRES external inputs such as lime and fertilizer and then bio diversity reducing agrochems - depeletes hummus. Given an infinite trajectory will the humus increase or decrease?
>
> Pae looks MOST at correcting OIE (but we can also apply predictive pae in conjunction with nature.) this is what the Maharashtra paper on the Paani foundation's water cup is about. a drought AFTER Monocropping cash crops in the Sahel was a drought in lack of rain causes a problem in the land due to the lack of water absorption and horizontal deceleration from the OIE of disrupting transhumence and Monocropping”

[sic: “depeletes hummus” = depletes humus; “transhumence” = transhumance. Paragraph breaks kept.]

## Recording rules fixed in advance

1. Record t47u verbatim in GLOSSARY (§F7) and ARM-10.
2. Overlap question (Q1 of the t46u verdict): mark **answered by Jordan** — the unit follows the OIE disruption that PAE corrects; external stress (drought) is the trigger it amplifies, not the unit-setter. Check consistency with TCI v7 §15 (said to exclude external stress from OIE) and the Fallacy paper. If the TCI text cannot be located, say so; do not paraphrase it from memory.
3. Record “predictive PAE in conjunction with nature” as Jordan's term, linked to the Paani/Water Cup material already on the branch (`Release/Examples/paani-water-cup-hydrological-pae.md`; `ai/CLAIMS.md` §1). Do not define it beyond his words.

## Claim H — humus trajectory under tilled industrial monocropping, infinite horizon

Split in advance:
- **H-a (no erosion):** humus falls toward a new, lower equilibrium and then stays there (does not fall to zero).
- **H-b (with erosion):** tillage erosion removes the humus-bearing A-horizon, so the stock can keep falling.

Criteria:
- **Supported** (humus decreases) if evidence shows a decrease to a lower level and no recovery under continued tilled monocropping.
- **Supported-with-limit** if it decreases but levels off, or decreases only in part of the cases.
- **Breaks** if humus is stable or increases under continued tilled monocropping without erosion.
- **Indeterminate** otherwise, with cause class.
- Both directions: Broadbalk NPK plots (stable or slightly up?), manure plots (up?), and exceptions (for example clearing Cerrado to cropping). “Humus” and “soil organic carbon / SOM” are not identical terms; flag the mapping and do not define humus.
- Infinite horizon: no experiment runs forever. A claim about an infinite trajectory is an extrapolation; say so.

## Claim S — the Sahel drought damage was amplified by land-use OIE (reduced infiltration, faster runoff)

Criteria:
- **Holds** if verified sources show runoff increased or infiltration fell during the drought decades and attribute this mainly to land-use/land-cover change.
- **Breaks** if sources show the drought damage was not amplified by land use, or runoff did not increase.
- **Indeterminate** otherwise, with cause class.
- Both directions: the rainfall deficit itself was driven mainly by ocean sea-surface temperatures (Giannini et al. 2003); Sudanian contrast (runoff decreased); re-greening and recovery debate; second paradox during rainfall recovery.
- Sources to verify: Albergel 1987; Descroix et al. 2009 (J. Hydrology) and 2018 (Water); Mahé & Paturel 2009; Giannini et al. 2003; re-greening debate.

## Verification of the chat answer given to Jordan

Check each figure and DOI: Guo & Gifford 2002 (40–60% SOC loss on conversion to cropland); Broadbalk fertilized plots and Poulton et al. 2018 (plateau at lower equilibrium); Montgomery 2007 (erosion 1–2 orders of magnitude above soil formation); Thaler et al. 2021 (about a third of Corn Belt cropland lost its A-horizon); the Sahelian paradox. Report exact figures, what was right, and what was wrong or loose.

## Rules

`Release/` on `main` (`37522fc`) wins. Commit only to `ai/evolution`. Layer 0 is immutable. A1–A8 stay undefined. No invented data or citations. Definitions are Jordan's own words. Label funders. B checks both directions.
