### Adeliya Leleytner

**ML Research Engineer — QSAR/ADMET & Large-Scale Chemical Data · Agents for Synthetic Chemistry & Catalysis BO · RL Post-Training for Chemical Models**  
`Syntelly` · Ex-`Xlabs`, `BostonGene` · Relocating to Zurich (H1 2027) · Open to EMEA / London / Amsterdam / Cambridge

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-0D4F6B?style=flat-square)](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8214--2496-0D4F6B?style=flat-square)](https://orcid.org/0009-0001-8214-2496)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adeliya_Leleytner-0D4F6B?style=flat-square)](https://www.linkedin.com/in/adeliya-leleytner/)
[![Email](https://img.shields.io/badge/Email-a.leleytner%40gmail.com-4A5568?style=flat-square)](mailto:a.leleytner@gmail.com)

---

- **QSAR/ADMET & Chemical Data:** Classical-to-deep property modeling (`CatBoost`, `SVR/KRR` → multi-task `Chemprop` D-MPNN, `ChemBERTa`, `TabPFN v2`). Curated a private **~1M-compound, 11.5M-record** dataset (**180+ ML tasks**, in preparation): ADMET, **460k thermophysics/physchem** ($T_m, T_b, T_c$, solubility, $\Delta H_{\text{vap}}$), **~70k PFAS**, and **212k QM cross-links**.
- **Synthetic Chemistry Agents & Catalysis BO:** Co-developed **CoScientist** (`Google ADK`, `Qdrant` RAG over MCP tools: retrosynthesis, PDF/figure reaction OCR, docking, AutoML) + **4 chemistry MCP servers (38 tools)** ([`chem-repro-suite`](https://github.com/chemagents/chem-repro-suite)). Conformal multi-objective BO for asymmetric **Mannich catalysis** (**4,015 reactions, 81 groups**).
- **Co-Folding Selectivity & RL Post-Training *(current focus)*:** Built a **54-cohort / 91-protein / ~403.5k-contrast** selectivity benchmark (`Boltz-2`, `Nesso-1`, `GNINA`, `Vina`, 81k 3D poses); currently developing **RL post-training of `Boltz-2`** for molecular selectivity.
- **Selected Papers & Systems:** [Research Square preprint](https://doi.org/10.21203/rs.3.rs-11529558/v1) (1st author, 2026) · *Molecular Diversity* (2026, [DOI](https://doi.org/10.1007/s11030-026-11529-y)) · **ML4Molecules @ NeurIPS 2026** (1st author, [OpenReview](https://openreview.net/forum?id=OybOV6ZeaV)) · full list on [Google Scholar](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en). Previously accelerated **FLUX** diffusion **2.8×** (`torch.compile`, FP8, `<3%` multi-LoRA) at Xlabs.

---

### Selected Repositories

| Repository | Focus |
|---|---|
| [**`beyond-rmse-revision`**](https://github.com/AdeliyaLeleytner/beyond-rmse-revision) | ADMET data audit (1,678 fixed joins) & conformal QSAR (`Chemprop` D-MPNN, `ChemBERTa`, `CatBoost`) |
| [**`mannich-conformal-bo`**](https://github.com/AdeliyaLeleytner/mannich-conformal-bo) | Shift-aware conformal multi-objective BO (2D MC-EHVI) for asymmetric Mannich catalysis (4,015 reactions, 81 groups) |
| [**`chemagents/chem-repro-suite`**](https://github.com/chemagents/chem-repro-suite) | Containerized chemistry MCP runtime + 4 servers / 38 tools ([`tox-antitargets`](https://github.com/chemagents/tox-antitargets-mcp-server), [`mannich`](https://github.com/chemagents/mannich-mcp-server)) |
| [**`affinity-target-selection`**](https://github.com/AdeliyaLeleytner/affinity-target-selection) | 3D co-folding (`Boltz-2`) & virtual affinity panel transfer to held-out targets ([Research Square](https://doi.org/10.21203/rs.3.rs-11529558/v1)) |
| [**`vina-score-spectral-concentration`**](https://github.com/AdeliyaLeleytner/vina-score-spectral-concentration) | Spectral diagnostics & audit CLI across 12.6k × 44 and 260k × 58 docking panels ([Zenodo](https://doi.org/10.5281/zenodo.21874630)) |
| [**`zero-to-cdd-foundations`**](https://github.com/AdeliyaLeleytner/zero-to-cdd-foundations) | Bilingual (EN/RU) open course on computational drug discovery & molecular ML |

*Stack:* `Python` · `PyTorch (torch.compile, FP8, LoRA)` · `JAX` · `RL Post-Training` · `Chemprop / ChemBERTa / CatBoost / TabPFN v2` · `Boltz-2 / RDKit` · `BayBE / Conformal BO` · `Google ADK / Qdrant / MCP / Docker`
