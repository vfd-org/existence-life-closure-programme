# Literature meta-extraction — sevoflurane vs propofol on SL-002 R_phase components

**Status:** Note G companion document. Audit of what is and is not known from
published EEG literature about the four SL-002 R_phase components under
sevoflurane and propofol.

**Headline finding.** Four of the four SL-002 R_phase components are
**not directly measured for sevoflurane** in any public study we could
locate. Direction-of-effect is predictable by analogy to propofol; magnitude
is not. The H-MT-Bridge ratio prediction (R_sevo / R_propofol ≥ 1.5) therefore
cannot be tested today by literature meta-extraction at the magnitude level.

## What we extracted (committed in D6_literature_meta_effects.csv)

| Component | Propofol | Sevoflurane |
|---|---|---|
| α-band power | INCREASE (large) — well-documented [Purdon 2013, Mukamel 2014, Bajwa 2024] | INCREASE (large) — well-documented [Akeju & Brown 2017, Sun 2024]. Direction MATCHES propofol. |
| β-band power | DECREASE (small) — well-documented | INCREASE (moderate) — sevoflurane has MORE β activity than propofol at moderate concentrations [Sun 2024, Cornelissen 2017]. Direction DIVERGES from propofol. |
| Cross-band α:β PLV | INCREASE (large; 14/14, q=7×10⁻⁶) — empirically measured by SL-002 [Bajwa 2024 / SL-002] | UNKNOWN — never measured under sevoflurane in published work we located. Prediction by analogy only. |
| β-PGD (phase-gradient directionality) | INCREASE (whole-cortex; 13/14, q=0.007) — empirically measured by SL-002 | UNKNOWN — never measured. PGD is rarely reported in sevoflurane studies. |
| Global Kuramoto order | INCREASE (moderate; 11/14, q=0.032) — empirically measured by SL-002 | UNKNOWN — never measured under sevoflurane. |
| θ–γ PAC | DECREASE (moderate; 11/14, q=0.032) — empirically measured by SL-002 | UNKNOWN — θ–γ PAC under sevoflurane not commonly reported. |
| Burst suppression | COMMON at clinical doses — well-documented | RARE at clinical doses [Sun 2024] — qualitative divergence from propofol. |
| Fast oscillations | ABSENT | PRESENT [Sun 2024, Constant 2005] — sevoflurane-specific signature. |

## Why R_phase magnitude under sevoflurane is unknown

R_phase is a 9-dimensional **per-subject calibrated displacement** in a feature
space defined by SL-002 (Note B). The four load-bearing components above are
not standard EEG-feature reports; they were chosen by SL-002 as a specific
composite for cortical phase coherence. The published sevoflurane EEG
literature reports power, spectral edge frequency, BIS, complexity, and
occasionally PAC — but does not report the SL-002 composite.

Until either (a) the SL-002 pipeline is run on a sevoflurane dataset, or
(b) sevoflurane authors share cohort-level summary statistics on these
specific features, the magnitude of sevoflurane's R_phase displacement
cannot be inferred from literature.

## What we CAN say from literature (direction-only test)

The four R_phase components in propofol all show specific directional
changes (PLV up, β-PGD up, Kuramoto up, θ–γ PAC down). Under sevoflurane,
literature suggests:

- **α-band-driven components** (cross-band PLV, possibly Kuramoto) — direction probably matches propofol (both agents drive α up).
- **β-related components** (β-PGD, β-power) — direction may DIVERGE: sevoflurane shows more β activity, which could produce a stronger β-PGD signal (favouring H-MT-Bridge: ratio > 1) OR could disrupt the alpha-PLV coupling (against H-MT-Bridge: ratio < 1). Direction is genuinely unclear from literature alone.
- **θ–γ PAC** — sevoflurane effect not reported; cannot infer.

So the direction-only test from literature is **inconclusive on H-MT-Bridge**.
The β-related divergence between agents could go either way.

## Honest interpretive bound

**Literature meta-extraction is NOT a substitute for running the SL-002
pipeline on a sevoflurane cohort.** It establishes only that:

1. Both agents produce α-band signatures consistent with the cortical-phase-closure framing.
2. Sevoflurane and propofol differ on β-band activity (sevoflurane MORE) and burst suppression (propofol MORE).
3. The composite-feature magnitude that would discriminate H-MT-Bridge (R_sevo / R_propofol) cannot be inferred from published data alone.

This finding is itself useful: it sharply scopes the falsifier test to
"requires composite-feature analysis on raw sevoflurane EEG", which can
inform either the author-contact request packet (`author_contact_request.md`)
or the pre-registered protocol package (`preregistration_H_MT_Bridge.md`).

## Falsifier status

The H-MT-Bridge ratio prediction:

- Remains a **Conditional Proposition (pre-registered)**.
- Cannot be falsified or supported by literature meta-extraction alone.
- Requires either a raw sevoflurane EEG dataset (currently not publicly
  available in suitable form) or direct collaboration with researchers who
  hold one.

## References

- Akeju, O. & Brown, E. N. (2017). "Neural oscillations demonstrate that general anesthesia and sedative states are neurophysiologically distinct from sleep." *Current Opinion in Neurobiology*.
- Bajwa, U. et al. (2024). OpenNeuro `ds005620` — propofol-sedation EEG dataset.
- Brown, E. N., Purdon, P. L., & Van Dort, C. J. (2011). "General anesthesia and altered states of arousal: a systems neuroscience analysis." *Annual Review of Neuroscience*.
- Cornelissen, L. et al. (2017). "Age-dependent EEG patterns under sevoflurane and propofol." *British Journal of Anaesthesia*.
- Constant, I. et al. (2005). "EEG profiles during general anesthesia in children: a comparative study between sevoflurane and propofol." *Anesthesia & Analgesia*.
- Mukamel, E. A. et al. (2014). "A transition in brain state during propofol-induced unconsciousness." *Journal of Neuroscience*.
- Purdon, P. L. et al. (2013). "Electroencephalogram signatures of loss and recovery of consciousness from propofol." *PNAS*.
- Sun, Y. et al. (2024). "EEG signatures at different propofol vs sevoflurane concentrations." medRxiv 2024.01.24.24301740.
