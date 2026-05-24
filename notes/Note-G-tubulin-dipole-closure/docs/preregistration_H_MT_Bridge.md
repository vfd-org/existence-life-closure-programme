# Pre-registered protocol — H-MT-Bridge falsifier test

**Hypothesis under test (Conditional Proposition H-MT-Bridge).**
At pharmacologically equipotent doses, the cortical phase-coherence
displacement R_phase (Note B / SL-002) under volatile anaesthetic
sevoflurane should exceed the propofol R_phase by a factor ≥ 1.5.

**Pre-registration status.** This document is the load-bearing
turn-key protocol package. The Note G structural model (T6, T7) is
upstream; this document is the downstream empirical protocol.

**Decision rules (pre-registered before any data analysis):**

| Observed ratio R_sevo / R_propofol | Status |
|---|---|
| ≥ 2.0 | H-MT-Bridge supported (strong; conditional on H-RP) |
| 1.5 ≤ ratio < 2.0 | H-MT-Bridge supported (weak; conditional on H-RP) |
| 1.0 < ratio < 1.5 | Inconclusive |
| 0.8 ≤ ratio ≤ 1.0 | Inconclusive (weakly against) |
| < 0.8 | **H-MT-Bridge falsified.** Note G's microtubule-detuning bridge under H-RP is refuted. Does NOT falsify Paper I substrate result, Paper II/III, or any other programme claim. |

---

## 1. Cohort acceptance criteria

The minimal cohort that can run this test:

- **n ≥ 10** healthy adult subjects.
- **Within-subject design** (same subject receives both agents on separate sessions, counterbalanced).
- **Pharmacologically equipotent doses**: sevoflurane 1.0 MAC end-tidal (~2.0% in O₂); propofol target-controlled infusion at Marsh / Schnider model effect-site concentration delivering OAA/S 2–3 (light sedation, response to mild prodding lost but no airway intervention). Both doses to be confirmed by independent anaesthesiologist.
- **EEG**: ≥ 60-channel, sampling ≥ 250 Hz, standard 10-5 or 10-10 montage, recording in non-stimulating environment.
- **Recording duration**: ≥ 240 s post-induction stable plateau per condition; baseline awake ≥ 240 s per session.
- **Cross-over washout**: ≥ 7 days between sessions.
- **Exclusion**: chronic CNS-active medication, head injury history, neurological diagnosis, BMI < 18 or > 40.

A weaker but still informative variant: **between-subjects cohorts** matched
on age (± 5y), sex, BMI, anaesthetic depth (BIS 40–50 plateau), n ≥ 15 per arm.
Within-subject design is strongly preferred because R_phase is a per-subject
calibrated displacement and between-subject variance dominates.

## 2. EEG processing pipeline (frozen)

Identical to SL-002 (Note B). Open-source pipeline at
`solution-lab/experiments/002-vfd-cortical-phase-closure/src/`
(Apache-2.0). Key steps:

1. Drop non-EEG channels, apply standard 10-5 montage, retain channels with 3D positions.
2. Resample to 250 Hz, bandpass 4–45 Hz.
3. Per band (θ 4–8, α 8–13, β 15–30, γ 30–45 Hz): MNE Hilbert.
4. Construct 8-NN electrode adjacency in projected 2D coords.
5. Fix frontal task subnet: 14 frontal electrodes per SL-002 spec.
6. Compute the 9-dimensional closure feature vector per 1-s window:
   - local phase smoothness,
   - global α Kuramoto order + temporal variability,
   - frontal-subnet Kuramoto order,
   - β-PGD + α-PGD,
   - frontal θ–γ phase-amplitude coupling,
   - α:β n:m cross-band PLV (ratios 1:1 through 4:1, averaged),
   - saturating surrogate z-distance.
7. Per-subject standardise the 9D feature vector by awake-condition mean + SD.
8. **R_phase**: paired Euclidean distance between subject's awake feature-vector mean and condition-specific feature-vector mean in standardised space.

## 3. Statistical test

**Primary endpoint.** Ratio of cohort-mean R_phase between conditions:
$$
R = \frac{ \overline{R_{\mathrm{phase, sevo}}} }{ \overline{R_{\mathrm{phase, propofol}}} }
$$

**Inference.** Pre-registered bootstrap on the within-subject paired
differences ($R_{\mathrm{sevo}} - R_{\mathrm{propofol}}$ per subject),
10000 resamples; report mean ratio with bootstrap 95% confidence
interval. Decision rules as in §0.

**Secondary endpoints.**
- Per-component ratio for each of the 4 load-bearing R_phase components.
- Paired t-test on within-subject ratio difference vs 1.5 (null: ratio = 1.5).
- Spearman correlation between MAC potency and R_phase across the cohort if other agents are also present.

**Sample size.** Under the SL-002 propofol effect size ($d_z = 1.90$), the
within-subject power calculation for detecting a ratio of 1.5 (i.e., a
within-subject difference of $0.5 \times R_{\mathrm{propofol}} \approx 0.17$
in standardised units) at $\alpha = 0.05$, $\beta = 0.20$ requires
$n \geq 10$. For ratio = 2.0, $n \geq 6$ suffices. For ratio = 1.2,
$n \geq 25$ would be required to discriminate from 1.5.

## 4. Compatibility with existing datasets

The protocol can be run unchanged on any dataset matching:

| Property | Required | Acceptable |
|---|---|---|
| Channels | ≥ 60 | 32+ with documented loss-of-coverage |
| Sampling | ≥ 250 Hz | ≥ 125 Hz with re-derivation |
| Both agents | Yes (within-subject) | Cross-cohort matched (between-subject; weaker) |
| Awake baseline | Yes (per session) | Group-baseline (acceptable for between-subject) |
| Anaesthetic depth | OAA/S 2-3 or equipotent BIS 40-50 | Equipotent end-tidal MAC |
| Public BIDS deposit | Strongly preferred | Author-shared summary stats acceptable |
| Sample size | n ≥ 10 | n ≥ 6 |

Candidate datasets currently known (none meet all criteria as of 2026-05-24):

- OpenNeuro `ds005620` (propofol only; awake/sedated; n=14; BIDS-formatted; meets propofol arm exactly)
- OpenNeuro `ds004541` (propofol only — re-confirmed by dataset-description; not multi-agent)
- Sun et al. 2024 medRxiv (within-subject propofol + sevoflurane at multiple concentrations; data not publicly deposited)
- Sleigh / Steyn-Ross group: unpublished within-subject multi-agent cohorts (private)

## 5. Multiple-comparisons + pre-registration discipline

This is a SINGLE pre-registered hypothesis. We will not run multiple
exploratory tests and select the most favourable; the 1.5-ratio threshold
is fixed before any sevoflurane R_phase analysis.

If additional anaesthetics are present in the same cohort (xenon, N₂O,
halothane), we will report the full Spearman correlation as a secondary
endpoint, but it is not load-bearing.

## 6. Falsifier scope

A R_sevo / R_propofol ratio < 0.8 falsifies H-MT-Bridge specifically:

- **Does NOT falsify** Paper I substrate result (T1 is unconditional).
- **Does NOT falsify** the substrate-agnostic framing of the closure framework.
- **Does NOT falsify** Note B's R_phase metric itself.
- **Does NOT falsify** the volatile-only Meyer-Overton ordering in Note G T6.
- **Does falsify** the specific identification of the σ-paired V_600 dipole class with the MT protofilament Fourier modes as the macroscopic-bridge channel.

After falsification, Note G is to be marked "structurally-suggestive but
empirically refuted under H-MT-Bridge"; the volatile-only Meyer-Overton
ρ = +0.94 result remains as an interesting within-class structural
consistency observation requiring alternative interpretation.

## 7. Adversarial review checklist

Reviewers / collaborators should check:

- [ ] Equipotent dose calibration is independently audited (anaesthesiologist sign-off).
- [ ] Decision rules are pre-registered before sevoflurane R_phase is computed.
- [ ] Counterbalancing order is documented and balanced across subjects.
- [ ] Subject-blinding to condition order is not feasible (anaesthetised state masks); investigator-blinding during processing is required.
- [ ] Outlier handling rules are pre-specified (Note: SL-002 uses no exclusions).
- [ ] Bootstrap seeds are pre-registered.
- [ ] No "post-hoc" R_phase modifications between Note B and sevoflurane analyses.

## 8. Authorship + open-source commitments

- Pipeline source: Apache-2.0 (Solution Lab git repo).
- Resulting analysis: CC BY 4.0; pre-print on viXra / arXiv / OSF.
- Data collaboration: co-authorship offered to any group sharing real data.
- Results: published whether positive, negative, or null. No file-drawer.

---

## Status

This protocol is the falsifier test for H-MT-Bridge. It is open for
adversarial review, refinement, and execution by any researcher with
access to suitable sevoflurane EEG data.

The Note G structural model can be tested as soon as a cohort meeting §1
criteria becomes available. Until then, H-MT-Bridge remains a
**Conditional Proposition (pre-registered)**, not a validated bridge.
