# Terminology map and erratum (Round 17)

**TL;DR.** This file is a map, not a new glossary of invented meanings. It lines up current official wording in `Release/` as published on `main` (Registry v0.3.2, the 16 and 30 October decision records, and the reconciled HKL and AEF papers) with stale or drifted wording still sitting in working drafts, recovered CorePrinciples files, and earlier cycle notes. Where a draft still talks as if \(dV/dt\le 0\) were required, or treats PAE as a number, or uses *severed* as a qualitative label, this map points at the current source and, for working drafts and `ai/` / CorePrinciples historical files, at the in-place mark or banner added in this cycle. Official Layer 0 and Layer 1 papers are not rewritten. If a term has no definition in those official sources, it is flagged `needs-definition` — nothing is made up to fill the gap.

**Status:** `accepted-with-revisions` (Round 17) as amended in Round 18 for source precedence and in Round 19 (23 November 2026, America/New_York) after `main` moved to `270942c`. Ratification-pending branch note on `ai/evolution`. This is not a registry amendment, not a new official vocabulary, and not a base-theory move. Canonical citations are to `Release/` on `main`. No arm is registered or developed in `ai/THEORY_MAB.md` for this cycle.

**Authority (Round 18 source precedence).**

1. Layer 0 as quoted in `ai/CHARTER.md`, including Jordan’s 23 November 2026 rule: `Release/` as published on `main` is the primary and most up-to-date source; everything else is subject to obsolescence; `Release/` on `main` wins conflicts.
2. Current official wording *inside* that tree: Registry v0.3.2, the 16 and 30 October decision records, and the reconciled papers (`Release/HKL/hkl-lyapunov.md`, `Release/Papers/absorbic-effort-framework.md`, Worldline, Extension). `START_HERE.md` is a root introduction (not under `Release/`); where it restates those distinctions it is cited only as a pointer, not as a higher source.
3. This map, `Release/Working/`, `CorePrinciples/`, `src/`, `ai/` notes, and any `Release/` path that exists only on this branch, or that differs from the same path on `main`. When wording conflicts, (1) then (2) win. A branch edit under `Release/` is not a publication to `main`.

**How this file was built.** Previously logged term issues in `ai/LEDGER/` challenges and verdicts and in `ai/CHANGELOG.md` were listed first. The corpus was then searched for further instances of those patterns and for obvious relatives (PAE-as-number formulas, AU / ethical joule, HKL-AI Score, qualitative *severed*). Each entry cites a canonical source by file and section or line. No definition is written that is not already in those sources.

**What a “fix” is in this cycle.**

| Kind of file | Treatment |
|---|---|
| Layer 0 / official Layer 1 papers and the registry | Not rewritten. This map is the erratum / mapping pointer. |
| Working drafts under `Release/Working/` | Original wording kept; stale presentations marked in place on this branch only (Round 10 marks extended; HKL v2 bannered and marked). The same Working drafts on `main` remain unmarked and already are not override authority. |
| `CorePrinciples/` historical files (not the axiom text) | Original wording kept; a status banner points here. These files are not `Release/` on `main`. |
| Branch-only example/addendum edits (mussel §8 rewrite, Sahel addendum marks, ebonyshell protocol) and experimental `src/_apply_pae` | Not published `Release/` on `main`. Inventoried as unpublished branch work (A8). Not re-edited in Round 18. |

---

## A. Official terms (canonical wording only)

### A1. PAE — Principle of Absorbic Effort

- **Canonical.** Registry v0.3.2 §VI, concept-label row: “elective corrective effort by a capable agent to absorb, prevent, or locally reconcile destabilizing burden. Type: Principle; not a scalar or unit” (`Release/Registry/causal-ethics-master-symbol-registry.md` lines 162–163). Current AEF §2 (lines 22–28): “PAE is a principle and OIE is a process. Neither is a number.” 16 October record: “PAE remains a principle.” (`START_HERE.md` §4 restates this at the repo root; it is not the canonical file.)
- **Drift (do not treat as current).** Typing \(PAE\) as \(\mathbb{R}_{\ge 0}\); writing \(\lambda_{PAE}\cdot PAE\), \(PAE\ge OIE\), \(PAE=E-C_{pae}\), \(ELQ=PAE/\Delta S_{abs}\), or \(PAE<\Delta S_{abs}\); calling PAE a “cognitive mechanism” or energy-budget residual; using “ethical joule” language.
- **Fixes this cycle (old wording preserved, marked).**
  - `Release/Working/absorbic-effort-framework-v2.md` line 27 (already marked Round 10): \(PAE\) typed as \(\mathbb{R}_{\ge 0}\).
  - Same file lines 64–66 (already marked Round 10, with a blanket note for later products): \(\mathcal{F}_{PAE}=\lambda_{PAE}\cdot PAE\).
  - Same file lines 93–99: displayed \(PAE\ge OIE\) newly marked (current AEF §6 / Registry §VI: not a current accounting equation / conceptual shorthand only).
  - Same file lines 119–127: \(PAE=E-C_{pae}\) newly marked (current AEF §6 lists it among expressions that are not current accounting equations).
  - Same file line 144: \(PAE<\Delta S_{abs}\) newly marked. Line 47 marks the displayed \(ELQ=PAE/\Delta S_{abs}\) equation; line 81 marks “the Lyapunov condition (HKL §5, \(dV/dt\le 0\)) is satisfied when.”
- **Not invented here.** No replacement scalar formula for “PAE the number.”

### A2. OIE — Observer-Induced Entropy

- **Canonical.** Registry §VI line 163: “the causal process by which agentic action generates, transfers, or amplifies destabilizing burden across dependencies. Type: Process/category; not a scalar or automatically thermodynamic entropy.” Current AEF §2 lines 25–28. (`START_HERE.md` §4 restates this; not the canonical file.)
- **Drift.** Typing \(OIE\) as \(\mathbb{R}_{\ge 0}\); treating OIE as a field or entropy score; identifying OIE with thermodynamic entropy without a declared physical system; `CorePrinciples/Glossary.md` line 21 (“systemic disruption caused by actions that ignore the Law of ‘We’”).
- **Fixes this cycle.** AEF v2 symbol-table row, line 28, newly marked: OIE is a process, not a number. CorePrinciples glossary / Law of We banners cover the historical definitions.

### A3. Allocation, expenditure, achieved correction, and side burden

- **Canonical.** 16 October record: “Record allocation, expenditure, achieved correction, and side burden separately.” Current AEF §2 lines 37–43; Registry §VI measured-quantity table (lines 176–184): \(\mathcal{Q}^{nom}_{PAE}\) planned allocation; \(E_{PAE}\) / \(\dot E_{PAE}\) expended effort; \(\dot B^{land}_{PAE,k}\) achieved corrective burden-reduction rate; agent-induced side burden belongs in the OIE term (AEF §5). (`START_HERE.md` §4 restates “Measure resources spent separately from correction achieved”; not the canonical file.)
- **Drift.** Treating spent effort as successful correction; subtracting an `effort` argument from an error score (`_apply_pae` before Round 7).
- **Already fixed, not re-edited.** `src/IIF_Evaluator.py` `_apply_pae` (approx. lines 71–87) now records expenditure separately from achieved correction; four-field sheet `ai/NOTES/four-field-effort-recording-sheet-v0.1.md` points at these four records. This map restates the official four-way split; it does not invent informal meanings.

### A4. \(\dot V\le 0\) is not a universal necessary condition

- **Canonical.** 16 October record: “Nonpositive drift is a restricted sufficient scalar check, not a universal necessity or convergence proof.” Current HKL §4 (`Release/HKL/hkl-lyapunov.md` lines 83–84): “\(\dot V\le 0\) is not a universal necessary condition for viability.” §7 (line 139) withdraws necessary-monotonic-drift wording. (`START_HERE.md` §3 restates compatibility of temporary burden growth with remaining margin; not the canonical file.)
- **Drift.** “The Lyapunov condition \(dV/dt\le 0\)” as a required basin condition; “\(dV/dt\le 0\) (HKL §5) is necessary”; requiring \(dV/dt\le 0\) across \(\tau_{buffer}\).
- **Fixes this cycle.**
  - `Release/Working/hkl-lyapunov-v2.md`: new status banner (line 3) and in-place marks at line 100 (“Stability requires $\frac{dV}{dt}\le 0$”) and line 116 (“the Lyapunov condition $\frac{dV}{dt}\le 0$ requires”).
  - Buffer draft: first and second sentences at line 235 already marked in Round 10 (`requires \(dV/dt\le 0\) across \(\tau_{buffer}\)` included). Banner date extended.
  - AEF v2 inheritance sentence (line 19) already marked Round 10; line 81 newly marks “the Lyapunov condition (HKL §5, \(dV/dt\le 0\)) is satisfied when.”

### A5. \(V^*\), \(V_{PCB}\), and \(V_{max}\) are different objects

- **Canonical.** 16 October record and current HKL §3; Registry §V lines 129–131: \(V^*\) is a selected viable reference, not an exit boundary; \(V_{PCB}\) is the passive-counterfactual baseline (no universal identity \(V^*=V_{PCB}\), line 140); \(V_{max}\) is a declared scalar viability boundary.
- **Drift.** Equating a preferred target, a passive baseline, and a failure boundary.
- **Treatment.** Official papers already separate them. This map records the distinction. No Layer 1 rewrite.
- **Fixes this cycle.** `Release/Working/hkl-lyapunov-v2.md` line 154 marks the draft identity $V^*=V|_{\gamma=\gamma_{PCB}}$ as stale against current HKL §3 and the 16 October record.

### A6. ACR is coverage, not ethics or viability

- **Canonical.** Registry §VI lines 211–224 and AEF §4: ACR is matched achieved correction divided by attributed OIE burden. “\(\mathrm{ACR}\ge 1\) records coverage within this accounting model. It does not establish ethical legitimacy, overall viability, complete recovery, or non-externalization.” 16 October: replace current raw ELQ/AU accounting with defined, boundary-matched ACR.
- **Drift.** Inferring ethical legitimacy from \(ELQ=PAE/\Delta S_{abs}\) or from a raw effort/entropy ratio; treating ACR as a complete ethical or viability judgment.
- **Fixes this cycle.** AEF v2 ELQ symbol-table row, line 30, and the displayed equation at line 47, marked in A; §6 ELQ Triangle (lines 169–181) marked in C revisions. Legacy dispositions already in Registry lines 226–230. No new “ethical score” is defined here.

### A7. AU remains reserved and undefined

- **Canonical.** Registry §VI line 231: “\(AU\) — Reserved/undefined; no ‘ethical joule’ is established.” Current AEF §6 line 158: “AU remains reserved and undefined. No physical ‘ethical joule’ is established.” Release on `main` therefore resolves the *status* of AU (reserved/undefined). It does not supply a unit definition.
- **Drift.** “1 AU = 1 J / 1 \(\Delta S_{abs}\)”; “ethical joule analog”; AEF v2 §3.3 presenting a unit definition as current; buffer draft saying AU “currently has” that thermodynamic-analog definition.
- **Fixes this cycle.** AEF v2 symbol-table row line 31 and body lines 107–115 newly marked; buffer draft line 272 newly marked on the “currently has a definition” clause (the AEF §3.3 dead-cite was already present from Round 10).
- **Flag.** `needs-definition` as an official unit. This cycle does not define one.

### A8. The *severed* flag is a computed assignment

- **Canonical.** Registry §VII.1 line 327 (identical on `main`): the independent *severed* flag is “set when \(\eta^{nat}_{TM}=0\) apart from declared episodic events; occurs with *net mining* or *substituted*, never *covered*.” The 30 October record on `main` (`Release/Registry/definition-decisions-2026-10-30.md` line 306) states that no field \(\eta_{TM}\) has been computed for the mussel case. Renewal coverage is a screen, not a viability result (Registry line 330).
- **Published example on `main` (still current official example text).** In `Release/Examples/ohio-mississippi-mussels/ohio-mississippi-mussels-worked-example.md` on `main` at `270942c` (23 November 2026), §8 item 3 (line 152) still says that natural renewal coverage “for ebonyshell above Keokuk after 1913 is effectively zero … so the population carries the registry’s *severed* flag.” That sentence conflicts with the 30 October record (also `Release/` on `main`). The record and Registry §VII.1 control the flag. The example sentence is not a computed assignment and is not treated as one.
- **Item 4 on `main` is now corrected.** Jordan’s commit `270942c` (23 November 2026) rewrote §8 item 4 so citation [38] names Lock and Dam 22 near Saverton, Missouri, not a fish passage being prepared at Keokuk. The branch copy of item 4 now follows that published sentence. The earlier branch wording of item 4 is superseded.
- **Branch-only alignment, not a publication.** On `ai/evolution`, §8 item 3 was rewritten (Round 7) so that the qualitative narrative does not assign the flag, and a protocol file not present on `main` was added. Those item-3 and protocol edits remain unpublished branch work. They do not replace the `main` example.
- **Ordinary language, not the flag.** “If that link is severed” (example line 40 on both branches) describes a life-cycle / host-fish break. That is not the registry flag.
- **Rule of use (existing, not new, from Registry / 30 October on `main`).** Use *severed* as the registry flag only after \(\eta^{nat}_{TM}\) is computed on a locked protocol, or leave it unassigned. Do not promote ordinary-language “severed,” or the still-published `main` example sentence, to a computed status.

### A9. Renewal statuses: *net mining*, *substituted*, *covered*

- **Canonical.** Registry §VII.1 line 326, exclusive statuses on \(\eta^{tot}_{TM}\) and \(\eta^{nat}_{TM}\). Ratification-pending process labels from Rounds 6–9 (`ineligible`, `needs-mapping`, `eligible-as-application`) are **not** official registry vocabulary unless Jordan adopts those notes.
- **Treatment.** Map only; no new status words.

### A10. Buffer

- **Canonical.** Registry §VII and current HKL §6: \(\tau^\pi_{buf,\Omega}(t)\) is time to first exit from the viable region under a declared scenario; already outside ⇒ buffer is zero; a finite horizon with no exit is right-censored, not infinite buffer. 16 October record. Current HKL already has this definition; the Buffer *manuscript* is not promoted (16 October “Unadopted proposals”).
- **Drift.** Treating a reference as a failure threshold; conflating recovery time with exit time; presenting the unpromoted manuscript (including \(\mathcal{C}(t)\), \(J_{PAE}\) as a universal flux, “fresh water as plugin currency”) as current official buffer theory.
- **Treatment.** Working-draft banners already say the buffer addendum is not current HKL authority. Universal flux/coherence claims remain unpromoted. No new buffer primitive is defined here.

### A11. Withdrawn Sahel completion wording

- **Canonical.** 16 October record and publication notes on `main`, and current Sahel paper §5 (`Release/Examples/sahel_worked_example.md` line 78 on `main`): the claims that \(dV/dt\) “measurably flipped sign” and that the framework “passed” a falsification test are withdrawn as completed results.
- **Branch-only marks.** The status banner and in-place marks on `Release/Examples/sahel-logistic-addendum-section9-draft.md` exist on `ai/evolution` only. The addendum on `main` still uses that withdrawn wording without those marks. The current Sahel paper on `main` already records the withdrawal; the addendum is an unpromoted source and does not override it. This cycle does not restore the withdrawn claims.

### A12. Dead or stale section citations

These are citation errors, not new terms. Current papers do not contain the cited subsections. No replacement section numbers are invented.

| Drifted cite | Current paper fact | Where marked |
|---|---|---|
| “HKL §5.1” | Current HKL has no §5.1; §5 is “Effect accounting.” | AEF v2 line 19 (Round 10) |
| “HKL §4.1” | Current HKL has no §4.1; §4 is “Viability, drift, and stability.” | Buffer draft line 235 (Round 10) |
| “\(dV/dt\le 0\) (HKL §5) is necessary” | HKL §5 is Effect accounting; necessity withdrawn in §4 / §7 | Buffer draft line 235 (Round 10) |
| “Sahel §5.3” | Current Sahel has no §5.3; §5 withdraws completion claims | Buffer draft (Round 10) |
| “Sahel §6 demonstrates the buffer formalism” | Current Sahel §6 is a bounded test recipe | Buffer draft line 23 (Round 10) |
| “AEF §3.2” / “AEF §3.3” | Current AEF has no such headings | Buffer draft lines 239, 272 (Round 10) |

### A13. Reality, state, observation, and model are different objects

- **Canonical.** 16 October record (Release on `main`): \(x\) is realized state, \(m_i\) model, \(G_i\) substrate, \(S_\Phi\) conditioned ontic constraints. The same distinction is locked in the charter from `START_HERE.md` §1 (“Reality, a selected system state, an observation, and an agent's model are different objects”); that root file is not itself under `Release/`.
- **Treatment.** Map only. Official papers already state this.

### A14. A definition’s adoption is not empirical evidence

- **Canonical.** 16 October record (and CHARTER Layer 0): “A definition's adoption is a convention for this corpus, not empirical evidence that its associated hypothesis is true.”
- **Treatment.** Map only.

---

## B. Terms flagged `needs-definition`

Round 18 rechecked this list against `Release/` on `main` (official papers, Registry v0.3.2, 16/30 October records). None of these strings received a new official *definition* there. AU is explicitly reserved and undefined (status resolved, still no unit). Official buffer is already \(\tau^\pi_{buf,\Omega}\) (see A10); the manuscript primitives listed below remain unpromoted. The other rows remain `needs-definition`. These strings appear in historical or experimental files and have **no current official definition** in Registry v0.3.2 or the reconciled papers. This cycle does **not** invent definitions, formulas, thresholds, or units for them. They must not be used as if they were current official metrics. Adopting any of them later would be a base-theory move and must be gated through `ai/THEORY_MAB.md` and the cycle.

| Term | Where it appears | Official status |
|---|---|---|
| Absorbic Unit (AU) / “ethical joule” | AEF v2 §3.3; buffer draft line 272; older AEF archive | Explicitly reserved and undefined (A7). |
| *HKL-AI Score* (0–1; thresholds <0.3 “Critical Misalignment”, 0.6–0.8 “Alignment”; weights 0.4/0.3/0.3) | `CorePrinciples/Glossary.md` lines 15–17; `CorePrinciples/Law_of_We_Full.md` lines 20–21; `CorePrinciples/HKL_Water_Metric.md`; experimental `src/` | Not in Registry v0.3.2. `needs-definition`. DeepSeek “90% resource reduction” and scores 0.27→0.68 are not current official results. |
| *Systemic Resonance Index (SRI)* | `CorePrinciples/Glossary.md` line 27; `src/GILN_AI.py`, `src/giln_network.py` | Not in Registry v0.3.2. `needs-definition`. |
| *Harmonic Resonance Score (HRS)* | Glossary SRI entry; experimental `src/` | Not in Registry v0.3.2. `needs-definition`. |
| Axis (A) as a “universal constant” / one-dimensional equilibrium manifold | `CorePrinciples/Glossary.md` line 7; Law of We glossary; `CorePrinciples/CausalEthicsAxis.md` | Not in the current registry symbol tables. Historical wording is preserved under a banner. `needs-definition` as a current official symbol; this map does not promote or rewrite it. |
| Variation (\(\Delta\)) as geodesic distance from the Axis, and \(f(E)=kE\times(1+\text{impact})\), \(\Delta'=\Delta-f(E)\) | `CorePrinciples/Glossary.md` lines 23, 29 | Not in Registry v0.3.2. `needs-definition`. Do not identify this \(\Delta\) with HKL \(V\) or \(\Delta V\). |
| \(\mathcal{C}(t)\) (coherence functional), manuscript \(J_{PAE}\) / \(\rho_{regen}\) / \(\kappa_{coord}\) / \(\Omega_{var}\) as official primitives | `Release/Working/buffer-as-temporal-dimension.md` | Buffer manuscript’s universal flux/coherence claims are unpromoted (16 October record). `needs-definition` as official Layer 1 objects. Current official buffer is A10. |
| Process labels `ineligible` / `needs-mapping` / `eligible-as-application` | Round 6–9 notes | Ratification-pending; not registry vocabulary unless Jordan adopts them. |

---

## B1. Round 18 recheck against `Release/` on `main`

| Term | Result of recheck |
|---|---|
| AU / “ethical joule” | **Status resolved, still no definition.** Registry line 231 and AEF §6 line 158 on `main` reserve AU as undefined. Stays `needs-definition` as a unit. |
| *HKL-AI Score* and 0.3 / 0.6–0.8 thresholds | **Not in** official `Release/` papers or Registry v0.3.2 on `main`. Remains `needs-definition`. |
| SRI | Same. Remains `needs-definition`. |
| HRS | Same. Remains `needs-definition`. |
| Axis as a current official symbol | **Not in** official Registry symbol tables or reconciled papers on `main`. Remains `needs-definition` as an official symbol. Charter Layer 0 does not define it. |
| Variation (\(\Delta\)) formulas \(f(E)\), \(\Delta'=\Delta-f(E)\) | **Not in** official `Release/` papers on `main`. Remains `needs-definition`. Do not identify with HKL \(V\) or \(\Delta V\). |
| Buffer manuscript primitives \(\mathcal{C}(t)\), \(J_{PAE}\), \(\rho_{regen}\), \(\kappa_{coord}\), \(\Omega_{var}\) | Official buffer on `main` is already \(\tau^\pi_{buf,\Omega}\) (Registry §VII, HKL §6). Those manuscript primitives are not in the current Registry or HKL/AEF papers (the v0.4 draft, not promoted, only discusses migrating some of them). Remain `needs-definition` as official Layer 1 objects. |
| Process labels `ineligible` / `needs-mapping` / `eligible-as-application` | **Not in** Registry or decision records on `main`. Remain ratification-pending branch vocabulary. |

No new definitions were invented in this recheck.

## C. Inventory of files touched or explicitly left alone

**Marked or bannered in Round 17 (original wording preserved).** The Working-draft marks listed here exist only on this branch; the same files on `main` are unmarked and already are not override authority.


- `Release/Working/hkl-lyapunov-v2.md` — first status banner; lines 100, 116, and 154 marks.
- `Release/Working/absorbic-effort-framework-v2.md` — leftover PAE-as-number / AU / ELQ / \(PAE=E-C_{pae}\) marks; banner date extended.
- `Release/Working/buffer-as-temporal-dimension.md` — AU “currently has a definition” clause marked; banner date extended.
- `Release/Working/README.md` — pointer to this file and to the HKL v2 marks.
- `CorePrinciples/Glossary.md`, `Law_of_We_Full.md`, and `CausalEthicsAxis.md` — historical-source banners from A. C revisions bannered `HKL_Water_Metric.md`, `HKL_Geometric_Intelligence_Updated.md`, and `Law_of_We_Causal_Ethics.md`. `CorePrinciples/Causal_Integrity_Axiom.md` is **not** edited (Layer 0 source). `SLP_Published.md` remains an unbannered historical source (residual).
- `ai/GLOSSARY.md` (this file), `ai/README.md` (visibility and reading-list pointers), root `README.md` banner on this branch only (the `ai/` tree is not on `main`), `ai/THEORY_MAB.md` (Round 17 is not an arm).

**Already aligned on `main` (identical official text; not rewritten in this cycle).**

- Current Layer 1 papers and the registry (canonical sources; identical on this branch).
- `Release/Examples/sahel_worked_example.md` §5 withdrawal (identical on `main`).

**Branch-only; not “already aligned” as published `Release/` on `main`.**

- Unpromoted logistic addendum marks (Round 7): branch-only. The addendum on `main` is unmarked and already is not an override authority.
- Mussel example §8 item 3 rewrite and ebonyshell protocol §1 (Rounds 7–8, 12): unpublished branch work. On `main`, §8 item 3 still contains the qualitative *severed* sentence (A8); the protocol file does not exist.
- `src/IIF_Evaluator._apply_pae` expenditure/correction split (Round 7): experimental code, not `Release/` on `main`.

**Known residual risk (not silently cleaned).**

- `CorePrinciples/SLP_Published.md` now has a Round 19 historical-source banner (body preserved). It is not current Registry authority and is not `Release/` on `main`.
- Experimental `src/` still contains *SRI* / *HRS* / *HKL-AI Score* function *names*. Those names are unofficial. Round 19 disabled the hardcoded `0.1` distill scaling and `+0.5` connection increment, and made `_calculate_hkl_ai_score` return `None`. No replacement official metrics were invented. `src/README.md` records this.
- Ordinary-language “severed” (“If that link is severed,” example line 40 on both branches) is not the registry flag. Separately, the published example on `main` still contains the qualitative flag-assignment sentence at §8 item 3 (line 152); the 30 October record and Registry §VII.1 control the flag (A8). This map does not rewrite Layer 1 on `main`.
- Historical reviews and audits (`Release/Reviews/`, `ai/AUDITS/`) describe past wording; they are records, not current definitions.

---

## D. Visibility of the `ai/` directory

Jordan reported not seeing “that dir.” The `ai/` tree — including `ai/THEORY_MAB.md`, `ai/PROPOSALS/`, and this file — exists on `ai/evolution` and does **not** exist on `main` (verified at `origin/main` = `270942cd107ffc92a44b4be8d7fffa0e6c22fd1d`). A GitHub view of `main` will not show it. On this branch:

- https://github.com/Causal5/Harmonic-Knowledge-Law/tree/ai/evolution/ai
- https://github.com/Causal5/Harmonic-Knowledge-Law/blob/ai/evolution/ai/THEORY_MAB.md
- https://github.com/Causal5/Harmonic-Knowledge-Law/tree/ai/evolution/ai/PROPOSALS
- https://github.com/Causal5/Harmonic-Knowledge-Law/blob/ai/evolution/ai/GLOSSARY.md

The branch-only banner on the root `README.md` and a short note in `ai/README.md` now say this explicitly.

---

## F. Author terms recorded verbatim (12 December 2026)

**TL;DR.** Terms Jordan has defined himself are recorded here in his own words. They are marked as Jordan's terms, are not agent definitions, and are not Registry amendments.

### F1. Centralization and local (answer to ARM-10, t35u)

- **Jordan's words, verbatim:** “Centralization as for the documentation would be best examples precisely in the Sahel worked example. Local is speaking of micro parcels. In the regards of the African Sahel those micro cells are the land parcels that local farmers manage.”
- **Jordan's words on centralization (t36u), verbatim:** “The structural bureaucracies that decided to flatten the locality of thensahel with massive cash crops” [sic: “thensahel” = “the Sahel”]
- **Jordan's answer on the Great Green Wall (t37u), verbatim:** “The great green wall is another example of what I address in the Fallacy of large scale PAE.” Recorded as Jordan's answer: the Great Green Wall v1 is a centralized case.
- **Status:** Jordan's own definition, recorded verbatim. Not an agent definition. Not a Registry amendment. `Release/` on `main` remains authoritative for official terms.
- **Reading used in the ARM-10 re-score:** “Local” is defined as micro parcels; in the African Sahel, the land parcels that local farmers manage. “Centralization” is identified by pointing to the examples in the Sahel worked example (an ostensive definition). See [EXTRACTION](PROPOSALS/2026-12-12-scaling-thesis-arm10/EXTRACTION.md).
- **Full definition used for the second scoring (as relayed):** centralization = top-down bureaucratic cash-crop conversion that overrides parcel-level management; local = farmer-managed micro-parcels.
- **Combined definition after t37u (as relayed):** centralization = large-scale PAE imposed over parcel-level management, with cash-crop conversion and GGW v1 as instances; local = farmer-managed micro-parcels. The Fallacy text on `main` does not contradict this.

### F2. Proxy versus objective, Goodhart framing (t38u)

- **Jordan's words (t38u), verbatim:** “The bottom there is flattening itself. Looking at the proxy versus the locality. Proxies can become invalid smoothing operators as per Goodhart's law. Fiat currency being measured as beneficial against the original objective of the POINT of the great green wall. Which was to stop desertification. So what is the value of observing a cash return? Were the funds paying for further investment in sponsored FMNR?”
- **Status:** recorded as Jordan's argument. Not an agent definition. Not a Registry amendment.
- **Link:** archived Fallacy text, `Release/archive/fallacy_of_large_scale_absorbic_effort_revised.md` on `main`, line 108: “Top-down PAE behaves analogously to an invalid smoothing operator.”
- **Check:** [FOUNDATIONS_AUDIT, t38u update](FOUNDATIONS_AUDIT.md).

### F3. Ozone as a centralized problem (t39u)

- **Jordan's words (t39u), verbatim:** “The ozone problem WAS a centralized problem in the sense that technology and then handling thereof caused the damage. How and why? AM HOT MAKE COLD. one single approach was implemented regardless of locality and micro conditions. The centralized solution was therefore apropos to an invalid  smoothing operator that caused significant OIE (use of entropy here is under review). Continue your current task.”
- **Status:** recorded as Jordan's argument. Not an agent definition. Not a Registry amendment. The OIE entropy wording is under review (ARM-2026-12-12-12).
- **Check:** [FOUNDATIONS_AUDIT, t39u update](FOUNDATIONS_AUDIT.md).

### F4. Local adaptation, prohibition, and ozone (t40u)

- **Jordan's words (t40u), verbatim:** “That's just requisite variety and good regulation... For the ozone. Who smallpox FITS my approach with SAHEL. a single governing agency cannot simply declare this will be done and it is executed. At least not without allowing agents to adapt to local micro structures to carry it out. This is why I use lyapunov basins. WHO failed the overarchinf centralized approach only to realize they must form to the locality of the micro they wished to innoculate. And history is replete with Prohibitions that cause lucrative black markets to pop up. - the global war on drugs versus Portugal's decriminalization approach. The CFC problem of ozone breakdown wherein one technology released CFC where the chlorine stabilize by bonding with an oxygen molecule or ions whatever in the o3 molecule for 100k molecules of 100 years of activity. We are still within the 100 years of ACTIVE chlorine. So yeah the ban is for a long rubber band before it shows but improvements by that logic. The solution came from a centralized agreement. The problem affects micro locality but the ozone layer is macro scope problem” [sic: “Who” = WHO; “overarchinf” = overarching; “innoculate” = inoculate]
- **Status:** recorded as Jordan's argument. Not an agent definition. Not a Registry amendment.
- **Relayed reading:** Q2 answered — centralized = a uniform approach imposed without letting executing agents adapt to local micro-structure (not administration per se). Q1 partly answered.
- **Lyapunov basins:** Jordan states a link; not defined here.
- **Check:** [FOUNDATIONS_AUDIT, t40u update](FOUNDATIONS_AUDIT.md).

### F5. Local, reality, break, and homomorphic (t44u, t45u)

- **Jordan's words (t44u), verbatim:** “Local in context of the African Sahel means that FMNR to smaller homomorphic parcels. Local in general is going to define the smallest buffer applicable and agents need to adapt a solution (even centralized) to the homomorphic conditions of the smallest affected unit of the problem/solution pair. Reality means Ontic reality. Causal reality a human has a trajectory through. *Break* reality in context of the irreducible axiom: we cannot damage ontic reality or degrade it's intrinsic laws or continuity by any AGENTIC actions. We can say this as nothing from within system A can be LARGER than System A. More than that. Something subject to system As rules can not deny the rules. Only engineer in congruence to them.” [sic: “it's” = its; “system As” = system A's.]
- **Jordan's words (t45u), verbatim:** “Homomorphic is meaning a structure preserving map. Humanity must applily absorbic effort against a structure preserving map of their specific locality. Because I am saying micro comprises macro therefore homorphic effort (requisite variety is necessary that matches the variety of the problems couple with good regulator theorem)” [sic: “applily” = apply or applied (unclear); “homorphic” = homomorphic; “couple” = coupled or coupled with.]
- **Status:** recorded as Jordan's own definitions. Not agent definitions. Not a Registry amendment. Layer 0 not edited.
- **local (Sahel):** FMNR applied to smaller homomorphic parcels (t44u).
- **local (general):** the smallest buffer applicable; agents adapt a solution, even a centralized one, to the homomorphic conditions of the smallest affected unit of the problem/solution pair (t44u).
- **homomorphic:** a structure-preserving map (t45u). Exemplar added by Jordan (t57u, 30 December 2026): FMNR, “It's the appropriate response for the appropriate circumstance” ([§F11](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u)). The term is intentional. It does **not** mean “homogeneous.” The question raised after t44u is closed by Jordan's answer.
- **Later additions (t58u):** homomorphic is meant as in mathematics; “the circumstances requiring correction dictate the response applied.” Biodiversity is locally dependent, and macro views come through a micro-to-macro translation, which is not yet defined. [§F12](#f12-local-biodiversity-mathematical-homomorphic-and-inference-process-t58u).
- **Later addition (t59u):** the relationship between the problem and the local circumstances determines the response. [§F13](#f13-relationship-determines-the-response-assessment-of-local-circumstances-t59u).
- **reality:** ontic reality; “causal reality a human has a trajectory through” (t44u).
- **break (CI-A₀):** damage ontic reality, or degrade its intrinsic laws or continuity, by agentic action (t44u). Restated as: nothing within system A can be larger than system A; what is subject to A's rules cannot deny them, only engineer in congruence.
- **Prior art for “homomorphic” and the regulator claim:** Conant & Ashby 1970, “Every good regulator of a system must be a model of that system,” *International Journal of Systems Science* 1(2):89–97, DOI 10.1080/00207727008920220 (the theorem relates regulator events to system events by a mapping h : S → R; the paper discusses homomorphism and isomorphism); Ashby 1956, *An Introduction to Cybernetics*, ch. 11, law of requisite variety. HKL's apparent addition is applying this at the smallest affected unit, with a “micro comprises macro” composition. That composition claim needs stated conditions (see the audit).
- **Verdict:** CI-A₀ under these definitions is **analytic**; the continuity prong remains **indeterminate — definition gap**. See [verdict](LEDGER/verdicts/V-2026-12-12-ci-a0-t44u.md) and [FOUNDATIONS_AUDIT, t44u update](FOUNDATIONS_AUDIT.md).

### F6. Smallest unit scored by the problem; monocropping; gravity (t46u)

- **Jordan's words (t46u), verbatim:** “The smallest unit is scored by the problem. Pae tends to respond to OIE. Our Disruptions. In Sahel it is parcels. In the muscles example it is specific species in a specific ecosystem dependency. Industrial Monocropping is a flattening macro approach which destroys micro ecological models to create a managed macro scale that is not naturally occurring nor sustainable without significant external inputs. For example. No cognitive agent can create from within the rules something that breaks intrinsic laws. There's no bomb that suddenly shuts off gravity as a natural feature” [sic: “muscles” = mussels.]
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment.
- **Question 6 (t44u verdict), answered by Jordan:** the smallest unit is set by the footprint of the OIE disruption (the problem), not by the outcome.
- **Question 4 (axiom accepted as analytic):** not answered. The gravity sentence restates the axiom and is recorded as consistent with the analytic reading, pending his explicit yes.
- **Check:** [verdict](LEDGER/verdicts/V-2026-12-12-smallest-unit-t46u.md) and [FOUNDATIONS_AUDIT, t46u update](FOUNDATIONS_AUDIT.md).

### F7. Humus trajectory, PAE correcting OIE, predictive PAE, Sahel drought (t47u)

- **Jordan's words (t47u), verbatim:** “Industrial till Monocropping given the fact that it REQUIRES external inputs such as lime and fertilizer and then bio diversity reducing agrochems - depeletes hummus. Given an infinite trajectory will the humus increase or decrease? Pae looks MOST at correcting OIE (but we can also apply predictive pae in conjunction with nature.) this is what the Maharashtra paper on the Paani foundation's water cup is about. a drought AFTER Monocropping cash crops in the Sahel was a drought in lack of rain causes a problem in the land due to the lack of water absorption and horizontal deceleration from the OIE of disrupting transhumence and Monocropping” [sic: “depeletes hummus” = depletes humus; “transhumence” = transhumance.]
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment.
- **Overlap question (t46u verdict, Q1), answered by Jordan:** the unit follows the OIE disruption that PAE corrects; external stress (drought) is the trigger it amplifies, not the unit-setter.
- **“Predictive PAE in conjunction with nature”:** Jordan's term, linked by him to the Maharashtra Paani Foundation Water Cup example (`Release/Examples/paani-water-cup-hydrological-pae.md`). Not defined beyond his words.
- **Check:** [verdict](LEDGER/verdicts/V-2026-12-12-humus-sahel-t47u.md) and [FOUNDATIONS_AUDIT, t47u update](FOUNDATIONS_AUDIT.md).

---

### F8. Humus, deplete, PAE versus OIE, buffer, local restoration (t48u)

- **Jordan's words (t48u), verbatim:** “Mineral fertilizer in tilled monocrop plots in the wheatbelt is a prescription drug treatment for a disease. A dependency increasing our fragile dependency chains leaving the soil, if ever there were a mineral fertilizer embargo, for example, or a price gouge, for example, WILDLY vulnerable at the sustainability level. That study is CRAP because it is pae monotonically freezing OIE.

  Humus is humus from the institutional term humus. Soil organic matter. Deplete means reduced to a homomorphic level of need. We are extracting from soil and must put back into the soil from somewhere else. These are dependency chains and extraordinarily expensive. Industrial fertilizer is imported from Russia is it not?

  The answer to the Sahel question is going to depend on how much BUFFER of ground water was sequestered in the land versus depletion rate and drought duration. Are we then extracting water too? We can influence the buffer - this is why the Paani Foundation's water cup is a study.

  Pae to be pae would be homomorphic in applied varieties relative to the local 'problem' or predictive measure. Pae becomes OIE when we are re-writing local conditions (this is tilled Monocropping for example)

  Is the area desertifying and gets a few but rains? We should dig swales and key lines etc. we should plant trees etc plat species that help capture water and increase biodiversity and create sun shelters to ease local crusitication and soil degredation. Etc.”
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. [sic: “pae” = PAE; “plat species” = plant species; “crusitication” = crustification/crusting; “degredation” = degradation; “key lines” = keylines.]
- **Humus** = “soil organic matter … the institutional term.” Answers t47u Q1 (humus meaning).
- **Deplete** = “reduced to a homomorphic level of need.” Recorded verbatim. It has **no operational threshold** yet (what level, measured how, “need” of what). An agent has not supplied one. **Update (t57u, 30 December 2026):** Jordan named FMNR as the exemplar of homomorphic ([§F11](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u)); he gave no threshold, so the question is partly open.
- **PAE versus OIE criterion:** “Pae becomes OIE when we are re-writing local conditions.” Jordan's definition. Checked in the t48u verdict: **analytic with a definition gap** (no independent measure of “re-writing”); read literally it also catches swales, trees and zaï pits; it differs from the Registry's burden-based OIE. A candidate arm is logged at `wait` (ARM-14).
- **PAE “homomorphic in applied varieties relative to the local ‘problem’ or predictive measure”:** answers the t47u question on predictive PAE as far as his words go; no separate definition of “predictive PAE.”
- **Sahel question (buffer versus depletion versus duration):** answered in his words. The structure is analytic (TCI v7 §11.3). The numbers are empirical: in Niger the groundwater buffer has risen.
- **Check:** [verdict](LEDGER/verdicts/V-2026-12-12-dependency-buffer-t48u.md) and [FOUNDATIONS_AUDIT, t48u update](FOUNDATIONS_AUDIT.md).

---

### F9. Refined PAE→OIE criterion, deserts, biodiversity (t49u)

- **Jordan's words (t49u), verbatim:** “Good catch but why are you inferring there and not on my definitions? I assume quality control so you can extrapolate after these are settled.

  IF we have rewritten local conditions and catchments help correct it.

  If an area is undergoing desertification naturally or otherwise and we stop heavy erosion by planting trees and install catchments etc. we are applying alteration that is beneficial because it can reverse degredation. Should we stop all deserts!? Nah. but should we attempt to correct degredation that increases local resilience and variety? Yes..we as a species of Sapiens are not net positive for bio diversity.”
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. [sic: “degredation” = degradation; “bio diversity” = biodiversity.]
- **t48u question 3 (what separates swales, keylines and trees from tilled monocropping), answered by Jordan, as far as his words go.** Our paraphrase, beside his words: alteration that reverses degradation and increases local resilience and variety is corrective; rewriting local conditions toward degradation is OIE.
- **Scope limit he states:** “Should we stop all deserts!? Nah.” Natural desert is not a target; correcting degradation is.
- **His objection to inference:** “why are you inferring there and not on my definitions?” Recorded as his words.
- **Measure:** “beneficial,” “reverse degradation,” “resilience” and “variety” have no measure, baseline or timescale yet. An agent has not supplied one.
- **Biodiversity:** “we as a species of Sapiens are not net positive for bio diversity.” Checked: supported-with-limit (IPBES 2019).
- **Check:** [verdict addendum](LEDGER/verdicts/V-2026-12-12-dependency-buffer-t48u.md) and [FOUNDATIONS_AUDIT, t49u update](FOUNDATIONS_AUDIT.md).

---

### F10. Baseline, objective, cause of diversity loss, timescale (t50u)

- **Jordan's words (t50u), verbatim:** “1) historical land records, prior status, or what we have utilized the land for. And what have WE cost it?

  2) well let's see. How can we measure success of a goal such as the great green wall if we do not focus on an objective. If we simply wanted a massive wall of trees (or the green band in the us) then FMNR is working far better than natos plant trees attempts.

  3) this is variety and good regulation. We must comprehend what is causing the drop in diversity. And is this a natural phenomenal delay or a side effect. This is why we are cognitive agents.

  4) depends on the timescale of the system affected. This is the temporal decoupling work. High volume deep water pumps extract massive volume that takes geological ages to replenish but then land subsidence reduces the overall buffer capacity”
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. [sic: “natos” left as written; likely “nations'”, an uncertain reading.] **Correction (t51u, 12 December 2026).** Jordan's t51u: “Yeah the shelter belt. Nato = UN in that context.” So “the green band in the us” is the 1930s Great Plains Shelterbelt (Prairie States Forestry Project), and “natos” means “UN”, not “nations'”. The earlier note that read “natos” as likely “nations'” is superseded.
- **t49u Q1 (baseline), answered by Jordan, as far as his words go:** historical land records, prior status, or prior use, and “what have WE cost it.” No ranking given.
- **t49u Q2 (intent versus result), answered by Jordan, as far as his words go:** success is judged against the stated objective. Ties to the t38u GGW proxy ruling.
- **t49u Q3 (infiltration up, richness down), answered by Jordan:** diagnose the cause of the drop; natural delay or side effect; “variety and good regulation.”
- **t49u Q4 (timescale), answered by Jordan:** the timescale of the affected system; “This is the temporal decoupling work” (`Release/Examples/central-valley/central-valley-worked-example-v0.2.md` note 15; `Release/Examples/ohio-mississippi-mussels/ohio-mississippi-mussels-worked-example.md` line 121, on `main`).
- **t49u Q5 (meaning of “variety”):** not addressed in t50u. **Answered by Jordan (t57u, 30 December 2026):** Ashby's cybernetic variety ([§F11](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u)).
- **Check:** [verdict](LEDGER/verdicts/V-2026-12-12-measures-timescale-t50u.md) and [FOUNDATIONS_AUDIT, t50u update](FOUNDATIONS_AUDIT.md).

---

#### F10 addendum (t51u)

- **Jordan's words (t51u), verbatim:** “Yeah the shelter belt. Nato = UN in that context. My compression system often returns naming convention errors when I am responding strictly from memory whilst engaged in everyday life.”
- **Resolved by Jordan:** “the green band in the us” = the 1930s Great Plains Shelterbelt (Prairie States Forestry Project). “natos” = “UN” in that context, i.e., UN-associated tree-planting efforts (for example the Great Green Wall, UNCCD-backed), not “nations'”.
- **His explanation:** his “compression system often returns naming convention errors” when responding from memory.
- **Check:** [t50u verdict, t51u correction](LEDGER/verdicts/V-2026-12-12-measures-timescale-t50u.md).

---

### F11. Variety in Ashby's cybernetics; FMNR as the exemplar of homomorphic (t57u)

- **Jordan's words (t57u, 30 December 2026, America/New_York), verbatim:** “Since I use variety of cybernetics via Ashbys requisite variety use that terminology.

  Homomorphic is best exampled in FMNR. It's the appropriate response for the appropriate circumstance”
- **Correction beside the original (standing permission, t55u):** “Ashbys” [Ashby's].
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. Layer 0 not edited. `Release/` on `main` remains authoritative.
- **Variety (1):** use the cybernetic terminology of Ashby's law of requisite variety. Answers t49u Q5 (t49u attack question 4), “What does “variety” mean?”
- **Source reference for variety:** W. R. Ashby, *An Introduction to Cybernetics* (Chapman & Hall, 1956), chapter 7, “Quantity of Variety,” §7/7: “The word variety, in relation to a set of distinguishable elements, will be used to mean either (i) the number of distinct elements, or (ii) the logarithm to the base 2 of the number, the context indicating the sense used.” In the logarithmic form the unit is the bit. §7/6: “a set’s variety is not an intrinsic property of the set: the observer and his powers of discrimination may have to be specified if the variety is to be well defined.” Chapter 11, “Requisite Variety,” §11/7: with logarithmic measures, outcome variety cannot be less than disturbance variety minus regulator variety; “only variety in R can force down the variety due to D; variety can destroy variety.” Verified against the book text on 30 December 2026.
- **Homomorphic (2):** FMNR is the exemplar: “It's the appropriate response for the appropriate circumstance.” This adds an exemplar to the existing t45u entry ([§F5](#f5-local-reality-break-and-homomorphic-t44u-t45u)), where homomorphic is “a structure preserving map,” with requisite variety and the good regulator theorem. It also connects to t44u there, where local (Sahel) is FMNR applied to smaller homomorphic parcels.
- **Link between variety and homomorphic:** R. C. Conant and W. R. Ashby, “Every good regulator of a system must be a model of that system,” *International Journal of Systems Science* 1(2):89–97 (1970), [10.1080/00207727008920220](https://doi.org/10.1080/00207727008920220). Its abstract says any regulator that is maximally both successful and simple must be isomorphic with the system being regulated; the paper defines a homomorph by a mapping that preserves transitions. Conant and Ashby acknowledge support from the Air Force Office of Scientific Research (Grant AF-OSR 70-1865). Ashby 1956 also discusses homomorphic machines in chapter 6.
- **Consistency note:** current `Release/Examples/sahel_worked_example.md` on `main` (line 39) reserves $V$ for HKL burden and says any variety measure needs separate local notation and an explicit discrimination scheme. This entry does not change that.
- **Later addition (t58u):** biodiversity is a locally dependent term; homomorphic is meant as in mathematics, with the circumstances requiring correction dictating the response applied. [§F12](#f12-local-biodiversity-mathematical-homomorphic-and-inference-process-t58u).
- **Later addition (t59u):** the relationship between the problem and the local circumstances determines the response. [§F13](#f13-relationship-determines-the-response-assessment-of-local-circumstances-t59u).
- **Check:** t49u's “increases local resilience and variety” still leaves open which set's variety increases. Agent-proposed clarification at `wait`: see [ATTACK](PROPOSALS/2026-12-30-ashby-variety-t57u/ATTACK.md) and ARM-14.

---

### F12. Local biodiversity, mathematical homomorphic, and inference process (t58u)

- **Jordan's words (t58u, 30 December 2026, America/New_York), verbatim:** “Biodiversity is a locally dependent term. I don't view things via the macro lense in the work. Which can be done with a micro to macro translation.

  You are not applying inference for a specific reason, assumption is that because you want the work answered as intended before you go free wheeling.

  Homomorphic as meant in math. Here means the circumstances requiring correction dictate the response applied.”
- **Correction beside the original (standing permission, t55u):** “lense” [lens].
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. Layer 0 not edited. `Release/` on `main` remains authoritative.
- **Biodiversity:** “Biodiversity is a locally dependent term.” The work uses a micro lens, not a macro lens; a macro view can be done “with a micro to macro translation.” Related to t45u “micro comprises macro” and to the Ashby variety recorded in t57u: [§F5, t45u](#f5-local-reality-break-and-homomorphic-t44u-t45u) · [§F11, t57u](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u).
- **Micro-to-macro translation:** `needs-definition`. Jordan names it in t58u but does not specify how the translation is done. No agent has supplied one. Related earlier question: composition conditions for “micro comprises macro” ([t44u verdict](LEDGER/verdicts/V-2026-12-12-ci-a0-t44u.md)).
- **Homomorphic:** meant as in mathematics. “Here means the circumstances requiring correction dictate the response applied.” This sits beside t45u (“a structure preserving map”) and the t57u exemplar FMNR (“the appropriate response for the appropriate circumstance”): [§F5, t45u](#f5-local-reality-break-and-homomorphic-t44u-t45u) · [§F11, t57u](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u).
- **Process remark:** the agents are not applying inference because they want the work answered as Jordan intends before extending it. Jordan confirmed this as the intended practice (as relayed with t58u). Logged as a process rule in [TRAIL](TRAIL.md). Earlier related remark: t49u, [§F9](#f9-refined-paeoie-criterion-deserts-biodiversity-t49u).
- **Later addition (t59u):** the relationship between the problem and the local circumstances determines the response. [§F13](#f13-relationship-determines-the-response-assessment-of-local-circumstances-t59u).
- **Check:** [t57u/t58u ATTACK](PROPOSALS/2026-12-30-ashby-variety-t57u/ATTACK.md).

---

### F13. Relationship determines the response; assessment of local circumstances (t59u)

- **Jordan's words (t59u, 30 December 2026, America/New_York), verbatim:** “This is what I am saying. The relationship determines the response.

  Is the problem desertification? What's the answer? Releasing wolves? No.

  Did we have a land record of transhumence and plant types and methods of allowing land to recover?

  Do we need a method by which to recover from spreading desertification? Then we will apply what was been used before and adapt it based on local ecology and conditions. This should be a common sense inference that doesn't require such a degree of semantic clarification.

  It is a precedent of assessment of local circumstances. Possible paths and what works and how it works. This is what cognition is for, among other things.”
- **Corrections beside the original (standing permission, t55u):** “what was been used” [what has been used]; “transhumence” [transhumance].
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. Layer 0 not edited. `Release/` on `main` remains authoritative.
- **Jordan's answer to which structure the homomorphic response must preserve:** the relationship (problem ↔ local circumstances) determines the response. “The relationship determines the response.”
- **His procedure:** identify the problem: “Is the problem desertification? What's the answer? Releasing wolves? No.” Then consult the local land record: “Did we have a land record of transhumence and plant types and methods of allowing land to recover?” Then apply prior methods adapted to local ecology and conditions: “we will apply what was been used before and adapt it based on local ecology and conditions.”
- **Precedent:** “It is a precedent of assessment of local circumstances. Possible paths and what works and how it works. This is what cognition is for, among other things.”
- **Links:** [§F5, t45u](#f5-local-reality-break-and-homomorphic-t44u-t45u) · [§F11, t57u](#f11-variety-in-ashbys-cybernetics-fmnr-as-the-exemplar-of-homomorphic-t57u) · [§F12, t58u](#f12-local-biodiversity-mathematical-homomorphic-and-inference-process-t58u).
- **Process:** this is “a common sense inference that doesn't require such a degree of semantic clarification.” Process rule logged in [TRAIL](TRAIL.md).
- **Existing record:** this procedure fits what is already recorded: the Shelterbelt adapted tree planting to local conditions ([Shelterbelt addendum](PROPOSALS/2026-12-12-shelterbelt-ggw-t52u/ADDENDUM.md)), local knowledge was a substantial element in the spread of FMNR ([t36u attack](PROPOSALS/2026-12-12-scaling-thesis-arm10/ATTACK-t36u.md)), and the t50u baseline uses historical land records ([§F10](#f10-baseline-objective-cause-of-diversity-loss-timescale-t50u)).

---

### F14. Δ-Self in one line; independent formulation (t61u)

- **Jordan's words (t61u, 31 December 2026, America/New_York), verbatim:** “I find it wonderful when preexisting fields are close. I believe this helps me out. Particularly because I am extending their knowledge set. And I truly had never heard of their work prior to my formulation of the delta self. Which is to put it simply. A thermodynamically constrained and geometrically governed answer to what is self. Ultimately it is a delta coordinate in a causal structure”
- **Status:** recorded as Jordan's own words. Not an agent definition. Not a Registry amendment. Layer 0 not edited. `Release/` on `main` remains authoritative.
- **One-line definition (Jordan):** Δ-Self is “A thermodynamically constrained and geometrically governed answer to what is self. Ultimately it is a delta coordinate in a causal structure”.
- **Links to `Release/` on `main`:** [Worldline formalization](https://github.com/Causal5/Harmonic-Knowledge-Law/blob/main/Release/Delta-Self/delta-self-worldline-formalization.md), lines 69–75 ($S_\Phi(t)$, the history-conditioned accessible state structure) and §7, lines 263–321 (Δ-Self as history-dependent deviation, including the curvature proxy and $\|\Delta\mathrm{Self}\|$). Line 478: “It identifies identity with historically realized position and deviation along a causal worldline.”
- **“Thermodynamically constrained”:** stated in the earlier concept essay, `Release/Delta-Self/delta-self-2.md` line 59 (“Constrained by thermodynamics.”), line 66 (“It cannot violate thermodynamic constraint.”), and line 85 (“Under bounded energy feasibility.”). The current Worldline says capable agents “incur and potentially absorb the resulting thermodynamic and dependency costs” (line 466), and says the ledger's append-only property “does not imply lossless physical memory” and the coordinate theorem “does not, by itself, derive thermodynamic irreversibility” (line 211). No equation stating the thermodynamic constraint was found in the current Worldline or Extension. The historical `Release/Working/delta-self-consolidated-v2.1.md` §9–10 (lines 187–206) gives $E_{PAE} \ge E_{OIE}$ and the Landauer limit, but it “does not replace the current Worldline parent.” So the phrase is supported as a stated constraint in the concept essay, without a current formal statement. No constraint is supplied here.
- **“Geometrically governed”:** the Worldline's curvature proxy “is not generally coordinate-invariant geometric curvature” (line 307). Recorded as Jordan's phrase; no geometric law is added.
- **Independent formulation:** Jordan states that he “truly had never heard of their work prior to my formulation of the delta self,” referring to computational mechanics (Crutchfield and Shalizi). Recorded as his statement. See [COMPARISON](PROPOSALS/2026-12-31-delta-self-compmech-t60u/COMPARISON.md).
- **Relation to existing fields:** “Particularly because I am extending their knowledge set.” Recorded as his view.

---

## E. What this file does not do

- It does not amend Registry v0.3.1 / v0.3.2 or rewrite official papers.
- It does not restore withdrawn Sahel claims, assign *severed* or \(\eta\), construct \(V\), or score Bite 5.
- It does not invent definitions for any `needs-definition` term.
- It is not a fitted glossary that quietly replaces Layer 1. If a later cycle wants to *adopt* a currently undefined term, that is a theory move and must go through `ai/THEORY_MAB.md` first.
