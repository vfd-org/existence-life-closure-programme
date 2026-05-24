# Author-contact data-request letter

A template letter for researchers who hold sevoflurane EEG data and might
share cohort-level summary statistics for the H-MT-Bridge falsifier test.

The letter is short on purpose: it asks for a small, defensible set of
summary statistics, not raw data. Researchers can decline without
overhead, accept without IRB complications, and the request makes the
falsifier discipline visible.

---

## Letter template

> **Subject:** Data-share request — anaesthetic-class EEG composite features (no raw data needed)
>
> Dear Dr. [PI surname],
>
> I am writing to ask whether you would be willing to share cohort-level summary statistics from your published sevoflurane EEG cohort, in support of a pre-registered structural-falsifier test in an open research note.
>
> **Background.** I co-author an open pre-peer-review research programme (vfd-org/existence-life-closure-programme) on substrate-level closure operators. A recent exploratory addendum (Note G) makes a falsifiable structural-bridge prediction:
>
> > At equipotent doses, the cortical phase-coherence displacement (a composite of cross-band α:β PLV, β-PGD, global Kuramoto order, and θ–γ PAC) should be ≥ 1.5× larger under sevoflurane than under propofol.
>
> The propofol endpoint is closed (n=14, t=7.11, d_z=1.90, OpenNeuro `ds005620`; preprint Note B / SL-002). The sevoflurane endpoint is not.
>
> **What we are asking for.** Per-subject (or cohort-level) summary statistics on the four composite EEG features above, computed on any sevoflurane EEG cohort your group has analysed:
>
>  - Cross-band α:β phase-locking value (paired n:m PLV, ratios 1:1 through 4:1) — sedated vs awake/baseline, mean per subject.
>  - β-band phase-gradient directionality (β-PGD), per electrode region — sedated vs baseline.
>  - Kuramoto order parameter on α-band — sedated vs baseline.
>  - θ–γ phase-amplitude coupling (e.g., Tort 2010 modulation index) — sedated vs baseline.
>
> No raw subject data is required. No identifying information of any kind.
>
> If those exact features were not computed, even pointing me to the dataset URL (with whatever access controls apply) would be valuable. Alternatively, I am happy to provide the SL-002 feature-extraction script (Apache-2.0, ~250 lines of Python over MNE-Python) for your group to run locally and return only the summary statistics.
>
> **Why this matters.** This is one specific, scoped, falsifiable structural prediction. A ratio ≤ 1.0 falsifies the bridge without falsifying any of the framework's other claims. A ratio ≥ 1.5 supports it conditionally on H-RP. A ratio in [1.0, 1.5] is genuinely inconclusive and motivates further work. The point is to have an honest pre-registered test rather than a vague prediction.
>
> I am happy to: (i) co-author / acknowledge appropriately in the resulting open note; (ii) share the analysis pipeline; (iii) sign any data-use agreement your institution requires.
>
> Note G is available at https://github.com/vfd-org/existence-life-closure-programme/tree/main/notes/Note-G-tubulin-dipole-closure/ if you want context.
>
> Thank you for considering this. I appreciate that data-sharing involves real institutional friction and I will accept any answer — including no answer — gracefully.
>
> With respect,
>
> Lee Smart  
> Institute of Vibrational Field Dynamics  
> contact@vibrationalfielddynamics.org

---

## Candidate recipients

Ranked by likelihood of holding raw sevoflurane EEG cohort data:

| Group / PI | Affiliation | Why | Contact |
|---|---|---|---|
| Sun, Y. / Brown, E. N. | MIT / Mass General | Authors of medRxiv 2024.01.24.24301740 ("EEG signatures at different propofol vs sevoflurane concentrations"); explicit equipotent comparison done. | Look up corresponding-author email on the preprint. |
| Akeju, O. / Brown, E. N. | MGH / Harvard | Authors of the canonical 2017 Curr Opin Neurobiol review on volatile-vs-IV EEG. | Akeju lab page at MGH. |
| Sleigh, J. W. | Univ. of Auckland | Long history of multi-agent anaesthesia EEG; clinical-research access. | Auckland anaesthesia department. |
| Purdon, P. L. | MGH / Harvard | Spectrogram analyses of multiple anaesthetic agents including sevoflurane. | MGH faculty page. |
| Mashour, G. A. | Univ. of Michigan | Multi-agent unresponsiveness EEG; the ReCCognition study. | Michigan anaesthesiology department. |
| Sleboda, A. / Patlatzoglou, K. | Cambridge (Chennu group) | Multi-agent sedation EEG with detailed feature analyses. | Cambridge data repository associated emails. |
| Cornelissen, L. | Boston Children's | Paediatric sevoflurane and propofol comparisons. | BCH anaesthesia. |

## Suggested sequence

1. Sun / Brown first (most direct match — they have both agents in the same study).
2. If no response in 3 weeks, then Sleigh and Mashour in parallel (broader cohorts).
3. If still no response in 6 weeks, then Cornelissen (paediatric data; would caveat the cohort).

## What to do if all decline

Then the cross-cohort proxy is genuinely not achievable from existing data.
The fallback is the pre-registered protocol package
(`preregistration_H_MT_Bridge.md`), which makes the falsifier test
turn-key for any future lab that does collect such data.
