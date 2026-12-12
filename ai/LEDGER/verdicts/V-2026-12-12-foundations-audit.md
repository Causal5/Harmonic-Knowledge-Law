# Verdict: foundations audit

**TL;DR.** Accept with revisions. Twenty foundations ruled: 13 hold, 1 breaks, 6 indeterminate. All three challenges hit and are reflected in the audit. Two attack sentences were narrowed (Walker mapping; Bredehoeft capture). No theory text was edited.

**Verdict:** `accepted-with-revisions` · **Proposal:** `ai/PROPOSALS/2026-12-12-foundations-audit/` · **Date:** 2026-12-12, America/New_York

## Checks run

- The PREREG (`6754b66`) precedes the attack (`6aff971` trail, `ca8291c` files). Source discovery was partly retrospective, as the PREREG states.
- Every quoted Release sentence in the audit was string-matched against `main` at `37522fc` (23 of 23 matched).
- Every external citation was existence-checked via OpenAlex, Crossref, arXiv, or Semantic Scholar. Content claims are limited to the retrieved abstract, summary, or SEP text, and title-only sources are labeled. One wrong DOI found during B (Bredehoeft) was corrected to 10.1111/j.1745-6584.2002.tb02511.x. A Forman 2003 DOI that returned 404 was dropped. The Sandberg et al. OpenAlex hit was a different 2026 Zenodo item; the arXiv record 1806.02404 was used instead.
- Mathematics in HKL §4 was re-derived.
- Layer 0, the Charter, Release text, and `main` were not edited. THEORY_MAB arms were recorded at `wait`, not developed. A1–A8 were not used.

## Challenge dispositions

| Challenge | Disposition |
|---|---|
| [CH-found-definitional-immunity](../challenges/CH-found-definitional-immunity.md) | **Hit.** F-01 is ruled unfalsifiable-as-stated, with the light-cone reading as its strongest support and vacuum decay as its edge case. F-07 and F-20 carry the identity and untested-core qualifiers. |
| [CH-found-prior-art](../challenges/CH-found-prior-art.md) | **Hit.** Every row names prior art and an adds-vs-restates judgment. |
| [CH-found-internal-tension](../challenges/CH-found-internal-tension.md) | **Hit.** The axiom-file premises (F-03), the OIE name (F-05), and the Continuation Filter body vs the scaling paper (F-14) are reported and routed to Jordan / THEORY_MAB. |

## What this is not

Not an edit or weakening of Layer 0, not a publication to `main`, not a systematic review, and not a finding that HKL is false. It is a finding that its core is not yet tested.
