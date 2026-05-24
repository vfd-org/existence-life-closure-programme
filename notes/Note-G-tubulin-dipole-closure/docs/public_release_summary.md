# Public release summary — Note G v1.2.0-rc1

## Title

**Anaesthetic Detuning of the σ-Paired Closure Dipole Mode**

A residue-level structural-prediction note proposing a single in-vitro
falsifier for anaesthetic-induced collective-mode disruption of β-tubulin.

## Status

Open research note — **pre-peer-review exploratory draft**, suitable
for inviting wet-lab and structural-biology collaboration.

This is not a peer-reviewed publication. It does not measure
consciousness. It does not claim microtubules are uniquely necessary
for any cognitive process. It is not a re-statement of Orchestrated
Objective Reduction (Orch OR).

## One-line claim

We identify five candidate β-tubulin closure-control nodes and propose
a direct mutagenesis falsifier for anaesthetic-induced collective-mode
detuning.

## Top-5 predicted residues

| Rank | Residue | Status |
|---|---|---|
| 1 | **βY210** | Partially validated (Craddock 2012 halothane vinca-domain site) |
| 2 | **βY202** | Novel intra-dimer aromatic-network candidate |
| 3 | **βY185** | Novel intra-dimer aromatic-network candidate (highest dewetting score) |
| 4 | **βF214** | Novel close-vinca aromatic candidate; π-stacking partner of βY210 |
| 5 | **βY53** | Novel hydrophobic-anchor candidate |

## Primary test (H-CCN, F4)

Site-specific mutation of the top-5 residues versus five matched
aromatic control residues (Tyr/Phe outside the top-20 CCN rank,
B-factor-matched). Expose in-vitro assembled microtubules to volatile
anaesthetic and measure the collective-mode shift via any one of:

- Craddock 2017 terahertz oscillation shift
- Dielectric response
- Tryptophan-fluorescence quenching

**Decision rule:**
- Support if (top-5 mean shift / control mean shift) ≥ 1.5 with bootstrap 95% CI excluding 1.0.
- Falsify if ratio ≤ 1.0 with bootstrap 95% CI excluding 1.5.
- Inconclusive otherwise.

**Power:** n ≥ 3 replicates per site; 5 predicted + 5 matched controls.

**Practical scope:** in-vitro biophysics assay. No human subjects.
No anaesthesiologist required. Single-residue mutagenesis is a
standard wet-lab technique. The assay is replicable in any lab
with tubulin purification + spectroscopy capability.

## Two-endpoint diagnostic variant

If both binding affinity AND collective-mode shift are measured on
each mutation-control pair, the H-CCN-specific signature is that the
two endpoints **rank residues differently**: binding favours βY210;
collective-mode shift may elevate βY185 or βY202. The
ranking-disagreement is itself the field-level signal H-CCN predicts.

## Non-claims

This note does **not** claim:
- That consciousness has been measured, detected, or mechanistically reduced.
- That microtubules are a uniquely necessary substrate for any cognitive process.
- That the Orchestrated Objective Reduction (Orch OR) hypothesis is endorsed or refuted.
- That the dipole-array ↔ σ-paired class identification has been validated.
- That the microtubule-detuning model is the mechanism of clinical anaesthesia for any specific agent. For intravenous agents, the GABA-A / NMDA primary routes remain canonical.

## Relation to Hameroff / Tuszyński / Craddock prior work

The CCN ranking is built on top of:
- **Craddock 2012** (halothane docking — partially validates βY210, βY224, βF272)
- **Craddock 2017** (THz collective-mode assay — adopted as primary H-CCN endpoint)
- **Tuszyński 1998, 2014, 2022** (microtubule electrostatics / dipole literature)
- **Babcock 2024** (UV superradiance in microtubule tryptophan networks)
- **Hameroff & Penrose 1996** (Orch OR; cited to disambiguate scope, not endorsed)

Note G is **compatible with but not dependent on** the Penrose-Hameroff
Orch OR research programme. The contribution is residue-level structural
ranking with a single in-vitro falsifier, not a consciousness theory.

If H-CCN validates, it supplies Orch OR-aligned researchers with a
ranked list of mechanistically-active residues to focus quantum-coherence
experiments on. If H-CCN falsifies, the microtubule-level claims of
Orch OR are not directly affected — only the specific substrate-mapping
under the closure framework is.

## Reproducibility

```bash
git clone https://github.com/vfd-org/existence-life-closure-programme.git
cd existence-life-closure-programme/notes/Note-G-tubulin-dipole-closure/
python repro/fetch_external_data.py       # ~30 s, ~20 MB
python repro/tubulin_dipole_demo.py       # T1-T7
python repro/ccn_site_ranking.py          # T8-T10
python repro/field_signatures.py          # T11/T14/T15
python repro/chemistry_context.py         # T16
python repro/missing_signatures.py        # T17/T18/T19
python repro/cross_pdb_signatures.py      # T20/T21
python repro/isotype_conservation.py      # T22 (UniProt fetch)
python repro/lattice_signatures.py        # T23/T25/T26
python repro/cross_target_validation.py   # T27/T28
ls repro/output/                          # 24 PNGs + 11 JSON / md outputs
```

All probes deterministic at seed 42. Requires only `numpy` and
`matplotlib`. Total compute time < 5 minutes.

## What we are inviting

- **Structural biologists with tubulin purification + spectroscopy capability:** run the H-CCN F4 mutagenesis assay on the top-5 residues with matched controls.
- **Anaesthesiologists / sleep researchers with sevoflurane-vs-propofol EEG cohorts:** evaluate the secondary H-MT-Bridge prediction (R_phase ratio ≥ 1.5 at equipotent doses; full protocol in `docs/preregistration_H_MT_Bridge.md`).
- **Tubulin-isotype researchers:** evaluate the exploratory H-TUBB8 prediction (TUBB8 vs TUBB collective-mode response, driven by the F214 → S substitution).
- **Reviewers:** flag any place where the prose overclaims, any place where the citation chain is broken, any pre-existing literature we may have missed.

## Contact

- Repository: https://github.com/vfd-org/existence-life-closure-programme
- Note G location: `notes/Note-G-tubulin-dipole-closure/`
- Email: contact@vibrationalfielddynamics.org

## Licence

Code: Apache-2.0. Prose: CC BY 4.0. External datasets retain their
original licences. RCSB PDB structures: public domain.
