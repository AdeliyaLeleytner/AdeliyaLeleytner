### Adeliya Leleytner

**ML Research Engineer — QSAR/ADMET & Chemical Data · Agents for Synthetic Chemistry & Catalysis BO · RL Post-Training for Chemical Models**  
`Syntelly` · Ex-`Xlabs`, `BostonGene` · Zurich (H1 2027) · Open to EMEA / London / Amsterdam / Cambridge

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-0B5ED7?style=flat-square)](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8214--2496-0B5ED7?style=flat-square)](https://orcid.org/0009-0001-8214-2496)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adeliya_Leleytner-0B5ED7?style=flat-square)](https://www.linkedin.com/in/adeliya-leleytner/)
[![Email](https://img.shields.io/badge/Email-a.leleytner%40gmail.com-4A5568?style=flat-square)](mailto:a.leleytner@gmail.com)

---

ML Research Engineer at Syntelly working on chemical data, molecular modeling, and tools for synthetic chemists. I started in QSAR/ADMET and multi-omics, where noisy assays and broken joins pushed me to curate a **1M-compound chemical dataset** and improve molecular property prediction by **10–15%**. In parallel I co-built multi-agent tools and Bayesian optimization workflows for synthetic chemists. Right now I am focused on **RL post-training of chemical co-folding models (`Boltz-2`) for selectivity**.

- **Property prediction (QSAR/ADMET):** Improved molecular property prediction by 10–15% over the 2024 baseline using leak-free splits, multi-task neural and boosted ensembles (`CatBoost`, `Chemprop`, `ChemBERTa`), and conformal calibration; fixed 1,678 misaligned ADMET records that had flipped model rankings ([`beyond-rmse-revision`](https://github.com/AdeliyaLeleytner/beyond-rmse-revision)).
- **Large-scale chemical dataset:** Curated ~1M unique compounds and 11.5M property/assay records across 180+ ML tasks—covering ADMET, 460k physical-chemistry and thermophysics measurements, ~70k PFAS molecules, and 212k quantum-chemistry links—with leak-free splits.
- **CoScientist & catalysis BO:** Co-developed a multi-agent chemistry assistant with RAG-based MCP tool routing and sandboxed code execution for retrosynthesis, forward reaction prediction, PDF/figure structure OCR, docking, and flow-reactor synthesis workflows; evaluated on `Terminal-Bench Science` ([`chem-repro-suite`](https://github.com/chemagents/chem-repro-suite)). Built a multi-objective Bayesian optimizer for asymmetric Mannich synthesis (4,015 reactions across 81 groups) that reaches 94% of the Pareto optimum in 5 experiments and holds up under yield inversion ([`mannich-conformal-bo`](https://github.com/AdeliyaLeleytner/mannich-conformal-bo)).
- **Co-folding selectivity & RL post-training *(current focus)*:** Built a 54-cohort selectivity benchmark (~403k contrasts, 81k 3D poses) where classical Vina beat neural GNINA by 11 pp on identical `Boltz-2` poses; now running **RL post-training on `Boltz-2`** for selectivity. Previously cut **FLUX** diffusion inference **2.8×** (`torch.compile`, FP8, `<3%` multi-LoRA) at Xlabs.
- **Publications:** [Research Square preprint](https://doi.org/10.21203/rs.3.rs-11529558/v1) (1st author, 2026) · *Molecular Diversity* (2026, [DOI](https://doi.org/10.1007/s11030-026-11529-y)) · **ML4Molecules @ NeurIPS 2026** (1st author, [OpenReview](https://openreview.net/forum?id=OybOV6ZeaV)) · full list on [Google Scholar](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en).

---

### Selected Repositories

| Repository | Focus |
|---|---|
| [**`beyond-rmse-revision`**](https://github.com/AdeliyaLeleytner/beyond-rmse-revision) | ADMET data audit (1,678 fixed joins) & conformal QSAR (`Chemprop`, `ChemBERTa`, `CatBoost`) |
| [**`mannich-conformal-bo`**](https://github.com/AdeliyaLeleytner/mannich-conformal-bo) | Multi-objective Bayesian optimization for asymmetric Mannich synthesis (4,015 reactions, 81 groups) |
| [**`chemagents/chem-repro-suite`**](https://github.com/chemagents/chem-repro-suite) | Containerized chemistry MCP runtime & servers ([`tox-antitargets`](https://github.com/chemagents/tox-antitargets-mcp-server), [`mannich`](https://github.com/chemagents/mannich-mcp-server)) |
| [**`affinity-target-selection`**](https://github.com/AdeliyaLeleytner/affinity-target-selection) | 3D co-folding (`Boltz-2`) & virtual affinity panel transfer to held-out targets ([Research Square](https://doi.org/10.21203/rs.3.rs-11529558/v1)) |
| [**`vina-score-spectral-concentration`**](https://github.com/AdeliyaLeleytner/vina-score-spectral-concentration) | Spectral diagnostics & audit CLI across 12.6k × 44 and 260k × 58 docking panels ([Zenodo](https://doi.org/10.5281/zenodo.21874630)) |
| [**`zero-to-cdd-foundations`**](https://github.com/AdeliyaLeleytner/zero-to-cdd-foundations) | Bilingual (EN/RU) open course on computational drug discovery & molecular ML |
