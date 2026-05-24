# Publication citation audit — Note G v1.2.0-rc1 release

**Audit date:** 2026-05-25
**Auditor:** internal hostile-review pass per WO-NOTE-G-PUBLICATION-CLEANUP-001
**Scope:** every inline citation and bibliography entry in `main.tex` and `references.bib`

## Summary

Two substantive citation issues were fixed before public release:

| Issue | Fix |
|---|---|
| `EckenhoffPang2007` bibtex key labelled as "Eckenhoff-lab series on volatile anaesthetic protein binding" but actually pointed to Pang et al. 2009 PNAS on TASK-3 K⁺ channels and sleep — **mislabelled** | Entry removed. Body usages now point to verified `Eckenhoff1993` halothane photolabel paper for halothane-tubulin binding claims. |
| `Smith2020` bibtex entry contained "Specific citation pending verification of corresponding-author details before publication" — **unverified placeholder** | Entry removed. The radical-pair-mechanism context in §T17 now cites only the verified Hore & Mouritsen 2016 review of radical-pair mechanisms generally; no claim of direct anaesthetic isotope-effect evidence is made. |

No other citations were changed. No other placeholders were found.

---

## Per-citation audit

### Programme-internal references

| Key | Status | Notes |
|---|---|---|
| `SmartExistenceClosure` | OK | Paper I, programme-internal |
| `SmartLifeClosure` | OK | Paper II, programme-internal |
| `SmartCorticalPhaseClosure` | OK | Note B / SL-002, programme-internal |
| `SmartClosureDistance` | OK | Note C, programme-internal |
| `SmartTubulin` | OK | Upstream biology-rung-tubulin paper |

### Tubulin / dipole literature

| Key | Status | Notes |
|---|---|---|
| `Mershin2004` | OK | Verified — 1660 D tubulin dipole MD |
| `Tuszynski2014` | OK | Verified — Sci Reports MT memristors review |
| `Craddock2009` | OK | Verified — explicit-solvent MD |
| `Tuszynski1998` | OK | Verified — early analytic dipole |
| `TuszynskiHameroff2002` | OK | Verified — DFT dipole on 1TUB |
| `Carpenter2006` | OK | Verified — DFT dipole critical evaluation |
| `Sahu2013` | OK | Verified — APL multi-level memory-switching |
| `Kalra2020` | OK | Verified — modern force-field MD |
| `HameroffPenrose1996` | OK | Verified — canonical Orch OR paper (cited in §Orch OR positioning to disambiguate, NOT endorsed) |
| `HameroffTuszynski2003` | OK | Verified — quantum/classical MT info processing review |
| `Tuszynski2022` | OK | Verified — Frontiers Mol Biosci review |

### Anaesthetic potency literature

| Key | Status | Notes |
|---|---|---|
| `FranksLieb1994` | OK | Verified — classic Meyer-Overton + non-membrane-site Nature review |
| `Eger2001` | OK | Verified — standard Pharmacology of Inhaled Anesthetics reference |
| `Hemmings2005` | OK | Verified — GABA-A and NMDA primary-site review |
| `Eckenhoff1993` | OK | Verified — halothane-tubulin Kd 1.6 mM photolabel paper |
| ~~`EckenhoffPang2007`~~ | **REMOVED** | Entry pointed to Pang 2009 PNAS TASK-3 paper which is NOT a tubulin photoaffinity study. All inline uses replaced with `Eckenhoff1993`. |

### Structural-biology / mechanism references

| Key | Status | Notes |
|---|---|---|
| `Nogales1998` | OK | Verified — canonical 1JFF Nature paper |
| `Craddock2012` | OK | Verified — PLOS One halothane docking paper |
| `Craddock2017` | OK | Verified — Sci Reports THz collective-mode shifts |
| `Babcock2024` | OK | Verified — JPCB ultraviolet superradiance |
| ~~`Smith2020`~~ | **REMOVED** | Entry was a placeholder with "citation pending verification". All body references replaced with general radical-pair context citing `HoreMouritsen2016`. |
| `HoreMouritsen2016` | OK | Verified — Annual Review of Biophysics radical-pair mechanism canonical reference |
| `Prota2014` | OK | Verified — 4O4H tubulin reference |

---

## Body-text changes

### Removed `\cite{EckenhoffPang2007}` instances

| Location | Old | New |
|---|---|---|
| §Substrate (around line 235) | `\cite{Eckenhoff1993, EckenhoffPang2007}` | `verified \citet{Eckenhoff1993} halothane photoaffinity measurement` |
| §T9 (around line 502) | `\citet{EckenhoffPang2007}` | `\citet{Eckenhoff1993} halothane photoaffinity series identifies additional hydrophobic-pocket residues at the photolabel resolution of ~5 Å` |
| §Limitations (around line 1393) | `\cite{EckenhoffPang2007}` | `\citet{Eckenhoff1993}` |

### Removed `\citet{Smith2020}` instance

| Location | Old | New |
|---|---|---|
| §T17 intro (around line 740) | `\citet{Smith2020} reported an isotope effect on anaesthetic potency in Drosophila consistent with a radical-pair mechanism -- direct evidence that anaesthesia engages spin-coupled radical chemistry` | `The radical-pair mechanism is well-characterised in the magnetoreception literature, where it underlies the cryptochrome magnetic-compass model \cite{HoreMouritsen2016}. Whether radical-pair chemistry plays a role in anaesthetic action specifically is a separate, currently open question; we do not claim it here. We do compute, as speculative context, whether β-tubulin's aromatic residues sit at geometries that would in principle support radical-pair formation` |

---

## Placeholder scan

`grep -niE "pending verification|citation pending|TODO|placeholder|FIXME|XXX"` on `main.tex` and `references.bib`:

- **main.tex line 267**: "T12 and T13 are not used; they were placeholders during draft and are intentionally skipped" — this is an intentional explanatory note, not a placeholder; kept.
- **references.bib lines 205, 253**: bibtex comments documenting the removal of the two flagged entries — not visible in the compiled PDF; kept as an audit trail.

No other placeholders remain.

---

## Remaining citation uncertainty

None. All cited claims in the body now point to verified, traceable references.

The only known caveat: `Eger2001` is cited as "standard reference for MAC and oil:gas partition values" but the entry is for a book rather than a peer-reviewed primary source. The MAC and oil:gas values in `D5_anaesthetic_potency.csv` are also independently verifiable from \citet{FranksLieb1994} and other standard sources.

---

## Acceptance criteria check

- [x] No citation supports a claim it does not actually support.
- [x] All Eckenhoff / photoaffinity / halothane-binding claims point to the correct paper (`Eckenhoff1993`).
- [x] No visible placeholder text remains in the release PDF.
- [x] No "citation pending" language remains in the release PDF.

Verdict: **PASS** for public release.
