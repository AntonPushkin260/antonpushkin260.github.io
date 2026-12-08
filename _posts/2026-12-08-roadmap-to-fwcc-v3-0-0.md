---
layout: post
title: "Roadmap to FwCC v3.0.0: Modular Architecture and Enhanced Cosmological Inference"
date: 2026-12-08
description: Announcing the upcoming major release of the FwCC pipeline, featuring PyPI packaging, modular API, and optimized systematics control for future FRB surveys.
tags: [cosmology, frb, open-science, software]
categories: [blog, updates, code]
---

As 2026 draws to a close, I am preparing for a significant milestone in my research infrastructure: the release of **FwCC (FRB–$w$ Cross-Correlation) pipeline v3.0.0** by the end of December. 

The current iteration of the pipeline has successfully processed 4,450 FRBs from CHIME/FRB Catalogue 2 cross-correlated with DESI DR1 tracers, yielding constraints on the dark energy equation-of-state parameter ($w$) and the ionised baryon fraction ($f_{\text{IGM}}$) consistent with $\Lambda$CDM. However, as the field moves toward next-generation surveys (DESI DR2, DSA-2000, and eventually SKA), the software architecture must evolve to handle increased data volume, complex systematics, and broader community adoption.

Version 3.0.0 represents a transition from a research script to a robust, community-ready scientific library. Below is an overview of the core improvements included in this release.

### 1. Modular API and PyPI Packaging
The monolithic structure of previous versions has been refactored into distinct, interoperable modules:
- `fwcc.maps`: Event-weighted dispersion measure (DM) map construction and HEALPix handling.
- `fwcc.spectra`: Pseudo-$C_\ell$ estimation and mode-coupling correction via `NaMaster`.
- `fwcc.covariance`: Jackknife covariance estimation with PCA compression to mitigate noise in low-sample regimes.
- `fwcc.likelihood`: Covariance-marginalised Sellentin–Heavens likelihood for robust Bayesian parameter inference.

The pipeline will be distributed via PyPI (`pip install fwcc`), significantly lowering the barrier to entry for other researchers wishing to apply cross-correlation methods to sparse astronomical datasets.

### 2. Enhanced Systematics Control
v3.0.0 introduces refined handling of dominant systematics:
- **Foreground Models:** Streamlined switching and comparative analysis between NE2001 and YMW16 Galactic electron density models to quantify foreground-induced biases.
- **Host DM Priors:** Updated probabilistic modeling of $\text{DM}_{\text{host}}$ dispersion ($\sigma \sim 40\text{--}100 \text{ pc cm}^{-3}$), calibrated against the growing sample of $\sim$26 localized FRBs with secure spectroscopic redshifts.

### 3. Performance and Scalability
To prepare for datasets an order of magnitude larger than CHIME, the cosmology-dependent $N(z)$ precomputation has been optimized. The 3D grid evaluation over $(w, \Omega_m, f_{\text{IGM}})$ now utilizes cached interpolation.

### 4. Documentation and Reproducibility
Open science requires more than just public code; it requires accessibility. The v3.0.0 release will be accompanied by:
- Comprehensive Sphinx-generated API documentation.
- A suite of Jupyter Notebook tutorials, including an end-to-end walkthrough of the pipeline's validation on 3D Gaussian matter field mock catalogues.
- A command-line interface (CLI) for standard workflows, allowing users to run the pipeline from raw catalogues to posterior distributions with minimal configuration.

### Looking Ahead

The release of FwCC v3.0.0 is not an endpoint, but a foundation. In 2027, the focus will shift to integrating explicit circumgalactic medium (CGM) and halo gas profiles into the forward model, and adapting the pipeline for the specific selection functions of upcoming facilities.


### Resources

- **GitHub Repository:** [Github](https://github.com/AntonPushkin260/fwcc-analysis)
- **Data and Pipeline DOI:** [Zenodo](https://doi.org/10.5281/zenodo.22725659)

If you are working on FRB cosmology, large-scale structure, or computational astrophysics and are interested in testing the new API or collaborating on future extensions, please feel free to reach out via email or GitHub.
