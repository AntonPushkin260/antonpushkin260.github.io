---
layout: post
title: "FwCC v3.0 released"
date: 2026-12-30
tags: [release, fwcc]
description: "FwCC is out: a modular, pip-installable pipeline for FRB–galaxy cross-correlation. Current version 3.0.0 (beta)."
---

**FwCC v3.0** is released today — the first public version of the FRB–w
Cross-Correlation pipeline, following the [roadmap]({{ site.baseurl }}/blog/2026/roadmap-to-fwcc-v3-0-0/).
The current version on PyPI is **3.0.0**.

FwCC measures the angular cross-correlation between the extragalactic FRB
dispersion-measure field and foreground galaxy overdensity maps, without
assigning point redshifts to individual bursts. It builds an event-weighted DM
map, estimates pseudo-Cℓ spectra with NaMaster, compresses a spatial jackknife
covariance via PCA, and evaluates a covariance-marginalised Sellentin–Heavens
likelihood. The ensemble FRB redshift distribution is computed probabilistically
and precomputed on a cosmological parameter grid; the host-DM distribution is
calibrated from localised anchor FRBs.

### What's new

- **Modular API and PyPI packaging.** `pip install fwcc`, with submodules for
  maps, spectra, covariance and likelihood.
- **Command-line interface.** `fwcc run`, `fwcc mocks`, `fwcc foregrounds`.
- **Shared caching.** N(z), P(k) and jackknife ensembles are computed once and
  reused across runs — changing likelihood settings no longer recomputes the
  cosmological grid.
- **Foreground systematics.** Switchable NE2001 / YMW16 Galactic electron-density
  models via `pygedm`.
- **Diagnostics.** Prior-to-posterior compression, boundary pile-up checks and an
  amplitude test reported alongside every run.
- **Mocks and tests.** A 3D Gaussian box mock generator and a regression test
  suite, including a first-principles check of the DM kernel.

### Install

`pymaster` has no binary wheels on PyPI; install it from conda-forge, where the
distribution is named `namaster`:

```bash
conda create -n fwcc python=3.11 -y
conda activate fwcc
conda install -c conda-forge namaster pyccl healpy -y
pip install fwcc
fwcc run --base-dir ./data --cache-dir ~/fwcc_cache --out results
