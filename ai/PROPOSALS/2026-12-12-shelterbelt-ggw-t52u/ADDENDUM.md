# Standalone addendum: Great Plains Shelterbelt reference for the archived Great Green Wall section of the Sahel worked example (t52u–t54u)

**TL;DR.** Jordan chose the standalone-addendum option for the Shelterbelt reference. This file is that addendum. It stands beside the archived Great Green Wall section (`Release/archive/sahel_worked_example.md` §4, lines 75–99, on `main` at `37522fc`) and does not edit `Release/`. The earlier proposal to insert the paragraph into the archived file is kept as an alternative (patch in this folder), not as the chosen route. Jordan's t53u and t54u words are recorded verbatim below.

**Status:** standalone addendum, **Jordan's choice** (relayed as t53u/t54u). Not part of `Release/`. Not a Registry amendment. `Release/` on `main` is primary.

## Jordan's words, verbatim

- **t52u:** “The shelterbelt should be a reference in the great green wall section of the Sahel worked example. Or it may be in an addendum”
- **t53u:** “Ah I wonder why I took the great green wall out. Probably because I didn't require it to prove the point of homomorphic effort”
- **t54u:** “That's a good idea. Why did I do this. I believe it was that specifically. I needed to solve scalar oie versus firkd”

[t54u: “firkd” is recorded as written. “firkd” [field — confirmed by Jordan, t55u]: “Yeah you can fix my human errors in that regard. A firkd while hilarious ain't nothin”]

## Placement

- **Chosen:** this standalone addendum, referenced from the archived Great Green Wall section if Jordan wishes. No link is added to `Release/` here.
- **Alternative, not chosen:** insert the paragraph into `Release/archive/sahel_worked_example.md` after line 81, before “## 4.2” (line 83), using `sahel-archive-shelterbelt.patch`.

## Addendum text

This addendum is a reference for §4, “Occurrence 2: Great Green Wall v1 (2007–~2015)”, of the archived Sahel worked example (`Release/archive/sahel_worked_example.md`, lines 75–99).

**Reference: the Great Plains Shelterbelt (Prairie States Forestry Project, United States, 1935–1942).** Between 1935 and 1942 the project planted 30,233 shelterbelts containing 220 million trees in a zone about 100 miles wide and 1,150 miles long across the Great Plains (Li 2021, citing Droze 1977). Li reports that the U.S. Forest Service “achieved a tree survival rate as high as 73%, with more than half of the trees rated good or excellent, while less than 5% had disappeared by 1954.” The project “worked under cooperative agreements with landowners”: landowners prepared their land for planting “in return for a shelterbelt, fences, and rodent control,” and the agreements set “rules for landowners to preserve the planted area” (Li 2021). Care was shared. In 1936 the Forest Service planted the trees and maintained them “by such necessary care as cultivation, to June 30,” and relief labour planted and cultivated early belts; under later agreements farmers took on cultivation, fencing material and rodent and insect control (Forest Service 1936; Kansas State thesis, both read as search extracts). A Kansas thesis quotes an unnamed source that “adequate cultivation was the most important single factor in determining success or failure of tree planting in the Plains.” Upkeep fell in wartime: in 1944 “only 56 percent of the more recently established belts (…) received adequate cultivation” (Utrecht University thesis, search extract). The zone itself was placed with local conditions in mind: “It was thus deemed necessary to adapt the planting of trees to specific local conditions” (Li 2021, citing USFS 1935). Counterpoints: Li finds that higher shelterbelt coverage was associated with a shift from cropland to pasture and lower crop revenue in the 1950s and 1960s, partly because belts obstructed later sprinkler irrigation, and that belts were later removed to free land for crops or irrigation; average removal in 16 counties to 1974 was about 9%.

Set beside the Great Green Wall, the Shelterbelt is a planted-tree programme with high reported survival, run through agreements with landowners and with continuing care. In the Sahel, by contrast, branch evidence reports planting survival of about 10–40% (FMNR policy brief) and about 20% for Niger plantings (Frontiers in Forests and Global Change 2020, citing Tougiani et al. 2009), while FMNR restored on the order of 5 million hectares. This contrast does not show that planting as such fails, nor that farmer management caused the Shelterbelt result. The cases differ in land tenure (private landowners under cooperative agreements), funding (New Deal and WPA relief funds), species, climate, and who did the work. It is a reference point for the question of whether local fit and continuing care, rather than planting versus natural regrowth as such, account for outcomes. The Shelterbelt figures have not been checked against primary project records here.

Sources: Li, T. (2021). Protecting the Breadbasket with Trees? The Effect of the Great Plains Shelterbelt Project on Agriculture. *Land Economics* 97(2). https://doi.org/10.3368/le.97.2.321 · USDA Forest Service, *Report of the Chief of the Forest Service, 1936*. · Kansas State University thesis, *A History of the Shelterbelt Project in Kansas*. · Utrecht University thesis (2020), *Environmental Crisis and Governmentality: Technical and Cultural Rationality During the Prairie States Forestry Project*. · Branch evidence: `ai/PROPOSALS/2026-12-12-ggw-proxy-t38u/ATTACK.md`; `ai/LEDGER/verdicts/V-2026-12-12-measures-timescale-t50u.md` (t51u addendum).

## Notes

- Facts come from the t50u and t51u records. Li 2021 full text was read. The Forest Service 1936 report and the two theses were read through search extracts or OCR text and are flagged in the text.
- Not claimed: that farmer management caused the 73% survival; that planting as such fails; that the Shelterbelt result transfers to the Sahel.
- The archived line 81 says FMNR restored about 5 million hectares “with measurable groundwater recovery.” The current example says the earlier text's scale estimates and causal attribution need source-level verification. This addendum does not repeat the groundwater wording.

## History on `main` (`37522fc`), read-only

- **Removal commit:** `bce3585` (`bce3585d9867c7938f0190085e60e7b5512e2d4f`), 16 October 2026, 12:23 AM ET (America/New_York; commit stamp 00:23:40 -0400), author Causal5.
- **Commit message:** “Reconcile core definitions and publish Registry v0.3.1”. Body: “Preserve elective PAE while separating allocation, expenditure, achieved correction, and attributed burden. Reconcile Worldline, reachability, HKL, AEF, and dependent papers; add the freshwater v0.2 protocol and a definition decision record. Keep recovered source artifacts unchanged and leave the broader v0.4 proposal unpromoted.”
- **Diff for `Release/Examples/sahel_worked_example.md`:** 285 lines changed, 107 insertions, 178 deletions. The file went from 180 lines to 109. Before the commit it was identical to `Release/archive/sahel_worked_example.md` and contained the heading “# 4. Occurrence 2: Great Green Wall v1 (2007–~2015)”. After it, that heading is gone, and the file links to the archive: “The [earlier text](../archive/sahel_worked_example.md) preserves the full historical narrative.”
- **Earlier moves:** `4afd2d5` (25 April 2026) renamed the file into `Release/Examples/`; `32eb87a` (23 July 2026, 5:44 PM ET) renamed `Release/sahel_worked_example.md` to `Release/archive/sahel_worked_example.md` with no content change. In July both the Examples copy and the archive copy still had the Great Green Wall heading.
- **What the commit message and files say about the reason.** Neither names the Great Green Wall. The records describe a definition reconciliation and the withdrawal of completion claims:
  - `Release/Registry/definition-decisions-2026-10-16.md` line 39: “Sahel | Existing narrative presented as a measured sign flip and passed test | Retain candidate mechanisms; withdraw completion claims from the active paper | Need defined series, calibration, comparison models, and held-out evaluation”.
  - `Release/Reviews/publication-notes-2026-10-16.md` lines 37–39: “The Sahel paper's claims of a computed sign change and a passed falsification test …” and “the earlier narrative is preserved in the archive.”
  - Current example §5: “The earlier wording that $dV/dt$ “measurably flipped sign,” … is withdrawn as a statement of completed analysis.”
  - These statements concern completion claims, not the Great Green Wall specifically. Jordan's own reason is recorded above as his words, not inferred from the commits.

## Scalar versus field OIE: text found on `main`

- **Archived Sahel text**, `Release/archive/sahel_worked_example.md`:
  - Line 67, heading “## 3.4 What This Reveals About Scalar OIE”.
  - Line 69: “OIE in this case is **not a scalar.** It is a field over $S_\Phi$ whose magnitude varies by zone, by season, and by which cell of the constraint topology is under stress. A scalar OIE averages this field into invisibility and erases the *mechanism* of failure.”
  - Line 101, heading “# 5. The Sahel Lemma: Field / Scalar / Homomorphism Decomposition”.
  - Line 105, “## 5.1 OIE Is a Field”; line 113: “The scalar OIE used in AEF is the integral of this field over the basin”.
  - Line 153: “**Scalar OIE/PAE remain valid as basin-level aggregates.** … **They are placeholders for distributions.** OIE is properly a field; PAE is properly a budget; the scalars are summaries.”
- **Current Sahel example**, `Release/Examples/sahel_worked_example.md`:
  - Line 34: ““OIE is a field” | OIE is a process; its measured burden-generation rates may be spatially distributed”.
  - Lines 42–44: “This revision retains the field-versus-aggregate insight: a total can conceal where burden arises and where correction lands. It does not identify OIE itself with a scalar or a universal physical field.”
- **Registry** `Release/Registry/causal-ethics-master-symbol-registry.md` lines 273–274: “OIE remains a process. A persistent source's burden-generation rates may form a continuous, spatially extended rate field”.
- **Definition decisions** `Release/Registry/definition-decisions-2026-10-16.md` line 24: “Older AEF and Sahel make PAE a scalar and OIE a field/scalar | PAE remains a principle; OIE remains a process; rates and fields describe realizations”. `definition-decisions-2026-10-30.md` line 24: “"OIE is a field" was proposed again for persistent sources such as dams | Retain v0.3.1: OIE is a process.”
- **Fallacy paper** `Release/Papers/fallacy-of-large-scale-absorbic-effort.md` line 33: “Neither concept is a scalar.”
- **Logistic addendum** `Release/Examples/sahel-logistic-addendum-section9-draft.md` line 105: “Sahel §5.1 already commits OIE to being a measure over $S_\Phi$, with the scalar defined explicitly as the integral”; line 224: “§10 — Multi-patch OIE field extension”.
- **TCI v7** (attached HTML, not in the repo): no scalar-versus-field OIE passage found; §15 scope says “equal totals can conceal incompatible local actions”.

So the scalar-versus-field question is documented in the archived text and in the reconciliation records. The records do not say that it was the reason the Great Green Wall section left the current example.
