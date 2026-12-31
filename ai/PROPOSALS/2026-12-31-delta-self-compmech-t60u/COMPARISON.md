# Δ-Self and computational mechanics — comparison (t60u)

**TL;DR.** Jordan asked for his Δ-Self work to be examined against computational mechanics (Crutchfield and Shalizi). The two share a core idea: history matters only through what it changes about the future. Computational mechanics makes that precise by grouping histories that give the same distribution over futures (causal states). Δ-Self says history deforms the system's accessible structure, and that equal present observations need not mean equal reachable futures. That is a real and close structural parallel, so the claim is **supported-with-limit**. The limit is large: Δ-Self's named quantity, $\|\Delta\mathrm{Self}\|$, measures deviation from a passive baseline, not stored predictive information, so it does not map to statistical complexity. Δ-Self also adds agency, self-modeling, effort, and a viability boundary, which computational mechanics does not define. Computational mechanics has an equivalence relation, minimality and uniqueness theorems, and measurable quantities that Δ-Self lacks. Jordan should cite computational mechanics for the history-to-future idea. No base-theory change is proposed.

**Status:** comparison for Jordan. Not a verdict on a proposal. Not a Registry amendment. Layer 0, `main`, and `Release/` not edited.

## Jordan's request (t60u, 31 December 2026, America/New_York), verbatim

> An existing mathematical field remarkably close to this
> There is an established discipline called computational mechanics, particularly the work of James Crutchfield and Cosma Shalizi.
>
> Examine this against my work on delta self, please

## 1. Where Δ-Self is defined

All on `main` at `37522fc`. `Release/Delta-Self/README.md` names the Worldline formalization as the “Current parent formalization” and the Extension as the “Current reachability specification”. The concept essays are marked “Earlier conceptual exposition, interpreted under the current Worldline”. Archive copies are obsolete.

| File | Lines | What it says (verbatim excerpts) |
|---|---|---|
| `Release/Delta-Self/delta-self-worldline-formalization.md` | 69–75 | “History and interaction may deform the system's accessible structure.” $\Phi_t:S\rightarrow S_{\Phi}(t)$, “where $S_{\Phi}(t)$ denotes the history-conditioned accessible state structure. This is an ontic constraint structure, not an observer's belief state.” |
| same | 199–211 | Causal ledger $L_n=(c_0,\ldots,c_n)$; “Recurrence does not remove prior ledger entries. This append-only property belongs to the formal historical ledger; it does not imply lossless physical memory.” |
| same | 263–308 | §7 “Δ-Self names the historically accumulated deviation of a realized worldline relative to a declared counterfactual baseline.” §7.3 $\kappa_{\Delta}(t)=\|\ddot\gamma(t)-\ddot\gamma_{PCB}(t)\|$. §7.4 $\|\Delta\mathrm{Self}\|_{[t_0,t_1]}=\int_{t_0}^{t_1}\kappa_{\Delta}(t)\,dt$, “provided the curvature form and its units are well-defined.” “This integral records cumulative reorientation.” |
| same | 325–368 | Operator observations, substrate $G_i(t)$, model $m_i(t)$, simulated distribution $p_i(\gamma\mid m_i(t))$; “realized trajectory $\gamma$ $\ne$ epistemic model $m_i(t)$ $\ne$ simulated distribution”. |
| same | 461–466 | Capable agents can “represent more than one candidate continuation; evaluate anticipated consequences under bounded knowledge; select and realize an action; incur and potentially absorb the resulting thermodynamic and dependency costs.” |
| same | 478, 497 | “It identifies identity with historically realized position and deviation along a causal worldline.” “Δ-Self is the history-dependent identity construct grounded in those distinctions.” |
| `Release/Delta-Self/delta-self-extension.md` | 11–24 | $S_\Phi(t)$ “records the physical constraints and dependencies conditioned by history.” $S_\Phi(t')=\Psi_{t\to t'}(S_\Phi(t),\gamma|_{[t,t']})$. |
| same | 53–56 | “The viability-preserving subset $\mathcal R^{viab}_\Omega(t;h)$ contains only continuations satisfying the declared HKL constraints throughout the horizon.” |
| same | 60–69 | “Equal selected state observations need not imply equal reachable sets when hidden constraints, environment, admissible controls, or dynamics differ.” And: “If the complete state, constraints, laws, permitted input sequences, and horizon are identical, prior history alone cannot be invoked to assign different reachable sets”. |
| same | 91–92 | “A nonzero trajectory distance alone does not distinguish cognition from noise, imposed forcing, or non-cognitive feedback.” |
| `Release/Delta-Self/delta-self-2.md` | 35–39, 83–88 | Persistent reference point that “Tracks recursive state change. Maintains deviation across transitions. Anchors comparison between past and projected states.” “Agency is not metaphysical freedom. It is structured redirection within admissible degrees of freedom.” |
| `Release/Delta-Self/delta-self-2.md` | 153 | “Without persistent anchor, no deviation ledger exists.” |
| `Release/Working/structural-test-for-agency.md` | 19, 65–79 | Agency “persistently deviates from its passive cost baseline through modeled action, includes itself in its internal model, and maintains stability while doing so.” Pillar 2: the system must represent “How its own actions influence transitions between those states”. |
| `Release/Registry/causal-ethics-master-symbol-registry.md` | 53–54 | $S_\Phi(t)$: “History-conditioned ontic constraint structure”. |

**Chats not read.** The prior chats named for this comparison could not be opened from here. The chat-only items “dream/context layer” and a comparison of $\|\Delta\mathrm{Self}\|$ with winding number were not found in `Release/` on `main`. “Dream” does not appear in `Release/`. The chat description of ΔSelf as the history-deformed structure $S_\Phi(t)$ matches the Worldline text (lines 69–75). The chat §7 measure matches Worldline §7.4. Where a chat and `Release/` differ, `Release/` wins; no difference could be checked.

## 2. Computational mechanics, as verified from the sources

| Source | Verified | What was read |
|---|---|---|
| J. P. Crutchfield and K. Young, “Inferring statistical complexity,” *Physical Review Letters* 63(2):105–108 (1989), [10.1103/PhysRevLett.63.105](https://doi.org/10.1103/PhysRevLett.63.105) | Bibliographic record and abstract | Abstract: “We introduce a measure of complexity distinct from and dual to the information theoretic entropies and dimensions. A technique is presented that directly reconstructs minimal equations of motion from the recursive structure of measurement sequences.” Full text not opened. |
| C. R. Shalizi and J. P. Crutchfield, “Computational Mechanics: Pattern and Prediction, Structure and Simplicity,” *Journal of Statistical Physics* 104(3/4):817–879 (2001), [10.1023/A:1010388907793](https://doi.org/10.1023/A:1010388907793) | Full text, arXiv:cond-mat/9907176 | Definition 5: causal states group histories with the same conditional distribution of futures. Theorems 1–4: maximally prescient, sufficient statistics, minimal, unique; ε-machines minimally stochastic. $C_\mu=H[\mathcal S]$. Definition 13: excess entropy $E=I[\overrightarrow S;\overleftarrow S]$. Theorem 5: $E\le C_\mu$. |
| N. Barnett and J. P. Crutchfield, “Computational Mechanics of Input–Output Processes: Structured Transformations and the ε-Transducer,” *Journal of Statistical Physics* 161(2):404–451 (2015), [10.1007/s10955-015-1327-5](https://doi.org/10.1007/s10955-015-1327-5) | Full text, arXiv:1412.2690 | Extends causal states to channels: predict future output given past inputs and outputs and future input. Definition 8: the ε-transducer. The introduction mentions “perception-action cycles in which an agent decides its future behavior based on its interpretation of its environment's state”. |
| C. R. Shalizi, *Causal Architecture, Complexity and Self-Organization in Time Series and Cellular Automata*, Ph.D. thesis, University of Wisconsin–Madison (2001) | Catalogue and abstract only | Abstract: proves “the optimality and uniqueness of the e-machine's representation”; statistical complexity is “the amount of information needed to specify the state of the E-machine”; “Self-organization is a self-generated increase in statistical complexity.” Full text not opened. |
| W. Bialek, I. Nemenman and N. Tishby, “Predictability, Complexity, and Learning,” *Neural Computation* 13(11) (2001), [10.1162/089976601753195969](https://doi.org/10.1162/089976601753195969) | Bibliographic record only | Predictive information. Shalizi and Crutchfield 2001 list “predictive information” among the names of excess entropy. |

Key statements from Shalizi and Crutchfield 2001, verbatim from the arXiv text:

- Causal states: “two histories are equivalent if and only if they have the same conditional distribution of futures”.
- Theorem 2: “no rival pattern, which is as good at predicting the observations as the causal states, is any simpler … than the causal states.”
- Theorem 3: any equally simple prescient rival is related to the causal states by an invertible function, almost always.
- Excess entropy “measures the amount of apparent information stored in the observed behavior about the past.” It “is not, in general, the amount of memory that the process stores internally”.

## 3. Mapping

| Δ-Self concept (verbatim + location) | Closest computational-mechanics construct | Match | Where they diverge | Link |
|---|---|---|---|---|
| “$S_{\Phi}(t)$ denotes the history-conditioned accessible state structure. This is an ontic constraint structure, not an observer's belief state.” (Worldline 69–75) | Causal states: histories grouped by the conditional distribution of futures (Shalizi & Crutchfield 2001, Def. 5) | **partial** | Same organizing idea: two histories matter as different only if they change what can follow. Causal states are an observer-inferred partition of observed histories, defined by predictive equivalence. $S_\Phi(t)$ is declared ontic, includes constraints and dependencies, and is not defined by an equivalence relation. The Extension (60–69) adds that history matters only as carried in state, constraints, or dynamics. | [Worldline](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/main/Release/Delta-Self/delta-self-worldline-formalization.md) |
| “Equal selected state observations need not imply equal reachable sets when hidden constraints … differ.” (Extension 60–63) | Hidden causal states: the observed symbol need not reveal the causal state | **analogous** | Δ-Self speaks of reachable continuations and constraints; CM speaks of predictive distributions. No formal link is stated in either. | [Extension](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/main/Release/Delta-Self/delta-self-extension.md) |
| “Δ-Self names the historically accumulated deviation of a realized worldline relative to a declared counterfactual baseline.” (Worldline 263–265) | No CM construct measures deviation from a counterfactual baseline. Causal states summarize a process's own statistics. | **none** | Δ-Self here is a difference between a realized path and a declared passive path. CM does not introduce a counterfactual baseline. | Worldline §7 |
| $\|\Delta\mathrm{Self}\|_{[t_0,t_1]}=\int \kappa_\Delta\,dt$, “cumulative reorientation” (Worldline 309–321) | Statistical complexity $C_\mu=H[\mathcal S]$, or excess entropy $E$ | **none** as a quantity | $\|\Delta\mathrm{Self}\|$ integrates the norm of an acceleration difference against a baseline. It is geometric, depends on the representation, and is not in bits. $C_\mu$ and $E$ are information quantities in bits. A large deviation from baseline need not mean much stored predictive information, and the reverse. | Worldline §7.3–7.4 |
| Causal ledger $L_n$, append-only (Worldline 199–211) | The semi-infinite past $\overleftarrow S$ | **analogous** | Both record history. CM then compresses the past into causal states; Δ-Self keeps the ledger as the record of realized coordinates and says the ledger does not imply lossless physical memory. | Worldline §4.2 |
| Realized trajectory $\ne$ epistemic model $m_i(t)$ $\ne$ simulated distribution (Worldline 41, 362–368) | Process versus its presentation (the ε-machine is a model of the process) | **partial** | CM separates the process from models of it and proves which model is minimal. Δ-Self separates ontic state, operator model, and simulation, and does not claim a minimal model. | Worldline §8 |
| “includes itself in its internal model”; represent “How its own actions influence transitions” (agency test 19, 65–79) | ε-transducer: output conditioned on input and joint history (Barnett & Crutchfield 2015) | **partial** | The transducer models an input–output mapping, including perception–action cycles as an example. It does not require the system to model itself, and it does not define agency. | [agency test](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/main/Release/Working/structural-test-for-agency.md) |
| “The viability-preserving subset $\mathcal R^{viab}_\Omega(t;h)$” (Extension 53–54) | None | **none** | CM has no viability boundary or burden. | Extension §2 |
| Agents “incur and potentially absorb the resulting thermodynamic and dependency costs” (Worldline 466) | None as effort. $C_\mu$ is a memory cost in bits, not corrective effort. | **none** | Effort and cost accounting belong to AEF/PAE, not to CM. | Worldline §11 |
| Homomorphic: “The relationship determines the response.” (Glossary §F13); “a structure preserving map” (§F5); FMNR exemplar (§F11) | ε-machine as the minimal optimal predictor; Conant–Ashby: a good regulator is a model of the system | **analogous** | Both say an adequate response or model must track the relevant structure. CM proves minimality for prediction of a stationary process. Jordan's homomorphic definitions concern matching a corrective response to local circumstances, including prior practice. They do not state a minimality theorem. | [GLOSSARY](../../GLOSSARY.md) |

## 4. What each has that the other lacks

**Computational mechanics has, and Δ-Self does not state:**

- The causal-state equivalence relation: histories are equivalent exactly when they have the same conditional distribution of futures.
- Optimality, minimality, and uniqueness theorems for that representation (Shalizi & Crutchfield 2001, Theorems 1–4), and determinism (unifilarity) of the ε-machine.
- Measurable quantities: statistical complexity $C_\mu$, excess entropy $E$, entropy rate $h_\mu$, with $E\le C_\mu$.
- An input–output extension, the ε-transducer.

**Δ-Self has, and computational mechanics does not define:**

- Agency as selected action and self-directed deviation, and recursive self-reference (the system includes itself in its model).
- A declared passive baseline and deviation from it.
- A viability boundary and viability-preserving reachability.
- The split between ontic structure and the operator's model and simulation.
- Effort and thermodynamic or dependency cost.
- Geometric deviation measures, including the curvature proxy. The Worldline notes that this proxy “is not generally coordinate-invariant geometric curvature”.

## 5. Rulings

| Claim | Ruling | Reason |
|---|---|---|
| “Computational mechanics is remarkably close to Δ-Self.” | **supported-with-limit** | Close on the history-to-future idea: $S_\Phi(t)$ and the Extension's reachability point match the causal-state principle that history matters through its consequences for what follows. Limited because the named Δ-Self measure is a baseline deviation, the definitions differ in ontic versus inferred status, and Δ-Self's agency, viability, and cost content is outside CM. |
| Δ-Self as history-deformed structure corresponds to causal states. | **partial** | The correspondence is structural, not identical. Causal states are equivalence classes under predictive equivalence of futures. $S_\Phi(t)$ is an ontic constraint structure with no stated equivalence relation. |
| $\|\Delta\mathrm{Self}\|$ maps to statistical complexity. | **unsupported** | It is an integrated acceleration difference from a baseline, not the entropy of causal states or mutual information between past and future. No mapping to $C_\mu$ or $E$ is stated in `Release/`. |
| HKL homomorphic definitions line up with the ε-machine as minimal optimal model. | **partial** | Both require the response or model to fit the relevant structure (Conant–Ashby is already cited in the archived Sahel text). The ε-machine's minimality and uniqueness are theorems about prediction; Jordan's definitions do not state those properties. |

**Novelty risk.**

- **Cite computational mechanics** for: history grouped by its consequences for the future; the idea that hidden state can make equal observations have different futures; minimal predictive models. These are established CM results.
- **Distinct in Δ-Self:** identity as historically realized position; deviation from a declared passive baseline; agency and self-modeling; viability; effort and cost; the ontic/operator split.
- **Holds only by definition:** the coordinate theorem (“State recurrence does not imply coordinate recurrence”) follows from ordered-pair identity, as the Worldline itself notes. Calling $S_\Phi(t)$ ontic rather than a belief state is a definitional distinction. Neither is an empirical finding.

**Common-sense reading used.** “Remarkably close” is read as a claim of close structural kinship, not identity of definitions. No further question is needed to compare them. One point is left for Jordan only if he means it differently: whether he wants $\|\Delta\mathrm{Self}\|$ treated as a candidate information measure. Nothing in `Release/` says so.

## 6. What this file does not do

- It does not change Δ-Self, the Registry, or Layer 0.
- It does not propose a base-theory arm. If Jordan wants computational mechanics cited as prior art, that is a citation decision for him.
- It does not treat the unavailable chat transcripts as sources.

## Addendum (t61u, 31 December 2026)

- **Jordan (t61u), verbatim:** “I find it wonderful when preexisting fields are close. I believe this helps me out. Particularly because I am extending their knowledge set. And I truly had never heard of their work prior to my formulation of the delta self. Which is to put it simply. A thermodynamically constrained and geometrically governed answer to what is self. Ultimately it is a delta coordinate in a causal structure”
- **His statement:** Δ-Self was formulated independently, before he knew of Crutchfield and Shalizi: “I truly had never heard of their work prior to my formulation of the delta self.” Recorded as his statement. This comparison does not test priority or independence.
- **His view of the closeness:** “I find it wonderful when preexisting fields are close. I believe this helps me out. Particularly because I am extending their knowledge set.”
- **His one-line definition:** “A thermodynamically constrained and geometrically governed answer to what is self. Ultimately it is a delta coordinate in a causal structure”. Recorded in [GLOSSARY §F14](../../GLOSSARY.md).
- **Literal-reading note:** “thermodynamically constrained” is stated in `Release/Delta-Self/delta-self-2.md` lines 59, 66 and 85. The current Worldline mentions thermodynamic and dependency costs (line 466) but gives no equation for the constraint. The historical consolidated v2.1 (§9–10) states $E_{PAE} \ge E_{OIE}$ and the Landauer limit, and does not replace the Worldline. “Geometrically governed”: Worldline line 307 says the curvature proxy “is not generally coordinate-invariant geometric curvature.”
- **Effect on the t60u ruling:** none. Independent formulation does not change the mapping. The closeness remains **supported-with-limit**, and computational mechanics remains prior art to cite for the shared history-to-future idea.
