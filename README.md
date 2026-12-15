### Adeliya Leleytner

**ML Research Engineer — QSAR/ADMET & Chemical Data · Agents for Synthetic Chemistry & Catalysis BO · RL Post-Training for Chemical Models**  
`Syntelly` · Ex-`Xlabs`, `BostonGene` · Zurich (H1 2027) · Open to EMEA / London / Amsterdam / Cambridge

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-0B5ED7?style=flat-square)](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8214--2496-0B5ED7?style=flat-square)](https://orcid.org/0009-0001-8214-2496)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adeliya_Leleytner-0B5ED7?style=flat-square)](https://www.linkedin.com/in/adeliya-leleytner/)
[![Email](https://img.shields.io/badge/Email-a.leleytner%40gmail.com-4A5568?style=flat-square)](mailto:a.leleytner@gmail.com)

---

I work across chemical data, molecular modeling, and tools for synthetic chemists. I started in QSAR/ADMET and multi-omics, where noisy assays and broken joins led me to curate a **1M-compound chemical dataset** and strict out-of-distribution benchmarks. In parallel I co-built multi-agent tools and Bayesian optimization workflows for synthetic chemists. Right now I am focused on **RL post-training of chemical co-folding models (`Boltz-2`) for selectivity**.

- **1M-compound chemical dataset *(private, in preparation)*:** Curated ~1M unique compounds and 11.5M property/assay records across 180+ ML tasks—ADMET, 460k thermophysics measurements ($T_m, T_b, T_c$, solubility, $\Delta H_{\text{vap}}$), ~70k PFAS, and 212k QM cross-links—under zero-leakage Murcko-scaffold splits.
- **QSAR/ADMET modeling & data audit:** Classical-to-deep property models (`CatBoost`, `SVR/KRR` → multi-task `Chemprop` D-MPNN, `ChemBERTa`, `TabPFN v2`) with conformal intervals; audited 12,584 ADMET records and fixed 1,678 misaligned joins that flipped model rankings ([`beyond-rmse-revision`](https://github.com/AdeliyaLeleytner/beyond-rmse-revision)).
- **CoScientist & catalysis BO:** Co-developed a multi-agent assistant for synthetic chemists (`Google ADK`, `Qdrant` hybrid RAG, retrosynthesis, PDF/figure reaction OCR, docking, AutoML) — *my parts:* 4 containerized chemistry MCP servers (38 tools), RAG-routing audits, and E2E tests ([`chem-repro-suite`](https://github.com/chemagents/chem-repro-suite)). Built decoupled conformal multi-objective BO across 4,015 asymmetric Mannich reactions from 81 research groups ([`mannich-conformal-bo`](https://github.com/AdeliyaLeleytner/mannich-conformal-bo)).
- **Co-folding selectivity & RL post-training *(in progress)*:** Audited `Boltz-2`, `Nesso-1`, `GNINA`, and `Vina` across 54 cohorts (50 post-2024), 91 proteins, and ~403.5k contrasts (81k 3D poses); now running **RL post-training of `Boltz-2`** for selectivity. Previously cut **FLUX** diffusion inference **2.8×** (`torch.compile`, FP8, `<3%` multi-LoRA) at Xlabs.
- **Publications:** [Research Square preprint](https://doi.org/10.21203/rs.3.rs-11529558/v1) (1st author, 2026) · *Molecular Diversity* (2026, [DOI](https://doi.org/10.1007/s11030-026-11529-y)) · **ML4Molecules @ NeurIPS 2026** (1st author, [OpenReview](https://openreview.net/forum?id=OybOV6ZeaV)) · full list on [Google Scholar](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en).

---

### Selected Repositories

| Repository | Focus |
|---|---|
| [**`beyond-rmse-revision`**](https://github.com/AdeliyaLeleytner/beyond-rmse-revision) | ADMET data audit (1,678 fixed joins) & conformal QSAR (`Chemprop` D-MPNN, `ChemBERTa`, `CatBoost`) |
| [**`mannich-conformal-bo`**](https://github.com/AdeliyaLeleytner/mannich-conformal-bo) | Decoupled conformal multi-objective BO (2D MC-EHVI) for asymmetric Mannich catalysis (4,015 reactions, 81 groups) |
| [**`chemagents/chem-repro-suite`**](https://github.com/chemagents/chem-repro-suite) | Containerized chemistry MCP runtime + 4 servers / 38 tools ([`tox-antitargets`](https://github.com/chemagents/tox-antitargets-mcp-server), [`mannich`](https://github.com/chemagents/mannich-mcp-server)) |
| [**`affinity-target-selection`**](https://github.com/AdeliyaLeleytner/affinity-target-selection) | 3D co-folding (`Boltz-2`) & virtual affinity panel transfer to held-out targets ([Research Square](https://doi.org/10.21203/rs.3.rs-11529558/v1)) |
| [**`vina-score-spectral-concentration`**](https://github.com/AdeliyaLeleytner/vina-score-spectral-concentration) | Spectral diagnostics & audit CLI across 12.6k × 44 and 260k × 58 docking panels ([Zenodo](https://doi.org/10.5281/zenodo.21874630)) |
| [**`zero-to-cdd-foundations`**](https://github.com/AdeliyaLeleytner/zero-to-cdd-foundations) | Bilingual (EN/RU) open course on computational drug discovery & molecular ML |
