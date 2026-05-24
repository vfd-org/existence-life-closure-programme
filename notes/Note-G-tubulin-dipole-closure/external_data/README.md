# Note G external data

Datasets supporting the σ-paired-dipole / anaesthetic-detuning probes.

## Hand-built literature tables (committed)

| File | Content | Provenance |
|---|---|---|
| `D4_tubulin_dipole_literature.csv` | Per-dimer dipole moment values from DFT + MD literature, 1998–2022 | Manually assembled from primary refs; representative range 500 – 3000 D, consensus ≈ 1700 D |
| `D5_anaesthetic_potency.csv` | MAC (or EC50), Meyer–Overton oil:gas partition, and tubulin-binding K_d (where measured) for 14 anaesthetics | Eger 2001 (MAC), Franks & Lieb 1994 (MO), Hemmings 2005 (IV); tubulin K_d from Eckenhoff lab series |

All values are **literature citations**, not raw lab measurements. The
CSVs are committed so that the probes are reproducible without
network access. Update citation keys in `references.bib` whenever
adding a row.

## Fetched structural data (gitignored)

| Pattern | Content | How to populate |
|---|---|---|
| `pdb/*.cif` | Tubulin and tubulin-ligand crystal structures (1JFF, 4O4H, 5SYC, 5SYE, 6E7B, …) | `python repro/fetch_external_data.py --pdb` |
| `emdb/*.map` | Microtubule cryo-EM density maps (EMD-13770, EMD-22388, …) | `python repro/fetch_external_data.py --emdb` |

These large structural files are not committed; the fetch script is
idempotent and respects the existing on-disk cache.

## SL-002 R_phase features

Bridge to the SL-002 propofol cohort (Solution Lab experiment 002).
The R_phase summary features live at:

```
solution-lab/experiments/002-vfd-cortical-phase-closure/results/
    real_clinical_anesthesia/closure_features_clinical.csv
    real_clinical_anesthesia/per_feature_displacement_clinical.csv
```

T7 reads a small summary slice from those files (cohort-level mean
+ standard error of R_phase under awake / propofol-induction
conditions). The Note G repo does not redistribute SL-002 raw data;
the T7 probe degrades gracefully if SL-002 is not on the local
filesystem (the summary statistics are pinned in the script as
falsifier-anchored numbers from the SL-002 release artefact).

## Status discipline

Every row in every table is one of:

- **Empirical Result** (a measured number with an experimental method),
- **Empirical Proxy** (a model-derived value with stated assumptions), or
- **Literature Consensus** (a community-cited representative value).

The CSV column `notes` flags which category applies. This matches
the existence-life-closure-programme status taxonomy.
