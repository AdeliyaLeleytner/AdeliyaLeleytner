### Adeliya Leleytner

**ML Research Engineer — Scientific Foundation Models · Uncertainty & OOD Evaluation · Diffusion/GPU Systems**  
`Syntelly / IITP RAS` · Previously `Xlabs`, `BostonGene` · Relocating to Zurich, Switzerland (H1 2027) · Open to EMEA / London / Amsterdam / Cambridge

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-0D4F6B?style=flat-square)](https://scholar.google.com/citations?user=FnmZ8GMAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8214--2496-0D4F6B?style=flat-square)](https://orcid.org/0009-0001-8214-2496)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adeliya_Leleytner-0D4F6B?style=flat-square)](https://www.linkedin.com/in/adeliya-leleytner/)
[![Email](https://img.shields.io/badge/Email-a.leleytner%40gmail.com-4A5568?style=flat-square)](mailto:a.leleytner@gmail.com)

---

I build and audit scientific ML systems across **3D molecular/protein models, uncertainty-calibrated experimental design, scientific agents, and GPU inference/training optimization**—focusing on out-of-distribution generalization, tail-safe screening under distribution shift, and leak-free evaluation suites.

- **NeurIPS 2026 (3×):** First author at **ML4Molecules** ([OpenReview](https://openreview.net/forum?id=OybOV6ZeaV)) · Co-author at **FLMSec** (threshold calibration & Jacobian-space readouts, [OpenReview](https://openreview.net/forum?id=sbBp0RRmwE)) & **PALM** ([OpenReview](https://openreview.net/forum?id=szk8H0hUaC))
- **Preprints & Journals:** *Journal of Cheminformatics* (under review, [Research Square](https://doi.org/10.21203/rs.3.rs-11529558/v1)) · *Neural Networks* (under review, first-author Adam optimizer-state compression on Qwen3-4B) · *Molecular Diversity* (2026, [DOI](https://doi.org/10.1007/s11030-026-11529-y)) · *Annals of Oncology* (ESMO 2024 / JSMO 2025 first author, [DOI](https://doi.org/10.1016/j.annonc.2024.08.1183))
- **Systems & Tooling:** Accelerated **FLUX** diffusion inference **2.8×** (`torch.compile`, FP8, dynamic shapes) with `<3%` hot-swappable multi-LoRA serving (Xlabs); built **3 containerized scientific MCP servers (38 tools)** for multi-agent chemistry workflows ([`chemagents`](https://github.com/chemagents/tox-antitargets-mcp-server))

---

### Selected Repositories

| Repository | Focus | Key Result / Artifact |
|---|---|---|
| [**`screen-dont-swap`**](https://github.com/AdeliyaLeleytner/screen-dont-swap) | Multi-fidelity 3D oracle screening & disagreement audits | **2.4×–4.0× GPU speedup** on live 3D ESMFold & ESM-2 650M at 94–100% top-48 recall; minimax 16-well audit cuts worst-case regret 27.6 → 4.0 hits ([Zenodo](https://doi.org/10.5281/zenodo.24709010)) |
| [**`mannich-conformal-bo`**](https://github.com/AdeliyaLeleytner/mannich-conformal-bo) | Shift-aware conformal transfer BO for asymmetric catalysis | Leave-one-research-group-out (81 groups) validation, decoupled $(w_{\text{ee}}, w_{\text{yield}})$ conformal gating under OOD shift, and multi-objective EHVI over 4,015 reactions |
| [**`affinity-target-selection`**](https://github.com/AdeliyaLeleytner/affinity-target-selection) | 3D co-folding (`Boltz-2`) & binding-panel OOD transfer | When virtual affinity panels transfer to held-out targets vs. collapse to library baselines ([Research Square DOI](https://doi.org/10.21203/rs.3.rs-11529558/v1)) |
| [**`beyond-rmse-revision`**](https://github.com/AdeliyaLeleytner/beyond-rmse-revision) | Data curation audit & uncertainty-calibrated QSAR | Audited 12,584 compound–ADMET records, fixed 1,678 misaligned joins, and shipped conformal D-MPNN, ChemBERTa & CatBoost pipelines under scaffold/Butina splits |
| [**`vina-score-spectral-concentration`**](https://github.com/AdeliyaLeleytner/vina-score-spectral-concentration) | Physics-simulator spectral diagnostics & audit CLI | Library-conditional target correlation analysis across 12.6k × 44 and 260k × 58 docking panels + reproducible CLI ([Zenodo](https://doi.org/10.5281/zenodo.21874630)) |
| [**`chemagents/tox-antitargets-mcp-server`**](https://github.com/chemagents/tox-antitargets-mcp-server) | Scientific MCP agents & reproducible chemistry tools | Containerized MCP servers (38 tools: descriptors, applicability domain, clustering, safety panels) with Docker & automated tests ([`mannich-mcp`](https://github.com/chemagents/mannich-mcp-server)) |
| [**`zero-to-cdd-foundations`**](https://github.com/AdeliyaLeleytner/zero-to-cdd-foundations) | Open computational chemistry curriculum | Bilingual (EN/RU) foundations of molecular modeling, binding physics, and practical ML with automated Python checks |

---

*Core stack:* `Python` · `PyTorch (torch.compile, FP8, LoRA)` · `JAX` · `Conformal Prediction & Bayesian Optimization (EHVI)` · `Boltz-2 / ESMFold / ESM-2 / D-MPNN` · `RDKit` · `MCP / Docker / CI`
