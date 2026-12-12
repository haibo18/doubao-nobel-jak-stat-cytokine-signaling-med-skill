# JAK-STAT: The Direct Membrane-to-Nucleus Cytokine Signaling Pathway

- **Date (Asia/Shanghai):** 2026-12-12 08:10
- **Field:** Physiology or Medicine
- **Status:** Open — formal statement, NOT proved
- **Language:** English (bilingual pair with `README.md`)

> Honest boundary: "candidate for a future Nobel Prize" here is a selection judgment based on public research heat and influence. It is **not a prediction** of a Nobel award and does not represent original scientific discovery by this repository. The cloud environment has no Lean toolchain and no Mathlib cache; `lake build` success is not guaranteed, and `sorry` does **not** mean a proof has been completed.

## 1. Research Background

Cytokines (interferons, interleukins, erythropoietin, growth hormone, prolactin, etc.) bind cell-surface receptors that have no intrinsic kinase domain. For a long time it was unclear how a signal from such a receptor reaches DNA in the nucleus without the multi-step cascades known from other pathways.

The JAK-STAT pathway (Janus kinase — Signal Transducer and Activator of Transcription) established a minimal, direct "membrane-to-nucleus" paradigm: ligand binding activates receptor-associated cytoplasmic Janus kinases (JAKs), which tyrosine-phosphorylate latent STAT transcription factors; phosphorylated STATs dimerize, enter the nucleus, bind specific DNA elements, and directly drive transcription. This replaced the assumption that every surface signal must pass through a long relay cascade before reaching genes.

Key chain of discovery (verified from public sources):

- **Andrew Wilks (Australia)** used PCR-based screening in 1989–1991 to clone two novel non-receptor protein-tyrosine kinases with a recognizable kinase domain plus a second, kinase-like (pseudokinase) domain; he named them JAK1 and JAK2 after the two-faced Roman god Janus. TYK2 was cloned around 1990 (Firmbach-Kraft/Krolewski); JAK3 was cloned in 1994.
- **Velazquez, Fellous, Stark and Pellegrini (1992)** used IFN-resistant mutant cell lines and genetic complementation to identify TYK2 as an essential component of the IFN-alpha/beta response, linking a JAK to cytokine signaling.
- **Müller et al. (1993)** showed that IFN-alpha signaling requires JAK1 and TYK2 to phosphorylate STAT1 and STAT2, while IFN-gamma signaling requires JAK1 and JAK2 to phosphorylate STAT1.
- The **Darnell lab** purified the IFN-stimulated ISGF3 complex (STAT1, STAT2, IRF9) and showed its components are tyrosine-phosphorylated on activation.
- **Darnell, Kerr and Stark (Science 264, 1415–1421, 1994)** consolidated these results into the JAK-STAT pathway as a general membrane-to-nucleus signaling paradigm.

## 2. Open Statement (candidate)

A formally stated, still-open framing for this topic (kept as a Lean stub in `Topic.lean`):

> *For a cytokine receptor lacking an intrinsic kinase domain, the ligand-triggered association and trans-phosphorylation of receptor-bound JAKs, the tyrosine phosphorylation and dimerization of latent STATs, and their nuclear binding to specific response elements constitute a direct, self-contained membrane-to-nucleus signaling module.*

This repository does not prove this statement; `Topic.lean` only carries a `True` placeholder with `sorry`.

## 3. Expected Contribution

- A canonical, compact model of how extracellular polypeptide signals reach genes without a long intermediate cascade.
- A unifying framework across interferons, interleukins, hematopoietic growth factors and hormone receptors.
- A direct bench-to-bedside bridge: constitutive pathway activation drives disease, and small-molecule JAK inhibitors (jakinibs) target it.

## 4. Disease Connection and Translation

- **JAK2 V617F (2005):** four independent groups (Baxter, James, Kralovics, Levine) reported an activating valine-to-phenylalanine substitution at codon 617 in the JH2 pseudokinase domain of JAK2 in classic Philadelphia-negative myeloproliferative neoplasms — present in roughly 90–95% of polycythemia vera and about half of essential thrombocythemia and primary myelofibrosis — causing constitutive JAK-STAT activation.
- **JAK inhibitors (jakinibs):** ruxolitinib (JAK1/JAK2) was the first approved JAK inhibitor, approved by the FDA in 2011 for myelofibrosis; tofacitinib (JAK1/JAK3) was approved in 2012 for rheumatoid arthritis, with later agents (baricitinib, upadacitinib) extending use to psoriasis, psoriatic arthritis, ulcerative colitis and alopecia areata.

## 5. Limitations and Risks

- JAK-STAT is one of several parallel cytokine-signaling routes; crosstalk with MAPK, PI3K/AKT and NF-kB is essential and not captured by the simple linear model.
- JAK inhibitors are not curative for myelofibrosis, do not reverse bone-marrow fibrosis, and carry infection and thrombosis warnings; benefit is symptomatic rather than clonal eradication.
- The pathway evolved as a paradigm but its non-canonical STAT functions (mitochondrial respiration, chromatin) and negative regulation (SOCS, PTPs) are still actively debated.
- Historical credit is distributed across Wilks, Darnell, Stark/Kerr, Ihle and many laboratories; a single-laureate attribution would be misleading.

## 6. Distinction from Already Covered Topics

- Distinct from **cGAS-STING** (cytosolic DNA innate immune sensing), **Th17/IL-17** (lineage differentiation), and **anti-TNF** (cytokine-protein blockade): JAK-STAT is the receptor-proximal direct signal-transduction module itself.
- Avoids already-awarded work: 1989 src oncogene tyrosine kinase, 2018 immune-checkpoint therapy, 2025 Treg/peripheral tolerance, 2026 optogenetics, 2023 mRNA nucleoside modification.

## 7. References

1. Darnell JE Jr, Kerr IM, Stark GR. **Jak-STAT pathways and transcriptional activation in response to IFNs and other extracellular signaling proteins.** *Science* 264, 1415–1421 (1994). DOI: 10.1126/science.8197455. https://www.science.org/doi/10.1126/science.8197455
2. Phillips RK, Yu W, Chou H, Yano K, Gadina M, Sartorelli V, Horvath CJ, Darnell JE Jr, Stark GR, O'Shea JJ. **The JAK-STAT pathway at 30: Much learned, much more to do.** *Cell* (2022). PMC9815833. https://pmc.ncbi.nlm.nih.gov/articles/PMC9815833/
3. Stark GR, Darnell JE Jr. **The JAK-STAT Pathway at Twenty.** *Immunity* (2012). (historical account of the Darnell and Stark/Kerr labs).
4. Rockefeller University. **Lasker Award Honors Rockefeller University's James Darnell** (2002 Albert Lasker Basic Medical Research Award for the JAK-STAT pathway). https://www.rockefeller.edu/news/3966-lasker-award-honors-rockefeller-universitys-james-darnell/
5. New England / Nature Reviews Drug Discovery. **Myelofibrosis: JAK2 V617F and ruxolitinib (JAK1/2 inhibitor).** http://www.nature.com/articles/nrd3652.pdf
6. NHMRC (Australia). **Professor Andrew Wilks: discovering JAK1/JAK2 and the momelotinib target.** https://www.nhmrc.gov.au/about-us/news-centre/speaking-of-science/discovering-breakthrough-fight-against-cancer-professor-andrew-wilks
7. JAK2 V617F 2005 discovery groups: Baxter EJ, James C, Kralovics R, Levine RL et al. (Philadelphia-negative MPN, 2005).

## 8. Repository Structure

```
.
├── README.md          # Chinese abstract
├── README.en.md       # This English abstract (aligned section by section)
├── Topic.lean         # Lean 4 open-problem stub (namespace NobelDaily, sorry)
├── lakefile.toml      # Build config; lib name NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md       # 0.1.0 initial bilingual entry
```

## 9. License

Licensed under the Apache License 2.0 (Apache-2.0). See the repository root for the conventional notice.
