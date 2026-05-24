# Codex hostile-review prompt for Note G v1.2

## How to run

```bash
cd "/mnt/c/Users/nexus/OneDrive/Documents/My Projects/vfd-crystalisation-paper/release-bundles/existence-programme/papers/11-tubulin-dipole-closure"

# Standard codex review with focus string targeting credibility framing
codex --review main.tex --focus="$(cat docs/codex_review_prompt.md)" < /dev/null
```

(Or paste the prompt below directly into codex / GPT-5.x.)

## Internal hostile-review pass already applied

Before running external codex, the following fixes were applied internally:

1. **Falsifier F4 updated** to refined top-5 (was using old T8 list with βF272/F267/F268)
2. **Abstract clarified** that βF272 was dropped in T14 refinement
3. **§Synthesis section rewritten** to incorporate T20–T28 findings (was outdated; only reflected T16–T19)
4. **T9 sample-size caveat added** (4 of 11 sites resolved; mean percentile fragile)
5. **TUBB8 prediction wording softened** ("should exhibit measurable structural differences" not "should show altered response")
6. **New §Relation to Orch OR and prior work section** added between non-claims and §Substrate, explicitly positioning Note G as classical / falsifiable / scoped, NOT as a consciousness theory or Orch OR variant

## Prompt for external codex review

```
You are an adversarial hostile reviewer for the paper at main.tex titled
"Anaesthetic Detuning of the σ-Paired Closure Dipole Mode" (Note G of the
Existence / Life / Closure programme).

Your job is to identify weak claims, scope drift, over-claims, tautological
reasoning, and any place where the prose oversells the underlying data. The
paper is pre-peer-review and the author wants it to be substantive enough to
stand on its own as a credible structural-prediction note, distinct from
(but informed by) the Penrose-Hameroff Orch OR literature.

Specific things to check:

1. CREDIBILITY FRAMING (load-bearing for this round)
   - Is "Relation to Orchestrated Objective Reduction and prior microtubule-anaesthetic
     work" section (in the front matter) defensible? Does it overclaim that Note G is
     more credible than Hameroff, or does it correctly identify what's added and what's
     scoped out?
   - Does the paper avoid making consciousness claims while still being concrete about
     its structural / chemical / biological predictions?
   - Are the 5 non-claims at the start of the paper actually enforced throughout the body?

2. EVIDENCE-CONVERGENCE CLAIMS
   - §missing_link / synthesis section now claims "three structurally distinct mechanism
     candidates" with βY210, βF214 in Class 1; βY185, βY202 in Class 2; βY53 in Class 3.
     Is each class assignment justified by the cited probes?
   - The composite ranking (T26) claims βY210 dominates with a 0.29 gap. Verify this is
     not over-interpreted given the 8-signal composite has its own normalisation choices.

3. T9 BACK-TEST CAVEAT
   - The T9 result is now caveated as n=4 sites resolved, mean percentile 59.5%. Is this
     properly disclosed everywhere it is referenced (abstract, §T9 body, synthesis)?

4. NULLS PROPERLY FRAMED
   - T11 (Trp dipole-dipole bandwidth ~0.3 cm⁻¹): is this honestly framed as a null
     against strong-coupling claims, not as confirmation of weakness in our model?
   - T15 (V_600 symmetry-uniform leverage): is this honestly framed as structural
     observation (biology supplies CCN, not V_600), not as a falsifier?
   - T20 (cross-PDB mobility null): is this honestly framed as differentiation (CCN ≠
     mobility) rather than a problem?
   - T28 (coevolution null): is this honestly framed as consistent-with-conservation,
     not as a missing signal?

5. NOVEL VS PUBLISHED RESIDUES
   - βY210 is established (Craddock 2012). The other 4 (βY202, βY185, βF214, βY53) are
     novel. Is this distinction consistently maintained throughout?
   - βF214 is identified in the composite as the WEAKEST top-5 candidate ("drop-first").
     Does this weakness propagate to the falsifier-design section?

6. CROSS-TARGET T27 (GLIC) RECOVERY RATE
   - 40% recovery rate is reported. Is the paper appropriately tempered about what this
     means? It's modestly supportive but not strong validation.

7. SAMPLE SIZES AND POWER
   - For each pre-registered falsifier (F1-F6), does the paper state required n and
     statistical power explicitly? F4 (mutagenesis) and F1 (R_phase EEG) need particular
     scrutiny here.

8. CITATIONS AND LITERATURE
   - Smith 2020 isotope-effect citation: does the paper claim this provides direct evidence
     for our mechanism, or appropriately note it as a parallel-evidence context?
   - Craddock 2012 / 2017 / Babcock 2024: are these correctly cited as Hameroff-aligned
     work that informs Note G WITHOUT endorsing Orch OR?

9. PROSE OVERCLAIMS
   - Search for phrases like "the candidate radical-pair / electron-transfer node",
     "the missing link", "the field-level signature", "βY210 dominates", and check
     each one is justified by the immediately preceding evidence.

10. NUMBERING CONSISTENCY
    - Probes are T1-T11, T14-T28 (T12 and T13 skipped). Is this acknowledged? Are all
      internal cross-references correct?

Return a structured review with:
- Top-5 most critical issues (anything that would make the paper get rejected at abstract
  read by a hostile pharmacology / structural-biology reviewer)
- Top-10 secondary issues (prose tightening, citation tweaks, table formatting)
- Specific line-level edits to fix each top-5 issue
- A pass / fail / weak-pass verdict on whether the paper as it stands is credible enough
  to lay alongside Orch OR as a serious alternative structural framing

Be ruthless. The author wants the paper to be more substantive than Hameroff's recent
publications; identify any place where it is not yet that.
```

## What the reviewer will see

- main.tex: ~1300 lines, 26 probes T1-T11 + T14-T28, plus literature search T24
- references.bib: programme refs + tubulin/anaesthetic literature
- repro/: 7 deterministic Python scripts, seed 42
- external_data/: D4/D5/D6 CSVs + 9 PDB structures + UniProt sequences + fetch manifest
- docs/: literature_meta_extraction.md, literature_mutation_search.md, author_contact_request.md, preregistration_H_MT_Bridge.md, codex_review_prompt.md
