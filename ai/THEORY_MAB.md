# Theory multi-armed bandit (MAB) registry

**24 November disposition for ARM-05.** The [study boundaries](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/f81967de6cca7062133fa1e28f2304e17e27f314/Release/Examples/central-valley/README.md#study-boundaries-adopted-24-november-2026) are fixed. The [public-data inventory](../Release/Examples/central-valley/worked-fills/2026-11-21-tulare-lake-72019/DWR-COVERAGE.md) found paired DWR records and a calendar-year/water-year break in pumping totals. Continue source matching and uncertainty accounting. Bite 5 scoring remains at `wait` pending matched series and prespecified limits, weights and held-out comparisons.

**Launch Pad Session 1 (24 November 2026, Rounds 20–24).** ARM-05 stays `wait`. Boundaries and a DWR signed head contrast are now in hand, but weights, a held-out metric, and a zone-locked volume conversion are not, and Round 24 shows that Table 3-1 totals do not instantiate \(Q_{sw}\) or \(D_W\). ARM-06 and ARM-07 are opened at `wait` and are not developed. Bite 5 remains unscored. \(V\) was not constructed.

**Status:** accepted-with-revisions (Round 16 / Session 3). Ratification-pending as a process aid on `ai/evolution`. It is not Layer 0, not a registry amendment, and not an official HKL primitive. It is not a fitted bandit algorithm and it does not assign numeric rewards.

**Opened:** 2026-11-21, America/New_York (Session 3, Round 16), after four worked-example rounds (12–15).

## TL;DR

Jordan asked that if base theory moves forward, it be fashioned like a multi-armed bandit: first assess whether it is beneficial to explore from a premise. This file is the arm registry and assessment log. Candidate premise extensions are arms. An assessment — expected information value, cost, risk to Layer 0, falsifiability, and worked-example evidence as a qualitative reward signal — is written **before** an arm is developed. Worked-example results from Rounds 12–15 are used as that signal. In this opening cycle, four arms are dropped and one is marked wait. **No arm is developed here.** Layer 0 is unchanged.

## How an assessment is written (before any development)

Each arm record has:

1. **Premise / arm.** The candidate extension, in one paragraph.
2. **Expected information value.** What would be learned if the arm were explored, and whether that knowledge is required to proceed under Layer 0.
3. **Cost.** Data, protocol locks, and review burden.
4. **Risk to Layer 0.** Whether exploring it would quietly rewrite v0.3.1, invent primitives, restore withdrawn claims, or treat application quantities as universal.
5. **Falsifiability.** What observation would drop the arm later.
6. **Worked-example reward signal.** Qualitative only, taken from retrieved and computed Session 3 results (and standing Session 1–2 constraints). Not a numeric score.
7. **Decision.** `explore`, `exploit`, `wait`, or `drop`, with a date. `exploit` would mean developing a already-supported arm; none is in that state here.

Do not develop an arm in the same cycle that first assesses it, unless Jordan directs otherwise. A `drop` or `wait` is a complete outcome. A `wait` is not an `explore` and is not permission to score Bite 5, choose weights, or construct \(V\). It expires only after a new assessment written when the missing official series and predeclarations are actually in hand. “Reward signal” in this file is qualitative prose, not a computed score, prior, or regret bound.

## Round 17 note (2026-11-23)

Round 17 opens `ai/GLOSSARY.md` as a terminology map / erratum against Registry v0.3.2 and the reconciled papers. It invents no definitions, restores no withdrawn claims, and does not extend the premise. It is therefore **not registered as an arm** and no arm is developed in that cycle.

## Round 18 note (2026-11-23)

Round 18 records Jordan’s source-precedence rule (`Release/` on `main` is primary; everything else is subject to obsolescence) and rechecks the glossary against that tree. It invents no definitions and does not extend the premise. It is **not registered as an arm** and no arm is developed in that cycle.

Round 19 is a clarification and correction sweep after `main` moved to `270942c`. It invents no definitions, develops no arm, and does not extend the premise. It is **not registered as an arm**.


## Launch Pad Session 1 note (2026-11-24)

Rounds 20–24 are pre-registered stress tests of the current Release model. Two held, two were indeterminate, and one broke as a scope / object-class limit (Table 3-1 totals). No arm is developed in this session. ARM-05 is reassessed below and stays `wait`. ARM-06 and ARM-07 are assessed for the first time and marked `wait`. A `wait` is not permission to score Bite 5, choose weights, construct \(V\), or invent a mixed surface-water symbol.

## Arm records

### ARM-2026-11-21-01 — Spatial above/below Keokuk contrast as sink-impairment

- **Premise / arm.** Treat a spatial contrast of ebonyshell (or hosts) above versus below Lock and Dam 19 as the registry’s same-reach sink-impairment counterfactual.
- **Expected information value.** Low under present rules: the ebonyshell protocol already says the above/below contrast is spatial, not automatic sink-impairment. A new premise would mainly relabel a contrast the protocol already refuses to treat as impairment.
- **Cost.** Would require rewriting a locked protocol distinction and new same-reach counterfactual data that have not been retrieved.
- **Risk to Layer 0.** Medium-high: it would blur a documented application distinction and invite treating an application contrast as a universal impairment rule.
- **Falsifiability.** A retrieved same-reach (dam-absent vs dam-present) recruitment series could still be used under the existing protocol without this arm.
- **Reward signal.** Round 12 filled dam status and discharge context and still found no recruitment series, so \(\eta\) and *severed* remain unassigned. That does not reward a shortcut from spatial contrast to impairment.
- **Decision (2026-11-21):** `drop`. Do not develop.

### ARM-2026-11-21-02 — uADS or ICRCC carp-passage figures as host-passage or \(\eta\)

- **Premise / arm.** Treat official uADS effectiveness, or the ICRCC “about 50 percent” reduction in Silver Carp and Bighead Carp passage, or native-fish behavioral results, as evidence of host-fish passage or ebonyshell \(\eta\).
- **Expected information value.** Low: those quantities are about an invasive-carp deterrent, not pathway-restoring host access for ebonyshell.
- **Cost.** Low to quote, high if allowed to substitute for \(\eta\).
- **Risk to Layer 0.** High if a carp-deterrent result became a renewal-ratio or correction result.
- **Falsifiability.** The ICRCC sentence is already plural (“these dam structures”) and covers BAFF plus uADS; detailed results were still forthcoming in 2026–2027 in the retrieved plan.
- **Reward signal.** Round 12 retrieved those records and declined to use them as \(\eta\) or as a Keokuk fish-passage result. The official project at Lock 19 is a deterrent, not a fish passage.
- **Decision (2026-11-21):** `drop`. Do not develop.

### ARM-2026-11-21-03 — Score Bite 5 / \(V_W\) now on 5-022.12 or “the” Central Valley

- **Premise / arm.** Using currently retrieved USGS field measurements and/or the published CVHM2 “approximately 158 km³” figure, score Bite 5 or compute \(V_W\) for Tulare Lake 5-022.12 or for the Central Valley, with weights chosen now.
- **Expected information value.** Low now: a score without locked official study-boundary choice (among official options), hydrologic-year convention, weights, and a held-out metric would not be a Bite 5 test.
- **Cost.** High review cost and a high chance of having to withdraw the score later.
- **Risk to Layer 0.** High: ad-hoc weights and a mixed model-output / sparse-well score could be mistaken for validation.
- **Falsifiability.** The Round 4 checklist already states what must be locked first.
- **Reward signal.** Round 13: locked 5-022.12 contrast of USGS 72019 spring 2015 vs 2024 returned **n=0** qualifying wells (coverage, not “no change”); DWR/CASGEM not retrieved; 158 km³ is an abstract quotation for a larger domain through 2019, not a 5-022.12 2015–2024 head change.
- **Decision (2026-11-21):** `drop` as a present-tense scoring arm. Do not develop a score now.

### ARM-2026-11-21-04 — Construct Sahel \(V\) or restore \(dV/dt\) sign-change from WDI series

- **Premise / arm.** Use the official Niger precipitation climatology (151.0 mm/year) and/or national cereal yield (1961–2022) to construct \(V\) or to restore the withdrawn claim that \(dV/dt\) measurably flipped sign, or that the framework passed a falsification test.
- **Expected information value.** Low: those series do not fill comparable locations, interannual rainfall, or steps 1–5 of the bounded test.
- **Cost.** Low to misuse, high to unwind.
- **Risk to Layer 0.** High: it would restore withdrawn wording and skip the locked step order.
- **Falsifiability.** Current Sahel §5 already withdraws the completion claims; the plan forbids \(V\) before steps 1–5.
- **Reward signal.** Round 14: AG.LND.PRCP.MM is a repeated national long-term average, not interannual site rainfall. Round 15: cereal yield is interannual but is not rainfall and not an FMNR result. CHIRPS was not retrieved. Comparable locations remain UNFILLED-REQUIRED.
- **Decision (2026-11-21):** `drop`. Do not develop.

### ARM-2026-11-21-05 — Later dictionary fill once DWR/CASGEM (or equivalent) and predeclarations exist

- **Premise / arm.** After official water-level or storage series with usable coverage (for example DWR/CASGEM/SGMA, or a denser USGS product), and after official study-unit, hydrologic-year, weights, and held-out metric are locked, fill dictionary fields and only then assess whether a Bite 5 / application test is informationally worth running.
- **Expected information value.** Potentially high *later*, because Rounds 13–15 show that the missing inputs are coverage and predeclarations, not a need for a new primitive.
- **Cost.** High (data retrieval, boundary choice among official options, weight lock). Worth paying only after those locks exist.
- **Risk to Layer 0.** Low if the existing checklist and inheritance firewall are kept; high if exploration starts by inventing weights.
- **Falsifiability.** If retrieved official series still cannot support a locked contrast, the arm stays at wait or drops; it does not become a score of zero change.
- **Reward signal.** Round 13’s n=0 and unretrieved DWR series, plus Jordan’s still-open official CV/SJV boundary question, say “not yet,” not “explore now.”
- **Decision (2026-11-21):** `wait`. Do not develop in this cycle. Re-assess only after the missing official series and predeclarations are actually in hand.

- **Reassessment (2026-11-24, Launch Pad Session 1).** Study boundaries are now locked (USGS CVHM2 footprint, the 19 Bulletin 118 5-022 subbasins, and Tulare Lake 5-022.12 for the pilot). Round 20 supplies a locked DWR Good-pair sign contrast (fall 2019–2025 holds; the spring companion, not the decision, has the opposite sign). That is not a volume conversion, not a spatially weighted subbasin head, and not a held-out metric. Round 24 shows that Table 3-1 totals cannot be assigned to \(Q_{sw}\) or \(D_W\) under published labels. Weights, a held-out comparison, and a zone-locked volume conversion remain missing.
- **Decision (2026-11-24):** `wait`. Do not develop. Do not score Bite 5.


### ARM-2026-11-24-06 — CHIRPS (or equivalent) at predeclared Sahel step-1 locations

- **Premise / arm.** After Sahel bounded-test step 1 locations are predeclared, use a pre-locked rainfall product (for example CHIRPS v2.0) at those locations as an environmental precursor series. Round 21 already shows that a Niger national CHIRPS mean is interannual (CV 0.171) while WDI AG.LND.PRCP.MM is a repeated 151 mm climatology. That national-mean result is not a license to construct \(V\) or to pick locations after seeing the maps.
- **Expected information value.** Potentially high *later*, once locations are locked, because a climatology series cannot support an interannual precursor test and CHIRPS can.
- **Cost.** Moderate once locations are predeclared; high if location choice is left open and becomes a fishing expedition.
- **Risk to Layer 0.** High if locations are chosen post hoc or if a national mean is treated as a site contrast. Low if step 1 is locked first and withdrawn Sahel claims stay withdrawn.
- **Falsifiability.** If predeclared locations still cannot support a locked contrast (coverage, missing years, or an unusable polygon), the arm stays at wait or drops; it does not restore withdrawn claims.
- **Reward signal.** Round 21 holds the “WDI is not interannual” diagnosis and also shows that a national mean leaves step 1 unfilled.
- **Decision (2026-11-24):** `wait`. Do not develop until step 1 locations are predeclared.

### ARM-2026-11-24-07 — Independent \(C_{irr}\) for the Tulare temporal-mining signature

- **Premise / arm.** Lock an irreversible-compaction or storage-capacity-loss series that is independent of the InSAR already used in v0.2 C-zone storage (for example an extensometer or another product not already in that storage calculation), and only then test whether the protocol §5 conjunction is completable.
- **Expected information value.** High *later*, because Round 23 shows the public WY 2025 filing cannot complete the signature under the independence rule.
- **Cost.** High (source identification, overlap check against the v0.2 C-zone inputs, window lock).
- **Risk to Layer 0.** High if the same InSAR is reused as if it were independent, or if deliveries are used to declare the signature fired or failed without both limbs. Low if the independence rule is kept and the signature stays unassigned until both limbs lock.
- **Falsifiability.** If no independent public series can be locked, the arm stays at wait or drops; that is not a finding that the signature failed.
- **Reward signal.** Round 23 is indeterminate (no independent \(C_{irr}\)). Round 24 further shows that Table 3-1 totals are not a locked \(D_W\). Round 28 searched the locked catalogs (USGS extensometers, DWR/SGMA InSAR, CGPS and benchmarks, the Brandt et al. data-release landing page, and OpenET) and found no qualifying independent series for 5-022.12.
- **Decision (2026-11-24, reaffirmed 2026-11-25 after Round 28):** `wait`. The Round 28 search did not put an independent series in hand. Do not develop the arm and do not evaluate the conjunction.

## Foundations audit note (2026-12-12)

The [foundations audit](FOUNDATIONS_AUDIT.md) records five arms at `wait`. None is developed. Arms that touch Layer 0 or Jordan's own terms can only be decided by Jordan.

### ARM-2026-12-12-08 — Operational reading of CI-A₀

- **Premise / arm.** State what “reality” and “break” mean in CI-A₀, for example a light-cone / causal-horizon reading, so that some observation (such as a vacuum-decay scenario) could count for or against it.
- **Expected information value.** High: it turns definitional immunity into a bounded physical claim.
- **Cost.** Low in text; Layer 0 can only be changed by Jordan.
- **Risk to Layer 0.** Direct. Only Jordan may amend the Charter.
- **Falsifiability.** Gained if adopted.
- **Decision (2026-12-12):** `wait` — Jordan decision.
- **Answered by Jordan (t44u, 12 December 2026) — definitions of reality and break, verbatim:** “Reality means Ontic reality. Causal reality a human has a trajectory through. *Break* reality in context of the irreducible axiom: we cannot damage ontic reality or degrade it's intrinsic laws or continuity by any AGENTIC actions. We can say this as nothing from within system A can be LARGER than System A. More than that. Something subject to system As rules can not deny the rules. Only engineer in congruence to them.” [sic: “it's” = its; “system As” = system A's.]
- **Status after answer:** answered by Jordan; recorded in [GLOSSARY §F5](GLOSSARY.md).
- **Jordan (t46u, 12 December 2026), gravity sentence, verbatim:** “No cognitive agent can create from within the rules something that breaks intrinsic laws. There's no bomb that suddenly shuts off gravity as a natural feature” Recorded as a restatement of the axiom, **consistent with the analytic reading, pending his explicit yes**. Question 4 (does he accept the axiom as analytic?) stays open. The re-test ([verdict](LEDGER/verdicts/V-2026-12-12-ci-a0-t44u.md)) rules CI-A₀ under these definitions **analytic** (true by definition; a legitimate hard core with no empirical work of its own); the continuity prong stays **indeterminate — definition gap**. No Charter edit was made. Whether to adopt any operational reading into Layer 0 remains Jordan's decision, and he alone may amend it. Open questions for him: which continuity is meant; whether “destabilize” in the source file includes a local vacuum bubble; whether “intrinsic laws” means the underlying theory only.

### ARM-2026-12-12-09 — Closure residual in the AEF balance

- **Premise / arm.** Require each application of the AEF burden balance to report the closure residual between independently measured terms, so the balance is not true by construction.
- **Expected information value.** Moderate to high for every field application.
- **Cost.** Low (additive procedure).
- **Risk to Layer 0.** None.
- **Decision (2026-12-12):** `wait`.

### ARM-2026-12-12-10 — Pre-declared classification rule for the scaling thesis

- **Premise / arm.** Define “centralization” and “adequate local resolution” before outcomes, then classify named cases (for example the Montreal Protocol) and test the strong thesis.
- **Expected information value.** High; this is the most falsifiable thesis in the corpus.
- **Cost.** Moderate.
- **Risk to Layer 0.** Low; the paper already calls the universal version falsifiable.
- **Decision (2026-12-12):** `wait`.
- **Answered by Jordan (t35u, 12 December 2026), verbatim:** “Centralization as for the documentation would be best examples precisely in the Sahel worked example. Local is speaking of micro parcels. In the regards of the African Sahel those micro cells are the land parcels that local farmers manage.”
- **Jordan's centralized half (t36u, 12 December 2026), verbatim:** “The structural bureaucracies that decided to flatten the locality of thensahel with massive cash crops” [sic: “thensahel” = “the Sahel”]
- **Jordan's answer on the Great Green Wall (t37u, 12 December 2026), verbatim:** “The great green wall is another example of what I address in the Fallacy of large scale PAE.” GGW v1 is a centralized case.
- **Jordan's argument on ozone (t39u, 12 December 2026), verbatim:** “The ozone problem WAS a centralized problem in the sense that technology and then handling thereof caused the damage. How and why? AM HOT MAKE COLD. one single approach was implemented regardless of locality and micro conditions. The centralized solution was therefore apropos to an invalid  smoothing operator that caused significant OIE (use of entropy here is under review). Continue your current task.” Formalized as a candidate rule only (see ARM-2026-12-12-13). The OIE entropy wording is under review (ARM-2026-12-12-12).
- **Jordan (t40u, 12 December 2026), verbatim:** “That's just requisite variety and good regulation... For the ozone. Who smallpox FITS my approach with SAHEL. a single governing agency cannot simply declare this will be done and it is executed. At least not without allowing agents to adapt to local micro structures to carry it out. This is why I use lyapunov basins. WHO failed the overarchinf centralized approach only to realize they must form to the locality of the micro they wished to innoculate. And history is replete with Prohibitions that cause lucrative black markets to pop up. - the global war on drugs versus Portugal's decriminalization approach. The CFC problem of ozone breakdown wherein one technology released CFC where the chlorine stabilize by bonding with an oxygen molecule or ions whatever in the o3 molecule for 100k molecules of 100 years of activity. We are still within the 100 years of ACTIVE chlorine. So yeah the ban is for a long rubber band before it shows but improvements by that logic. The solution came from a centralized agreement. The problem affects micro locality but the ozone layer is macro scope problem” [sic: “Who” = WHO; “overarchinf” = overarching; “innoculate” = inoculate] Relayed reading: Q2 answered — centralized = a uniform approach imposed without letting executing agents adapt to local micro-structure, not administration per se. Q1 partly answered.
- **Jordan (t44u, 12 December 2026), verbatim, updated local definition:** “Local in context of the African Sahel means that FMNR to smaller homomorphic parcels. Local in general is going to define the smallest buffer applicable and agents need to adapt a solution (even centralized) to the homomorphic conditions of the smallest affected unit of the problem/solution pair.” (Also in the same message: the definitions of reality and break; see ARM-08.) Reading: local = the smallest applicable buffer / smallest affected unit of the problem/solution pair; the Sahel instance is FMNR on smaller parcels. Not an agent definition.
- **Jordan (t45u, 12 December 2026), verbatim, closing the “homomorphic” question:** “Homomorphic is meaning a structure preserving map. Humanity must applily absorbic effort against a structure preserving map of their specific locality. Because I am saying micro comprises macro therefore homorphic effort (requisite variety is necessary that matches the variety of the problems couple with good regulator theorem)” [sic: “applily”, “homorphic”, “couple”.] The term is intentional and means a structure-preserving map, **not** “homogeneous.” Prior art: Conant & Ashby 1970 ([10.1080/00207727008920220](https://doi.org/10.1080/00207727008920220)); Ashby 1956, ch. 11. HKL's apparent addition is the smallest-affected-unit application with “micro comprises macro” composition; that composition needs stated conditions (coupling, lumpability-type consistency, fixed modes) per the t44u attack. “Smallest affected unit” needs a pre-declared way to identify the unit before outcomes. F-13 unchanged: indeterminate — data gap.
- **Jordan (t46u, 12 December 2026), verbatim:** “The smallest unit is scored by the problem. Pae tends to respond to OIE. Our Disruptions. In Sahel it is parcels. In the muscles example it is specific species in a specific ecosystem dependency. Industrial Monocropping is a flattening macro approach which destroys micro ecological models to create a managed macro scale that is not naturally occurring nor sustainable without significant external inputs. For example. No cognitive agent can create from within the rules something that breaks intrinsic laws. There's no bomb that suddenly shuts off gravity as a natural feature” [sic: “muscles” = mussels.] Reading: the smallest unit is scored by the problem, the disruption PAE responds to. **Question 6 (fixing the unit before the outcome) answered by Jordan:** the unit is set by the footprint of the OIE disruption, not by the outcome. Candidate pre-declaration rule (agent formalization, not adopted): disruption, then footprint, then smallest unit whose dependency it breaks; **indeterminate — definition gap** where disruptions overlap ([verdict](LEDGER/verdicts/V-2026-12-12-smallest-unit-t46u.md)). F-13 unchanged.
- **Jordan (t47u, 12 December 2026), verbatim:** “Industrial till Monocropping given the fact that it REQUIRES external inputs such as lime and fertilizer and then bio diversity reducing agrochems - depeletes hummus. Given an infinite trajectory will the humus increase or decrease? Pae looks MOST at correcting OIE (but we can also apply predictive pae in conjunction with nature.) this is what the Maharashtra paper on the Paani foundation's water cup is about. a drought AFTER Monocropping cash crops in the Sahel was a drought in lack of rain causes a problem in the land due to the lack of water absorption and horizontal deceleration from the OIE of disrupting transhumence and Monocropping” [sic: “depeletes hummus” = depletes humus; “transhumence” = transhumance.] Reading: **overlap question answered by Jordan** — the unit follows the OIE disruption that PAE corrects; drought is the trigger it amplifies, not the unit-setter. Consistent with Fallacy line 52 (exogenous disturbances distinguished from burden growth as identifiers of OIE). TCI v7 §15 not re-read this session. “Predictive PAE in conjunction with nature” recorded as Jordan's term ([verdict](LEDGER/verdicts/V-2026-12-12-humus-sahel-t47u.md)).
- **Correction (t48u, 12 December 2026):** the t47u note above and the verdict say TCI v7 §15 “could not be re-read.” That was an error (wrong file opened). §15 was read in full in t48u: “External stress is independent of the action and is excluded from OIE,” consistent with the t47u overlap answer. §15 does not model amplification of stress by prior land condition, and says it does not establish that distributed management always wins or that a Lyapunov basin exists.
- **Jordan (t48u, 12 December 2026), verbatim:** “Mineral fertilizer in tilled monocrop plots in the wheatbelt is a prescription drug treatment for a disease. A dependency increasing our fragile dependency chains leaving the soil, if ever there were a mineral fertilizer embargo, for example, or a price gouge, for example, WILDLY vulnerable at the sustainability level. That study is CRAP because it is pae monotonically freezing OIE. Humus is humus from the institutional term humus. Soil organic matter. Deplete means reduced to a homomorphic level of need. We are extracting from soil and must put back into the soil from somewhere else. These are dependency chains and extraordinarily expensive. Industrial fertilizer is imported from Russia is it not? The answer to the Sahel question is going to depend on how much BUFFER of ground water was sequestered in the land versus depletion rate and drought duration. Are we then extracting water too? We can influence the buffer - this is why the Paani Foundation's water cup is a study. Pae to be pae would be homomorphic in applied varieties relative to the local 'problem' or predictive measure. Pae becomes OIE when we are re-writing local conditions (this is tilled Monocropping for example) Is the area desertifying and gets a few but rains? We should dig swales and key lines etc. we should plant trees etc plat species that help capture water and increase biodiversity and create sun shelters to ease local crusitication and soil degredation. Etc.” Recorded in [GLOSSARY §F8](GLOSSARY.md). Not adopted as a rule. Humus = soil organic matter; “deplete” = “reduced to a homomorphic level of need” (no operational threshold yet); the PAE→OIE criterion is logged as ARM-14. Rulings: [t48u verdict](LEDGER/verdicts/V-2026-12-12-dependency-buffer-t48u.md).
- **Status after answer:** answered by Jordan; recorded in [ai/GLOSSARY.md §F1](GLOSSARY.md). The re-score ([verdict](LEDGER/verdicts/V-2026-12-12-scaling-thesis-arm10.md)) leaves the scaling thesis **indeterminate**: “local” is now defined as farmer-managed parcels, but “centralization” is identified only by examples, the current Sahel worked example names no centralized programme, and the Sahel drift-sign claim is withdrawn. Second scoring after t36u ([verdict](LEDGER/verdicts/V-2026-12-12-scaling-thesis-arm10-t36u.md)): still **indeterminate** — definition gap (narrowed) + data gap, with a scope limit. Third scoring after t37u ([verdict](LEDGER/verdicts/V-2026-12-12-scaling-thesis-arm10-t37u.md)): still **indeterminate** — definition gap (narrowed) + data gap; GGW v1 now a centralized instance; Montreal Protocol still needs a rule. Not developed.

### ARM-2026-12-12-11 — Incremental predictive value over established frameworks

- **Premise / arm.** Run the test the 30 October record names: does HKL predict or explain outcomes better than extinction debt, resilience / viability theory, conservation reliance, and the other prior art in the foundations audit, on a pre-registered case?
- **Expected information value.** Highest; it is the test of whether HKL adds beyond restating.
- **Cost.** High.
- **Risk to Layer 0.** None; it tests Layer 1 applications.
- **Decision (2026-12-12):** `wait`.

### ARM-2026-12-12-12 — The word “entropy” in OIE

- **Premise / arm.** Resolve the tension between the label “Observer-Induced Entropy” and the rule restricting entropy notation to thermodynamic entropy (keep with a note, or relabel).
- **Cost.** Low; terminology decision.
- **Risk to Layer 0.** None; Layer 1 naming, Jordan only.
- **Decision (2026-12-12):** `wait` — Jordan decision.

### ARM-2026-12-12-13 — Resolution match between cause and correction (candidate, from Jordan's t39u)

- **Premise / arm.** Candidate rule: the resolution of a correction should match the resolution of the cause. A centralized correction can work against one homogeneous, centrally produced cause (CFCs); it fails or flattens locality when the burden is spread across heterogeneous local conditions (Sahel cash crops, GGW v1). If adopted, this would classify the Montreal Protocol for the scaling thesis.
- **Current evidence.** Fits the four named cases, which it was built from. Weakened by smallpox eradication and by plastic-bag and ivory bans. Largely restates Ashby requisite variety and institutional fit.
- **Open question for Jordan.** Does “one single approach was implemented regardless of locality” describe the cause (the technology) or the solution? And is “centralized” about who administers or about uniformity?
- **Cost.** Moderate; needs a pre-declared classification of new cases.
- **Risk to Layer 0.** None; Layer 1 classification.
- **Jordan (t40u, 12 December 2026):** “That's just requisite variety and good regulation... For the ozone.” Recorded: Jordan identifies the ozone case as requisite variety / good regulation, prior art (Ashby; Conant–Ashby), not a new HKL rule. ARM-13 is **not** marked adopted. Smallpox: “Who smallpox FITS my approach with SAHEL. a single governing agency cannot simply declare this will be done and it is executed. At least not without allowing agents to adapt to local micro structures to carry it out.” Jordan links this to Lyapunov basins; not defined here. Full t40u text in ARM-10 and GLOSSARY §F4.
- **Decision (2026-12-12):** `wait` — Jordan decision.

### ARM-2026-12-12-14 — Criterion for when PAE becomes OIE (candidate, from Jordan's t48u)

- **Premise / arm.** Candidate rule: an intervention counts as PAE when it is homomorphic (structure-preserving) to the local problem, and becomes OIE when it re-writes local conditions. If adopted, this would need an independent, pre-declared test of “fit” and of “re-writing,” so that cases such as tilled monocropping, swales, tree planting and zaï pits are classified before outcomes.
- **Current evidence.** As stated it is analytic: no measure of “re-writing local conditions” is given, and read literally it also classes swales and trees as OIE. It differs from the Registry (OIE = burden generated, transferred, concealed or amplified; PAE and OIE are separate categories). TCI v7 §15.1 states one necessary test of homomorphic adequacy (states represented identically must admit a common safe action) and says it cannot prove a full homomorphism; that test is TCI's, not Jordan's.
- **Overlap.** ARM-13 (resolution match between cause and correction) is close; ARM-12 concerns only the word “entropy”; ARM-10 is the scaling thesis. ARM-14 is about classifying an intervention, not about scale.
- **Expected information value.** Moderate to high; it would turn an ostensive contrast into a testable one.
- **Cost.** Moderate; needs a pre-declared classification of several cases and a stated fit test.
- **Risk to Layer 0.** None; Layer 1 classification. Layer 0 is not edited.
- **Falsifiability.** Dropped if the rule classes tilled monocropping and swale-digging alike, or if two independent raters, using only the pre-declared test, disagree on the named cases.
- **Jordan (t48u, 12 December 2026):** “Pae to be pae would be homomorphic in applied varieties relative to the local 'problem' or predictive measure. Pae becomes OIE when we are re-writing local conditions (this is tilled Monocropping for example)” Recorded as his definition; **not** adopted.
- **Jordan (t49u, 12 December 2026), verbatim:** “Good catch but why are you inferring there and not on my definitions? I assume quality control so you can extrapolate after these are settled. IF we have rewritten local conditions and catchments help correct it. If an area is undergoing desertification naturally or otherwise and we stop heavy erosion by planting trees and install catchments etc. we are applying alteration that is beneficial because it can reverse degredation. Should we stop all deserts!? Nah. but should we attempt to correct degredation that increases local resilience and variety? Yes..we as a species of Sapiens are not net positive for bio diversity.” Recorded in [GLOSSARY §F9](GLOSSARY.md). Not adopted. Reading, as far as his words go: the discriminator is whether the alteration reverses degradation and increases local resilience and variety, not whether it alters local conditions. Scope limit: not stopping all deserts. Still no measure, baseline or timescale.
- **Jordan (t50u, 12 December 2026), verbatim:** “1) historical land records, prior status, or what we have utilized the land for. And what have WE cost it? 2) well let's see. How can we measure success of a goal such as the great green wall if we do not focus on an objective. If we simply wanted a massive wall of trees (or the green band in the us) then FMNR is working far better than natos plant trees attempts. 3) this is variety and good regulation. We must comprehend what is causing the drop in diversity. And is this a natural phenomenal delay or a side effect. This is why we are cognitive agents. 4) depends on the timescale of the system affected. This is the temporal decoupling work. High volume deep water pumps extract massive volume that takes geological ages to replenish but then land subsidence reduces the overall buffer capacity” [sic: “natos” left as written; likely “nations'”, an uncertain reading.] Recorded in [GLOSSARY §F10](GLOSSARY.md). Not adopted. Baseline, objective, cause diagnosis and timescale are answered as far as his words go; no measure is supplied by an agent. Rulings: [t50u verdict](LEDGER/verdicts/V-2026-12-12-measures-timescale-t50u.md).
- **Jordan (t57u, 30 December 2026), verbatim:** “Since I use variety of cybernetics via Ashbys requisite variety use that terminology. Homomorphic is best exampled in FMNR. It's the appropriate response for the appropriate circumstance” [“Ashbys” = Ashby's.] Recorded in [GLOSSARY §F11](GLOSSARY.md): variety is Ashby's cybernetic term; FMNR is the exemplar of homomorphic. **Agent proposal for Jordan's confirmation (t57u), not Jordan's words:** “Corrective alteration increases the variety of local regulatory responses (buffers, adaptive options), which keeps the essential variables within limits.” Status **`wait`**. Biodiversity needs an explicit mapping if used as a proxy. See [t57u ATTACK](PROPOSALS/2026-12-30-ashby-variety-t57u/ATTACK.md).
- **Jordan (t58u, 30 December 2026), verbatim:** “Biodiversity is a locally dependent term. I don't view things via the macro lense in the work. Which can be done with a micro to macro translation. You are not applying inference for a specific reason, assumption is that because you want the work answered as intended before you go free wheeling. Homomorphic as meant in math. Here means the circumstances requiring correction dictate the response applied.” [“lense” = lens.] Recorded in [GLOSSARY §F12](GLOSSARY.md). Micro-to-macro translation: `needs-definition`. Which structure of the circumstances must be preserved in the response: **ANSWERED (t59u):** the relationship between the problem and the local circumstances determines the response. ([GLOSSARY §F13](GLOSSARY.md)). The proposed response-variety wording is still unconfirmed by Jordan. See [ATTACK](PROPOSALS/2026-12-30-ashby-variety-t57u/ATTACK.md).
- **Decision (2026-12-12):** `wait` — Jordan decision. Unchanged after t57u and t58u (2026-12-30).

## What this file does not do

- It does not change Layer 0 or rewrite v0.3.1.
- It does not invent a numeric reward, prior, or exploration rate.
- It does not develop any arm in the opening cycle or in Launch Pad Session 1.
- It does not treat “wait” as a hidden go-ahead to score Bite 5, choose weights, construct \(V\), or invent a mixed surface-water symbol.
- **t44u / t45u note (12 December 2026):** Jordan's general definition of local (smallest applicable buffer; smallest affected unit of the problem/solution pair) and his closing of “homomorphic” as a structure-preserving map bear on this candidate. They are not adopted as a rule. See [GLOSSARY §F5](GLOSSARY.md) and ARM-10.

