# Smallest unit, pre-declaration rule, and monocropping — attack after Jordan's t46u (step B)

**TL;DR.** Jordan says the smallest unit is scored by the problem (the disruption), not the outcome. That closes the circularity flagged in t44u, because the unit no longer has to be read off the result. The candidate rule (disruption → footprint → smallest unit whose dependency it breaks) returns Jordan's units for the **Sahel (parcels)** and the **mussels (a species plus its host dependency)** only when the disruption is named first. Where several disruptions overlap (Sahel drought plus policy; on the Upper Mississippi dams, harvest, carp, and habitat change), each disruption has its own footprint and its own unit, so the rule needs a step that says which disruption, or which combination, is meant. **Indeterminate — definition gap.** Monocropping: the flattening of micro ecology is supported with limits; “not sustainable without significant external inputs” is **supported-with-limit**; “not sustainable at all” **breaks** on the long record of Broadbalk, where continuous wheat yields were kept up with fertilizer, lime, herbicides, fungicides, and new cultivars. “External inputs” is not defined. Layer 0 was not edited.

**Pre-registration:** `PREREG.md` in this folder, commit `b7194cc`.

## 1. The candidate pre-declaration rule (agent formalization, not adopted)

**R-unit.** (1) Name the disruption (the OIE). (2) Delimit its footprint: where it acts and which dependencies it reaches. (3) Take the smallest unit whose dependency the disruption breaks. Record (1)–(3) before outcomes are inspected.

Jordan's words (t46u): “The smallest unit is scored by the problem. Pae tends to respond to OIE. Our Disruptions.” The rule follows that order. It is a candidate only.

## 2. Applying the rule to the three cases

### 2.1 Sahel — parcels

- **Disruptions in the Release text.** The archived narrative: “French colonial administration and successor states imposed groundnut and cotton monoculture across the Sahel, replaced rotational transhumance with cadastral land tenure, and fixed pastoralist boundaries. The 1968–1974 drought converted accumulated brittleness into mass famine and accelerated desertification” (`Release/archive/sahel_worked_example.md` lines 54). The current example lists “Restrictions on mobility and diverse land use” and “Centrally specified restoration” among failures, and FMNR as local (`Release/Examples/sahel_worked_example.md` lines 50–52). The current example also says the earlier narrative's dates, scale estimates, and causal attribution “require source-level verification.”
- **Rule applied.** Disruption = the imposition (policy) that restricted local options. Footprint = the land parcels local farmers manage (Jordan t35u: “those micro cells are the land parcels that local farmers manage”; t44u: FMNR on smaller parcels). Smallest unit whose dependency is broken = the parcel, because the local response (FMNR) lands there.
- **Result.** Returns Jordan's unit, **parcels**. But it does so by using his earlier identification of parcels; the Release text does not itself name a parcel as the unit broken by the policy.

### 2.2 Mussels — a species plus a host dependency

- **Release text.** The 1913 Keokuk dam “obstructed upstream migration of skipjack herring in the Upper Mississippi. Skipjack herring are suitable hosts for ebonyshell and elephant-ear mussels” (`Release/Examples/ohio-mississippi-mussels/ohio-mississippi-mussels-worked-example.md` line 42). Also: “If that host-fish link is broken, long-lived adults can remain visible for decades while new recruitment is greatly reduced” (line 40).
- **Rule applied.** Disruption = the dam. Footprint = the river reach above the dam where skipjack can no longer pass. Smallest unit whose dependency is broken = ebonyshell (and elephant-ear) plus its skipjack host dependency. Not the whole river, and not a square of area.
- **Result.** Returns Jordan's unit, **a specific species in a specific ecosystem dependency**. This is the clearest case: the unit is relational, not spatial.

### 2.3 Monocropping — field / soil-biota unit?

- Jordan did not name a unit for monocropping, so the rule's own output is recorded.
- **Rule applied.** Disruption = industrial monocropping (Jordan's “flattening macro approach”). Footprint = the fields under it. Smallest unit whose dependency is broken = the field, and within it the soil biota and their functions. Evidence that the micro unit is affected: see §4.
- **Result.** The rule gives a **field / soil-biota unit** as its own output. It is consistent with the claim's wording (“micro ecological models”), but Jordan has not confirmed it. Question for him.

### 2.4 Where the footprint stays ambiguous

1. **Sahel: policy plus drought.** The archive ties the imposition to the drought: drought “converted accumulated brittleness.” The policy footprint is the parcels and tenure units; the drought footprint is regional and climatic. The two have different scales, and the outcome (famine, desertification) is attributed to their combination. If the disruption is “policy,” the unit is parcels. If it is “drought,” the unit is not obviously parcels. The rule needs to say whether the unit follows the human disruption, the climatic one, or the coupling. It cannot be decided by the outcome.
2. **Sahel: cash crops plus cadastral tenure plus fixed pastoral boundaries.** Three policy disruptions with different footprints (field plots; land-tenure units; pastoral routes).
3. **UMR: dams, harvest, black carp, habitat change.** The mussel example lists harvest, dams, and species introductions as OIE, and says “dam impacts, pollution, drought, pathogens, and introductions differ by location. The causes of many enigmatic mussel declines remain unresolved” (line 139). It also says the sources “do not document host obstruction, dreissenid fouling, and black carp predation acting on the same native population at the same time” (line 84). Each disruption has its own footprint: the dam acts on a reach and on host passage; harvest acts on beds; carp act where they are present and on juveniles; land use and sedimentation act across the watershed. So the “smallest unit” differs by disruption, and a combined footprint is not documented.
4. **Monocropping: field, farm, region.** The disruption is applied at field scale but its economic and market drivers act at larger scale, and soil biota vary within a field. The footprint can be drawn at more than one level.

**Ruling on R-unit: indeterminate — definition gap.** The rule returns Jordan's units for the Sahel and the mussels once the disruption is named, which removes the outcome-based circularity. It does not say how to choose among overlapping disruptions, and it needs a rule for a combined footprint. Question for Jordan: when disruptions overlap, does the unit follow the disruption the PAE is meant to absorb, the largest footprint, or each disruption separately?

**Order matters (bias check in both directions).** The rule's strength is that it starts from the disruption, not the outcome. Its weakness is that identifying the disruption can itself be shaped by what one expects to find. Pre-registration of the disruption list, with sources, before outcomes are inspected is the protection.

## 3. Prior art for scale and unit (verified)

| Source | What it says | Relation |
|---|---|---|
| **Levin 1992**, “The Problem of Pattern and Scale in Ecology: The Robert H. MacArthur Award Lecture,” *Ecology* 73(6):1943–1967, [10.2307/1941447](https://doi.org/10.2307/1941447) | Abstract: “there is no single natural scale at which ecological phenomena should be studied”; “The observer imposes a perceptual bias, a filter through which the system is viewed”; “the patterns that are unique to any range of scales will have unique causes and biological consequences.” | Prior art for the claim that scale is not free: the scale of observation shapes what is seen. It also warns that **no single natural scale** exists, so “the smallest unit” must be justified by the problem, which is what Jordan's “scored by the problem” does. |
| **Cash et al. 2006**, “Scale and Cross-Scale Dynamics: Governance and Information in a Multilevel World,” *Ecology and Society* 11(2):8, [10.5751/es-01759-110208](https://doi.org/10.5751/es-01759-110208) | Defines “scale challenges” of “ignorance,” “mismatch,” and “plurality.” Mismatch: “a problem of fit involving human institutions that do not map coherently on to the biogeophysical scale of the resource, either in space or time”; also knowledge-versus-action mismatch. | Prior art for “the unit is set by the problem”: the mismatch concept is exactly a mismatch between the scale of action and the scale of the problem. Credit Cash et al.; the scale-mismatch idea is theirs and Folke et al.'s (problem of fit, already credited in the t40u audit). |

Neither source says the unit is the *smallest* one. That is Jordan's addition, and it is not tested here.

## 4. Monocropping claim (new row)

Claim (Jordan's): “Industrial Monocropping is a flattening macro approach which destroys micro ecological models to create a managed macro scale that is not naturally occurring nor sustainable without significant external inputs.”

### 4.1 Evidence from `ai/CLAIMS_SOIL.md` (first)

| Row | Bearing |
|---|---|
| SOIL-01 Montgomery 2007 | Conventionally plowed fields erode far faster than soil forms (median 1.537 mm/yr vs 0.017 mm/yr soil production); conservation agriculture median 0.082 mm/yr. Supports a limit on sustainability of plow-based cropping; does not isolate monoculture from plowing. |
| SOIL-02 Thaler et al. 2021 | 35 ± 11% of cultivated Corn Belt area lost its A-horizon; 6 ± 2% yield reduction. Supports soil loss under intensive cultivation; one region. |
| SOIL-03 Sanderman et al. 2017 | Global soil-carbon debt of 133 Pg C, but “some major agricultural zones showed small losses or net gains.” Direction mixed. |
| SOIL-05 Oldfield et al. 2019 | Yields rise with SOC up to about 2%; N fertilizer is co-varying, not a complete substitute. Limits a claim that inputs fully replace soil condition. |
| SOIL-06 Broadbalk | Yields “it is possible to maintain or increase yield with manure or fertilizers alone or a combination of both”; plough-layer SOM much higher with FYM. Yield sustained with inputs; soil condition differs. |
| SOIL-07 Powlson et al. 2014 | No-till carbon gains are mostly redistribution by depth. Limits “no-till rebuilds SOM.” |
| SOIL-08/09 Poeplau & Don; Poulton et al. 2018 | Organic additions raise SOC, toward an equilibrium, reversible if stopped. |

### 4.2 Newer published work (abstracts read)

- **Beaumelle et al. 2023**, “Pesticide effects on soil fauna communities—A meta-analysis,” *Journal of Applied Ecology* 60:1239–1253, [10.1111/1365-2664.14437](https://doi.org/10.1111/1365-2664.14437): pesticides “decreased the abundance and diversity of soil fauna communities across studies (…Hedge's g… = −0.30 +/− 0.16)”; strongest for multiple, broad-spectrum, and insecticides, even at recommended rates. Supports M1 for the pesticide part of intensive cropping. Funders not retrieved.
- **Phillips et al. 2024**, “Global changes and their environmental stressors have a significant impact on soil biodiversity—A meta-analysis,” *iScience* 27:110540, [10.1016/j.isci.2024.110540](https://doi.org/10.1016/j.isci.2024.110540): “Land-use intensification resulted in large reductions in soil fauna communities, especially for the larger-bodied groups”; organic-based nutrient enrichment “often resulted in positive responses.” Supports M1, with a direction caveat: not every input reduces soil fauna. Funders not retrieved.
- **Tamburini et al. 2020**, “Agricultural diversification promotes multiple ecosystem services without compromising yield,” *Science Advances* 6, [10.1126/sciadv.aba1715](https://doi.org/10.1126/sciadv.aba1715): diversification “enhances biodiversity, pollination, pest control, nutrient cycling, soil fertility, and water regulation without compromising crop yields”; “context dependency of outcomes.” Supports the contrast (diversified systems keep more services), but says nothing directly about inputs needed by monocultures. Funders not retrieved.
- **Broadbalk review**, Poulton, Johnston & Glendining 2024, “The Broadbalk Wheat Experiment, Rothamsted, UK: Crop yields and soil changes during the last 50 years,” *Advances in Agronomy*, [10.1016/bs.agron.2023.11.003](https://doi.org/10.1016/bs.agron.2023.11.003) (full text read in part): Broadbalk began in 1843; herbicides used since 1957 and on the whole experiment except one section since 1964; summer fungicides since 1979; higher N rates up to 288 kg N ha⁻¹; regular liming to maintain soil pH (by the 1940s soil pH on some treatments, particularly those receiving higher rates of N as ammonium sulfate, had declined). Continuous wheat yields “tended to increase at N rates up to 240 or 288 kg N ha⁻¹,” and first wheat after a two-year break yielded more than 3 t ha⁻¹ more than continuous wheat, “mainly because of decreased incidence of soil-borne pests and diseases.” Rothamsted Research is a publicly funded UK institute; the review notes the Lawes Agricultural Trust.

### 4.3 Both directions

- **For the claim.** Soil erosion and A-horizon loss (SOIL-01, SOIL-02); soil-fauna reductions from pesticides and land-use intensification (Beaumelle; Phillips); diversification benefits without yield loss (Tamburini); continuous wheat on Broadbalk yields less than rotated wheat because of soil-borne pests and diseases, and is kept up with higher N.
- **Against the strong reading.** Broadbalk has grown wheat continuously since 1843 and yields have been maintained and increased over more than 170 years, with inputs: fertilizer, lime, herbicides, fungicides, new cultivars, and earlier hand-weeding and fallowing. So the system is sustained *with* significant external inputs, which supports M3, not M4. Yields are not the same as ecological condition: SOIL-06 shows SOM much higher with FYM, and Thaler's yield reduction shows yield is not fully insulated from soil loss.
- **Direction caveat.** “Industrial monocropping” bundles monoculture with tillage, pesticides, and fertilizers. The evidence separates these only partly. Monoculture is not the same as plowing, and organic-based nutrient enrichment can help soil fauna (Phillips).

### 4.4 Ruling

| Part | Ruling | Cause / limit |
|---|---|---|
| M1 flattening destroys micro ecological structure | **supported-with-limit** | evidence for soil fauna and soil loss; bundle not separated; not every input harms |
| M2 not naturally occurring | **holds** as a description | definitional/descriptive; a managed monoculture is not a naturally occurring state |
| M3 not sustainable without significant external inputs | **supported-with-limit** | Broadbalk sustains yields with fertilizer, lime, herbicides, fungicides; “significant” not defined |
| M4 not sustainable at all | **breaks** | Broadbalk sustained continuous wheat yields over more than 170 years with inputs |

Overall: **supported-with-limit** for “not sustainable without significant external inputs,” and **not** for “not sustainable at all.” “Significant external inputs” needs a definition before the claim can be tested quantitatively.

## 5. The gravity sentence

“No cognitive agent can create from within the rules something that breaks intrinsic laws. There's no bomb that suddenly shuts off gravity as a natural feature.” This restates the axiom. It is **consistent with the analytic reading**: a bomb changes states and arrangements within the laws, and gravity is a feature of the laws, so the sentence holds by the same definitions. It does **not** show that Jordan accepts the axiom as analytic. Recorded as pending his explicit yes (question 4 of the t44u verdict stays open). One caution: a physical effect can look like “switching off” a force locally (for example free fall), and that is still within the laws; the example works because “shuts off gravity as a natural feature” means changing the law, not masking an effect.

## 6. F-13

Not changed. The definition gap on the smallest unit is narrowed by Jordan's answer, but no pre-declared comparison on cases chosen before outcomes exists. **indeterminate — data gap** (definition gap narrowed).

## Limits

- Newer papers were read at abstract level; funders for them were not retrieved.
- The Broadbalk review was read in part (input history, yield statements).
- The mussels example's reference list was not re-opened; statements are taken from the Release text.
- The candidate rule is not adopted.
