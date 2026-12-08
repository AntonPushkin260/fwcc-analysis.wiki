Welcome to the fwcc-analysis wiki!

# FwCC — FRB–w Cross-Correlation Pipeline

**FwCC** is an end-to-end analysis pipeline for measuring the angular cross-correlation between the extragalactic Fast Radio Burst (FRB) dispersion measure (DM) field and foreground galaxy overdensity maps, without assigning point redshifts to individual bursts. The pipeline is designed for cosmological inference of the dark energy equation-of-state parameter *w* and the ionised intergalactic baryon fraction *f*_IGM.

The current release (v2.0) applies the FwCC framework to 4,450 FRBs from the CHIME/FRB Catalogue 2 and outriggers, cross-correlated with DESI DR1 Bright Galaxy Survey (BGS) and Luminous Red Galaxy (LRG) tracers.

This software accompanies the manuscript:

> *"FwCC: An FRB–Galaxy Cross-Correlation Pipeline and its Application to CHIME/FRB and DESI DR1"*
> Anton Pushkin — submitted to *Monthly Notices of the Royal Astronomical Society* (MNRAS), December 2026.

Software release archived on Zenodo: [10.5281/zenodo.22725659](https://doi.org/10.5281/zenodo.22725659)

---

## Current Status

| Component | Status |
|-----------|--------|
| Pipeline v2.0 (complete rewrite) | Released |
| CHIME/FRB Catalogue 2 + Outriggers (4,450 FRBs) | Integrated |
| DESI DR1 BGS and LRG tracers | Integrated |
| Host-DM calibration (26 anchor FRBs) | Implemented |
| Sellentin–Heavens likelihood | Implemented |
| PCA-compressed jackknife covariance | Implemented |
| Geometric blinding procedure | Implemented |
| Mock-catalogue validation | Complete |
| MNRAS submission | Submitted, December 2026 |
| arXiv preprint (astro-ph.CO) | Pending |
| PyPI package (`pip install fwcc`) | In development |

---

## Roadmap

### v2.0 — Current Release (September 2026)

- Physically correct event-weighted DM map construction (filling-factor treatment)
- Article-matched angular scale cuts (0.37° < θ < 1.46°)
- Cosmology-dependent *N*(*z*) on a 3D grid with trilinear interpolation
- PCA-compressed spatial jackknife covariance
- DESI DR1 galaxy tracers (BGS + LRG)
- Full Sellentin–Heavens covariance-marginalised likelihood
- Null tests (DM-scrambling, scale-cut robustness, amplitude test Â)

### v3.0 — Planned (Q4 2026)

- PyPI distribution: `pip install fwcc` for one-command installation
- Modular API: clean separation of map construction, pseudo-*C*_ℓ estimation, and MCMC inference
- CLI interface for common analysis workflows
- Extended tracer support: built-in loaders for DESI DR2, Euclid, and Rubin/LSST galaxy catalogues
- Forward modelling: explicit CGM and halo gas profiles
- Full Sphinx-based API documentation with Jupyter notebook tutorials
- CI/CD: automated testing via GitHub Actions

---

## Wiki Contents

| Page | Description |
|------|-------------|
| [Home](Home) | Overview, status, and roadmap |
| [Installation](Installation) | Requirements, cloning, and environment setup |
| [Input Data](Input-Data) | Required data products and their sources |
| [Pipeline Walkthrough](Pipeline-Walkthrough) | Step-by-step execution of the two-stage inference |
| [Output](Output) | Structure and interpretation of `output_FwCC/` |
| [Key Equations and Formalism](Key-Equations-and-Formalism) | Event-weighted maps, pseudo-*C*_ℓ, likelihood |
| [Systematic Checks](Systematic-Checks) | Null tests, blinding, and robustness checks |
| [FAQ](FAQ) | Frequently asked questions and troubleshooting |
| [Citation and License](Citation-and-License) | BibTeX entries and licensing terms |