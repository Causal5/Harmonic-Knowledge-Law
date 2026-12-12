# Foundations audit — attack (step B)

**TL;DR.** The hardest finding is about *why* the core cannot break. The Layer 0 axiom is protected mainly by its wording: “reality” and “structural integrity” are not defined, and CI-C₁ classifies every violation as local in advance, so no observation could count against it. One physical reading does give it real backing — a local event can only affect its own future light cone, and in an accelerating universe some regions can never be reached — but that reading is not written into the corpus. The axiom file's own supporting premises (an entropy-rate formula for OIE, and “cognitive agents deviate from least action”) contradict the current Release rules and are best treated as retired. Most of Layer 1 is correct, carefully hedged accounting that restates established work — viability theory, resilience, strong sustainability, first-passage time, offsets, conservation reliance, polycentric governance — and credits only some of it. The falsifiable content sits in the scaling thesis and the Continuation Filter. Their key terms are undefined, and they face live counter-cases: the Montreal Protocol, and Sandberg–Drexler–Ord's argument that Fermi silence needs no filter.

**Challenges.** [CH-found-definitional-immunity](../../LEDGER/challenges/CH-found-definitional-immunity.md) · [CH-found-prior-art](../../LEDGER/challenges/CH-found-prior-art.md) · [CH-found-internal-tension](../../LEDGER/challenges/CH-found-internal-tension.md)

Attack date: 12 December 2026 (America/New_York). Source: [PREREG](PREREG.md) at A commit `6754b66`. Citation status uses: **abstract** (official or indexed abstract read), **summary** (Semantic Scholar machine summary read), **title** (existence and title only; content not claimed beyond the title), **SEP** (Stanford Encyclopedia of Philosophy entry read).

---

## Layer 0

**F-01 CI-A₀.** *Strongest support.* Under relativistic causality nothing a constituent does propagates outside its future light cone. In a universe with a repulsive cosmological constant, observers have event horizons beyond which regions are permanently unreachable (Gibbons & Hawking 1977, abstract). On that reading no constituent can affect *all* of reality. *Strongest challenge.* Physics allows a local event to change the structure of physical law over a region: vacuum decay, in which a bubble of lower-energy vacuum expands (Coleman & De Luccia 1980, title; Turner & Wilczek 1982, “Is our vacuum metastable?”, title). Standard Model calculations exclude absolute stability of the Higgs potential at 98% C.L. for \(M_h<126\) GeV, which puts our vacuum in the metastable range (Degrassi et al. 2012, abstract). Tegmark & Bostrom 2005 bound, but do not exclude, such catastrophes: exogenous terminal-catastrophe rate below about one per billion years (summary). Whether a light-cone-sized bubble “breaks reality” or is “local” is decided only by definition, which the corpus does not give. *Tautology test.* CI-C₁ already states that “All violations … result in local decoherence, not global collapse.” Any destructive event is therefore pre-classified as local. No observable is named that would count against the axiom. *Prior art.* Causal-structure no-go results in physics: the chronology protection conjecture (Hawking 1992, title) and self-consistency for closed timelike curves (Friedman et al. 1990, title) are earlier, sharper statements that constituents cannot undo causal structure. *Lakatos.* A methodologically irrefutable hard core is a recognized research-programme structure: per the SEP, hard-core theses are “deemed irrefutable—or, at least, refutation-resistant—by methodological fiat” and “by themselves are often devoid of empirical consequences.” The programme is then judged by whether its protective belt is progressive or degenerating.

**F-02 CI-C₁.** Same physics as F-01. “Bounded by the geometry of causality” is the strongest, most physical sentence in Layer 0, and finite signal speed plus horizons support it. The risk is that “local” is undefined, so a region the size of a light cone counts as “local.”

**F-03 Axiom-file premises (not locked).** Premise 5 says “All non-cognitive matter evolves under PLA. Cognitive agents … deviate, creating entropy.” The current Release removed the “universal least-action reference” (HKL §7) and states that PCB “is not automatically … the least-energy path” (Worldline §6). Registry rule 11 says borrowed physics is analogy unless established. AEF §6 restricts entropy notation to thermodynamic entropy. Premise 2's \(E_{OIE}=\alpha(1/M_t)^\beta\) with “\(\beta>1\): Exponential scaling coefficient” (a power law, mislabeled exponential) contradicts Registry §VI (“OIE … not a scalar or automatically thermodynamic entropy”). No physics source was found that supports the claim that cognition violates stationary action. The premises are historical, but the axiom file says they support it.

## Layer 1 core principles

**F-04 PAE.** Coherent; the 16 October record keeps intent, expenditure, and achieved correction separate. *Prior art.* Purposeful behaviour as negative-feedback correction (Rosenblueth, Wiener & Bigelow 1943, title). The Conant–Ashby good-regulator theorem: “any regulator that is maximally both successful and simple must be isomorphic with the system being regulated” (1970, abstract), which is close to PAE's model-adequacy term \(\lambda\). *Definition gap.* “Capable agent” and “elective” are not operational criteria; the Registry says “elective” does not require a free-will conclusion, but gives no test for which systems count.

**F-05 OIE.** Coherent as a process category. *Prior art.* Externality and social cost (Coase 1960, title). *Internal tension.* The label “Observer-Induced *Entropy*” keeps the word entropy for a process the Registry says is not automatically thermodynamic entropy, while AEF §6 restricts entropy notation to thermodynamic entropy. The definition is safe; the name invites the misreading the rules forbid. Attribution (agentic vs exogenous) is the hard empirical part (Registry: “OIE attribution needs evidence beyond observing a rising burden index”).

**F-06 ACR.** Well-defined as a ratio of matched integrals with undefined zero-denominator cases. *Prior art.* Offset accounting and its failure modes. Maron et al. 2012, “Faustian bargains? Restoration realities in the context of biodiversity offset policies” (title), question whether restoration delivers what offset policies promise. Strong vs weak sustainability (Ekins et al. 2003, title) is the established version of HKL's dependency-target rule. HKL already states “Coverage is not ethical legitimacy.” Never computed on a field case: the 30 October record states “No field ACR, \(\eta_{TM}\), or buffer has been computed for the mussel case.”

**F-07 AEF balance.** A valid stock-flow equation. *Tautology risk.* With an exogenous term and passive removal both free, any observed change can be balanced by adjusting an unmeasured term. AEF requires “a measurable stock and a valid source/sink model,” but does not require reporting a closure residual.

**F-08 Viability / drift.** Checked: \(V=1+0.25\sin t\le1.25<2\); \(V=2-t\), \(V_{max}=3-2t\) gives margin \(1-t\); fixed boundary plus \(\dot V\le0\) a.e. gives \(V(t)\le V(0)\le V_{max}\). All correct. *Prior art, substantial.* Aubin's *Viability Theory* (Birkhäuser; 2009 edition located via Crossref). Holling 1973, “Resilience and Stability of Ecological Systems” (title), separates persistence from stability. Walker et al. 2004 (abstract) give resilience components “latitude, resistance, precariousness, and panarchy”; latitude and precariousness correspond closely to HKL's margin \(M_V\). Planetary boundaries' “safe operating space” (Rockström et al. 2009; Steffen et al. 2015, titles) is a boundary-plus-margin framing. None of these is cited in the HKL paper.

**F-09 Hard constraints / target type.** Consistent: the viable region intersects the scalar condition with hard constraints, so the weighted sum cannot buy back a violated constraint. *Prior art.* Composite-indicator compensability (OECD/JRC Handbook 2008, title); critical natural capital and strong sustainability (Ekins et al. 2003, title).

**F-10 Buffer.** Correct first-passage definition with right-censoring. *Prior art.* First-passage processes (Redner 2001, title); estimation from censored observations (Kaplan & Meier 1958, title).

**F-11 Renewal coverage.** *Strongest challenge.* Bredehoeft 2002, “The Water Budget Myth Revisited” (summary): the idea persists that if one can estimate recharge, “one then can determine the size of a sustainable development, and the myth continues.” The established hydrogeology point behind that title is that pumping is supplied by capture (induced recharge and reduced natural discharge), so a coverage of 1 or more can coexist with captured streamflow (burden exported to surface water). HKL calls coverage “a screen, not a viability result” and requires boundary transfers (rule 9), which blunts but does not remove the risk. The screen's text does not mention capture.

**F-12 Corrective dependency.** *Prior art, close.* Conservation-reliant species: “A species is conservation reliant when the threats that it faces cannot be eliminated, but only managed”; 84% of endangered and threatened species with recovery plans (Goble et al. 2012, abstract). Holling & Meffe 1996 (abstract): command-and-control reduces natural variation and causes a loss of resilience, the “pathology of natural resource management.” HKL's addition is the buffer-difference definition and the realized versus attributed balance; the 30 October record credits other ecology concepts but not these two.

## Application-level theses (where falsifiable content lives)

**F-13 Scaling thesis.** *Support and prior art.* Hayek 1945, “The Use of Knowledge in Society” (title; reprint DOI located); Holling & Meffe 1996 (abstract); Ostrom 2010, polycentric governance (title). *Strongest counter-case.* The Montreal Protocol, a centralized international treaty, phased out chlorofluorocarbons, and “healing of the Antarctic ozone layer has now begun” (Solomon et al. 2016, abstract). Whether that is a centralized success or a mixed architecture that kept local execution is exactly what the undefined terms “centralization” and “adequate local resolution” decide. The paper forbids relabeling after the fact, but gives no classification rule beforehand.

**F-14 Continuation Filter.** *Support.* Interdependent networks can fragment completely after “a failure of a very small fraction of nodes” (Buldyrev et al. 2010, abstract), which supports “superlinear fragility under deep coupling.” Frank et al. 2018 (abstract) model civilization–planet feedbacks that drive a planet “into domains that are detrimental to its sustainability”: close prior art. Tainter 1988, *The Collapse of Complex Societies* (title via review DOI). *Strongest challenge.* Sandberg, Drexler & Ord 2018 (arXiv abstract): the Fermi conflict arises from Drake-like equations “which implicitly assume certainty regarding highly uncertain parameters,” so silence needs no filter. *Internal tension.* The body asserts “Entropy is displaced, not absorbed” and “Nature scales by distributed coherence, not by single-point control” as findings, while START_HERE and the scaling paper say centralized and distributed architectures are “hypotheses to compare … not outcomes decided by their labels.” The status notice says the claims are hypotheses, but the body reads as conclusions.

## Formal results

**F-15 Worldline theorem.** Correct and tautological by ordered-pair identity; the paper says so. Prior art: events as state-time pairs on worldlines (Minkowski spacetime). This is a definition, not a finding about the world.

**F-16 Reachability.** Consistent with the standard state-augmentation (Markov) view; the 16 October record already states it.

**F-17 Four Pillars.** *Prior art, close.* Barandiaran, Di Paolo & Rohde 2009 (abstract) give three agency conditions: individuality, interactional asymmetry, normativity. Free-energy principle (Friston 2010, title), with the unfalsifiability debate noted by Colombo & Wright (abstract: the principle “has been called a postulate, an unfalsifiable principle, a natural law, and an imperative”). No discriminating test executed.

**F-18 Constancy.** The self-refutation argument against total relativism is classical. The file itself flags the Gödel placement as optional; Franzén 2005, *Gödel's Theorem: An Incomplete Guide to Its Use and Abuse* (title), is the standard caution against using incompleteness outside formal arithmetic.

**F-19 FRF.** Prior art: Forman curvature for complex networks (Sreejith et al. 2016, title). No result claimed.

**F-20 “HKL cannot break.”** HKL status line: “‘Law’ identifies the research program; an application must establish its own dynamics and evidence.” Layer 1 HKL is a measurement and viability specification with correct mathematics. It cannot break because it makes no empirical prediction by itself. The 30 October record names the real test: “The incremental predictive value of HKL over the established concepts in §7 remains the next substantive test.” That test has not been run.

## Suggested C rulings

| ID | Suggested |
|---|---|
| F-01 | indeterminate — unfalsifiable-as-stated (definition gap) |
| F-02 | holds under a light-cone reading — scope limit (“local” undefined) |
| F-03 | breaks — theory failure of historical premises (already superseded in Release) |
| F-04, F-05 | holds as definitions — definition gap on application terms; OIE name tension |
| F-06 | holds (definition); empirical use indeterminate — data gap |
| F-07 | holds as identity — unfalsifiable-as-stated without closure residual |
| F-08, F-09, F-10 | holds (math correct); restates prior art |
| F-11 | holds as a screen — scope limit (capture) |
| F-12 | holds (definition); prior art credit needed |
| F-13 | indeterminate — definition gap |
| F-14 | indeterminate — data gap (Fermi part unfalsifiable now) |
| F-15 | holds — tautology (by design) |
| F-16 | holds |
| F-17 | indeterminate — data gap |
| F-18 | holds — Gödel placement is analogy |
| F-19 | indeterminate — data gap |
| F-20 | indeterminate — unfalsifiable-as-stated at the core; falsifiable in applications that are untested |

No THEORY_MAB arm was developed in this attack.
