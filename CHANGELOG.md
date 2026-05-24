# Changelog

All notable changes to the Existence / Life / Closure Programme.

This project follows a `MAJOR.MINOR.PATCH-PRE` versioning scheme.
The current release is **1.2.0-rc1** (release candidate 1; pre-peer-review;
expanded Note G to 26 deterministic probes with composite ranking,
isotype-conservation cross-check, cross-target validation, and explicit
Orch OR positioning).

## [1.2.0-rc1] — 2026-05-24 (Note G expansion + credibility-framing pass)

### Added — Note G probes T8–T28 + literature search

- **T8–T10 CCN site-ranking**: structural score on 42 β-tubulin aromatic
  residues, back-test against Craddock 2012 (n=4 sites resolved, mean
  percentile 59.5%), pre-registered H-CCN top-5 mutation-target list
  (βY210, βY202, βY185, βF214, βY53, refined per T14).
- **T11 Trp exciton coupling network** — honest null (~0.3 cm⁻¹ bandwidth
  at dipole-dipole approximation level), differentiates Note G from
  strong-coupling claims.
- **T14 ligand-coordinate refinement** — refined CCN ranking using actual
  halothane site centroids; βF272 dropped, βF214 promoted.
- **T15 V_600 vertex-leverage uniformity** — H_4 symmetry makes CCN
  biology-specific, not substrate-level. Structural observation, not falsifier.
- **T16 chemistry microenvironment** — per top-5 residue: 4 Å contacts,
  6 Å class composition, drug-ligand distances across 1JFF, 5SYC, 5SYE.
- **T17 aromatic-radical-pair network** — 158 RP pairs identified;
  **βY185 connects both β-tubulin Trps (W103, W407) in radical-pair range**
  — candidate electron-transfer hub.
- **T18 H6 same-helix-face pattern** — βY210, βF214, βY202 at i,i+4n
  spacing on H6 helix.
- **T19 dewetting / metastable-hydration** — βY185 highest (0.625),
  βY210 lowest (0.208) — **CCN and dewetting decouple at top-3**.
- **T20 cross-PDB conformational mobility** — H-CCN top-5 at 45th
  percentile mobility; honest null differentiating CCN from
  rigid-body-flexibility-based metrics.
- **T21 aromatic-ring orientation** — **βY210-βF214 |cos|=0.962 at
  6.1 Å — canonical π-stacking geometry**.
- **T22 β-tubulin isotype conservation** — 95% conserved across 8
  mammalian isotypes. **TUBB8 F214→S non-conservative variant** is a
  new clinical-pharmacology prediction (H-TUBB8).
- **T23 MT lattice contact analysis** (3J6F) — **only βY210 at protofilament
  interface (90th percentile, 3 contacts)**; other top-5 are intra-dimer
  electronic-network nodes.
- **T24 literature mutagenesis search** — βY210 partially validated by
  Craddock 2012 docking; βY222F (adjacent T5-loop) causes congenital
  disorder CSC-KT; 4 of 5 top-5 are novel predictions.
- **T25 B-factors** — βY202 (8th percentile), βY185 (11th percentile)
  extremely rigid; βF214 (86th) most flexible of top-5.
- **T26 composite CCN-Plus index** — 8-signal composite; **βY210
  ranks first with 0.29 gap to runner-up**; βF214 weakest at 0.10.
- **T27 GLIC cross-target** — 40% recovery rate of pocket residues by
  aromatic-network metric; partial generalisability across proteins.
- **T28 coevolution null** — top-5 too conserved within mammals for MI
  signal; consistent with T22.

### Added — companion documents
- `docs/literature_meta_extraction.md` — D6 CSV of sevoflurane / propofol
  effect-size literature.
- `docs/author_contact_request.md` — letter template for 7 candidate
  data-sharing labs.
- `docs/preregistration_H_MT_Bridge.md` — full pre-registered protocol
  for sevoflurane-vs-propofol equipotent EEG cohort.
- `docs/literature_mutation_search.md` — T24 findings.
- `docs/codex_review_prompt.md` — hostile-review prompt for external
  codex pass.

### Changed — Note G credibility-framing pass
- **New §"Relation to Orchestrated Objective Reduction and prior
  microtubule-anaesthetic work"** — explicit positioning of Note G as
  classical-electrostatic, scoped to single-residue mutagenesis falsifier,
  NOT a consciousness theory or Orch OR variant; lists 4 things Note G
  adds and 3 things Orch OR provides that Note G does not.
- **T6 honesty reframing** — within-volatile Spearman ρ = +0.94 explicitly
  marked as consistency check (not independent test), since K_d and
  1/MAC are not independent in the inputs. Load-bearing T6 result is
  the IV-vs-volatile class differentiation, not the within-volatile
  correlation.
- **T9 sample-size caveat** — n=4 sites resolved out of 11 published;
  mean percentile 59.5% is a fragile mean from a small back-test.
- **Falsifier F1, F4 hardened** — explicit n, statistical power,
  decision rule (bootstrap CI excluding 1.0 or 1.5) for each.
- **TUBB8 prediction wording softened** — "should exhibit measurable
  structural differences" not "should show altered response".
- **Appendix A added** — table of what would strengthen / weaken / falsify
  each load-bearing claim; transparent to hostile reviewers.
- **26-probe overview table** added at the start of §3 for navigability.

### Pre-registered hypotheses in Note G v1.2
- **H-CCN (F4 primary in-vitro):** site-specific mutagenesis at top-5
  vs 5 matched controls, ratio ≥ 1.5× on Craddock 2017 THz / dielectric /
  Trp-fluorescence assay; bootstrap CI required to exclude 1.0.
- **H-MT-Bridge (F1 cortical EEG):** sevoflurane:propofol R_phase ratio
  ≥ 1.5 at equipotent doses, n ≥ 10 within-subject or n ≥ 15/arm.
- **H-TUBB8 (exploratory):** TUBB8 microtubules should exhibit measurable
  structural differences from TUBB in collective-mode response (driven
  by F214→S substitution).

## [1.1.0-rc1] — 2026-05-24

### Added
- **Note G** — *Anaesthetic Detuning of the σ-Paired Closure Dipole Mode* (`notes/Note-G-tubulin-dipole-closure/`). Exploratory probe (~9 pp) testing whether tubulin electric dipoles on a 13-protofilament microtubule lattice can serve as a candidate substrate realisation of the V_600 σ-paired dipole class.
  - Seven deterministic probes T1–T7 (`repro/tubulin_dipole_demo.py`), seed 42.
  - **Headline result:** volatile-anaesthetic subset Spearman ρ = +0.94 (n=11) for predicted MT detuning vs Meyer-Overton potency; IV agents (propofol, etomidate, ketamine) correctly assigned ~0 detuning, consistent with their canonical GABA-A / NMDA primary routes.
  - **Pre-registered Conditional Proposition (H-MT-Bridge):** at equipotent doses, sevoflurane-vs-propofol R_phase displacement ratio ≥ 1.5. Falsifier: a future n ≥ 10 equipotent comparison cohort with ratio ≤ 1.0.
  - Hand-built literature CSVs (D4 tubulin dipole, D5 anaesthetic potency) and a PDB/EMDB fetch script (`repro/fetch_external_data.py`) downloading 7 tubulin structures (1JFF, 4O4H, 5SYC, 5SYE, 6E7B, 3J6F, 6DPV; ~17 MB).
- Non-claims item 15 added (microtubules not uniquely necessary; Orch OR not endorsed).
- Falsifier section added (molecular-substrate falsifiers for Note G).
- Note G wired into the smoke-test runner.

### Out of scope for Note G
- Not a claim of consciousness detected/measured.
- Not an endorsement of Orchestrated Objective Reduction (Orch OR).
- Not a claim that microtubules are uniquely necessary as a substrate.
- For IV anaesthetics the GABA-A / NMDA primary sites remain the canonical clinical mechanism.

## [1.0.0-rc1] — 2026-05-22

### Added
- Programme overview (`00-review-packet-overview.md`).
- Falsifier and roadmap document (`01-falsifiers-and-roadmap.md`).
- Status taxonomy (Theorem / Conditional Proposition / Empirical Result / Empirical Proxy / Pre-registered Proposal) in every paper and note.
- Stable packet IDs (Paper I/II/III, Note A–F, Extension IV withheld) in every paper.
- $\tau_{\mathrm{ico}}$ vs $\tau_{\mathrm{spec}}$ convention appendix in Paper I.
- Central meaning-mechanics section in Paper II.
- Reproducibility infrastructure: smoke-test runner, expected hashes manifest, data-access guide, random-seeds guide.
- Reviewer documentation: start-here, packet-order, status-taxonomy, non-claims, known-limitations.
- Strict-vs-PASS-leaning audit script for Note C.

### Changed
- Paper I §2 title softened: "The unfinished business of fundamental science" → "Motivating open problems: why a closure condition may be useful".
- Paper I compression wording: "structural origin" → "common structure".
- Paper II purpose regimes: Survival/Growth/Decay → Preservation/Growth/Collapse (or negative purpose-gradient).
- Paper II §13 retitled: "Further structural objects" → "Derived applications".
- Paper III CEMI bridge: "EM field becomes the carrier" → "EM field is a candidate carrier... only if".
- Paper III ARIA evidence: "No competitor predicts" → "is not, to our knowledge, a standard prediction of existing comparator theories".
- Note B Introduction: added scope note ("does not claim to detect consciousness directly").
- Note B volume-conduction language softened ("argues against scalp-volume conduction as the sole explanation").
- Note D title retitled: "Cortical Closure Residual as a First-Order Proxy for Chronic Functional Dyscoherence".
- Note D mood-cohort status: cross-cohort replication scoped as acute mood (not trauma), with PTSD pre/post therapy as gold-standard external validation.
- Note E reframed: honest-negative methodology-boundary paper; no real-data PASS yet.
- Note F: formal $\delta_{AB}$ vs empirical $\widehat{\delta}_{AB}^{\mathrm{EEG}}$ notation distinction.

### Demoted (theorem $\to$ conditional proposition)
- Paper II: memory persistence, trust stability, self-deception, boundary maintenance, repair, thought persistence, flow time-dilation, creativity, trauma persistence.
- Paper IV: non-periodic recurrence (under H-aperiodic hypothesis).

### Fixed
- Paper I L324: Banach contraction now restricted to neighbourhood of $\varphi$, not full $[1, 2]$.
- Paper I L352: self-similarity claim corrected (contraction belongs to $I - \lambda C_\varphi$, not $C_\varphi$).
- Paper I L377: $C = \mathrm{Fix}(\tau)$ reframed as definitional stipulation, not derived equality.
- Paper I CP-universal-5.1: language consistent ("operator-invariance closed; equality is definitional").
- Paper I CP-rung-9.3: status consistent ("closed for polytope rungs under spectral $\tau$").
- Paper I demo counts consistent (D1–D8 throughout).
- Paper I references.bib stray `}` removed.
- Paper III: $\Phi_\lambda = I - \lambda C_\varphi$ contraction-update convention added; subject count corrected to 21 unique subjects.
- Paper III ARIA path corrections.
- Note C: "iff" core claim softened to "best predicted by"; PASS-leaning rule restated; 16-case ledger; AF FAIL under current rule; headline t-values recomputed from JSON.
- Note B: LOSO vs in-sample numbers explicitly separated; cross-cohort "matched effect size" → "comparable in-sample".
- Note F: H3 reported honestly as FAIL (was reported as "still met").
- Bibliography hygiene across all 10 papers (`\bibliography{refs}` → `\bibliography{references}`, `SmartLifeClosure` → `SmartLifeAsClosure`).

### Removed
- Extension IV (Cosmic Self-Pruning and Frame Recurrence) is intentionally not part of the primary review packet. PDF moved to `extensions_withheld/`; conceptual content unchanged from earlier draft.

### Validated
- All 10 papers compile cleanly (0 broken refs).
- All synthetic / structural sim demos pass at seed 42 (smoke tests in `repro/shared/run_all_smoke_tests.py`).

## Pre-1.0 history

Multi-round codex review iteration on the 10-paper workspace:

- **Round 1** (2026-05-22 morning): full audit of all 10 papers; identified
  ~15-20 substantive blockers per paper.
- **Round 2** (2026-05-22 day): foundation rebuild applied (τ semantics,
  pointwise/invariant subspace distinction); 10-paper programme map; SL
  status refresh; bibliography hygiene; ~5-10 blockers per paper.
- **Round 3**: theorem demotions in Paper 02; CAD ledger fixes in Paper 07.
- **Round 4**: narrow ledger/count items.
- **Round 5** (2026-05-22 evening): cardiac AF verdict; H3 fail honest;
  non-periodic theorem demoted; Paper 06 monotonicity claim; Paper 03
  operator/update convention; Paper 05 scope note; Paper 08 reproducibility
  block.

Each round flagged tighter and more specific issues, matching the
convergence pattern documented in
`docs/reviews/SYNTHESIS_round1.md` (preserved in the upstream workspace
at `release-bundles/existence-programme/`).
