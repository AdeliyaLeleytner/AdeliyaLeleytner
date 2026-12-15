### Adeliya Leleytner

**ML Research Engineer — QSAR/ADMET & Large-Scale Chemical Data · Agents for Synthetic Chemistry & Catalysis BO · RL Post-Training for Chemical Models**  
`Syntelly / IITP RAS` · Previously `Xlabs`, `BostonGene` · Relocating to Zurich, Switzerland (H1 2027) · Open to EMEA / London / Amsterdam / Cambridge

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-0D4F6B?style=flat-square)](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8214--2496-0D4F6B?style=flat-square)](https://orcid.org/0009-0001-8214-2496)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adeliya_Leleytner-0D4F6B?style=flat-square)](https://www.linkedin.com/in/adeliya-leleytner/)
[![Email](https://img.shields.io/badge/Email-a.leleytner%40gmail.com-4A5568?style=flat-square)](mailto:a.leleytner@gmail.com)

---

I build molecular ML models, large-scale chemical datasets, agentic tools for synthetic chemists, and post-training pipelines for chemical models—combining practical cheminformatics and assay hygiene with rigorous out-of-distribution evaluation.

- **QSAR/ADMET & Large-Scale Chemical Data:** Classical-to-deep property modeling (`CatBoost`, `SVR/KRR`, multi-task `Chemprop` D-MPNN, `CheMeleon`, `ChemBERTa`, `TabPFN v2`; top ~15–16 blind OpenADMET CYP at `0.4155`). Curated a private **~1M-compound, 11.5M-record** dataset (**180+ ML tasks**, in preparation) covering ADMET, **460k thermophysics/physchem records** ($T_m, T_b, T_c$, solubility, $\Delta H_{\text{vap}}$), **~70k PFAS**, and **212k QM cross-links** under zero-leakage Murcko-scaffold splits.
- **Agents for Synthetic Chemistry & Catalysis BO:** Co-developed **CoScientist**, a multi-agent chemistry assistant (`Google ADK`, `Qdrant` hybrid RAG over MCP tools, sandboxed code execution) supporting retrosynthesis planning, PDF/figure reaction OCR, docking, molecule generation, and AutoML property prediction, backed by **4 containerized chemistry MCP servers (38 validated tools)** ([`chem-repro-suite`](https://github.com/chemagents/chem-repro-suite)). Built decoupled conformal multi-objective BO (`2D MC-EHVI`) for asymmetric **Mannich catalysis** over **4,015 reactions (81 research groups, LORGO splits)**.
- **Co-Folding Selectivity & RL Post-Training *(current focus)*:** Built a **54-cohort (50 post-2024), 91-protein, ~403.5k interval-censored contrast** selectivity benchmark auditing `Boltz-2`, `Nesso-1`, `GNINA`, and `Vina` (81k 3D poses, 4-layer `Boltz-2` probing). Currently developing **RL post-training of co-folding models (`Boltz-2`)** for molecular selectivity.
- **Publications & Systems:** **NeurIPS 2026 (3×)** — 1st author at **ML4Molecules** ([OpenReview](https://openreview.net/forum?id=OybOV6ZeaV)), co-1st author at **FLMSec** ([OpenReview](https://openreview.net/forum?id=sbBp0RRmwE)), co-author at **PALM** ([OpenReview](https://openreview.net/forum?id=szk8H0hUaC)); [Research Square preprint](https://doi.org/10.21203/rs.3.rs-11529558/v1) (2026); *Molecular Diversity* (2026, [DOI](https://doi.org/10.1007/s11030-026-11529-y)); *Annals of Oncology* (ESMO 2024 / JSMO 2025 1st author, [DOI](https://doi.org/10.1016/j.annonc.2024.08.1183)). Previously accelerated **FLUX** diffusion **2.8×** (`torch.compile`, FP8) with `<3%` multi-LoRA serving at Xlabs.

---

### Selected Repositories

| Repository | Focus | Key Result / Artifact |
|---|---|---|
| [**`beyond-rmse-revision`**](https://github.com/AdeliyaLeleytner/beyond-rmse-revision) | ADMET data curation & uncertainty-calibrated QSAR | Audited 12,584 ADMET records, fixed 1,678 misaligned joins, and shipped conformal `Chemprop` D-MPNN, `ChemBERTa` & `CatBoost` pipelines under scaffold/Butina splits |
| [**`mannich-conformal-bo`**](https://github.com/AdeliyaLeleytner/mannich-conformal-bo) | Conformal Bayesian optimization for asymmetric catalysis | Leave-one-research-group-out (81 groups) validation, decoupled conformal gating under OOD shift, and multi-objective EHVI over 4,015 Mannich reactions (vs. Merck `BayBE` & `TabPFN v2`) |
| [**`chemagents/chem-repro-suite`**](https://github.com/chemagents/chem-repro-suite) | Chemistry MCP runtime & CoScientist tools | Shared scientific MCP runtime + 4 containerized chemistry servers (38 validated tools: descriptors, applicability domain, catalysis, safety panels — [`tox-antitargets`](https://github.com/chemagents/tox-antitargets-mcp-server), [`mannich`](https://github.com/chemagents/mannich-mcp-server)) |
| [**`affinity-target-selection`**](https://github.com/AdeliyaLeleytner/affinity-target-selection) | 3D co-folding (`Boltz-2`) & held-out selectivity transfer | Audits when virtual affinity panels transfer to held-out targets vs. collapse to library baselines ([Research Square DOI](https://doi.org/10.21203/rs.3.rs-11529558/v1)) |
| [**`screen-dont-swap`**](https://github.com/AdeliyaLeleytner/screen-dont-swap) | Multi-fidelity 3D oracle screening (`ML4Molecules @ NeurIPS 2026`) | **2.4×–4.0× GPU speedup** on live 3D `ESMFold` & `ESM-2 650M` at 94–100% top-48 recall; minimax 16-well audit cuts worst-case regret 27.6 → 4.0 hits ([Zenodo](https://doi.org/10.5281/zenodo.24709010)) |
| [**`vina-score-spectral-concentration`**](https://github.com/AdeliyaLeleytner/vina-score-spectral-concentration) | Docking spectral diagnostics & audit CLI | Library-conditional target correlation analysis across 12.6k × 44 and 260k × 58 docking panels + reproducible CLI ([Zenodo](https://doi.org/10.5281/zenodo.21874630)) |
| [**`zero-to-cdd-foundations`**](https://github.com/AdeliyaLeleytner/zero-to-cdd-foundations) | Open computational chemistry curriculum | Bilingual (EN/RU) foundations of molecular modeling, binding physics, and practical ML with automated Python checks |

---

*Core stack:* `Python` · `PyTorch (torch.compile, FP8, LoRA)` · `JAX` · `RL Post-Training` · `Chemprop (D-MPNN) / ChemBERTa / CatBoost / TabPFN v2` · `Boltz-2 / ESMFold / RDKit` · `Bayesian Optimization (MC-EHVI, BayBE)` · `Google ADK / Qdrant RAG / MCP / Docker`
