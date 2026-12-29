---
layout: post
title: "FwCC v3.0.0 — Release Tomorrow"
date: 2026-12-29
tags: [announcement, fwcc]
description: "A short announcement for the FwCC v3.0.0 release: tomorrow, December 30, 2026, sometime during the day (UTC+3)."
---

Tomorrow, **December 30, 2026**, sometime during the day (UTC+3), **FwCC v3.0.0** will be released — the first official release version of the FRB–galaxy cross-correlation pipeline, which I plan to distribute as a full-fledged PyPI package.

As announced in the [roadmap]({% post_url 2026-12-08-roadmap-to-fwcc-v3-0-0 %}), version v3.0.0 marks the transition from a monolithic script to a modular library. Key changes include:

- **Modular architecture.** The pipeline is split into submodules: `fwcc.maps`, `fwcc.spectra`, `fwcc.covariance`, `fwcc.likelihood`, and others. Installation via `pip install fwcc`.
- **CLI.** Commands such as `fwcc run`, `fwcc mocks`, and `fwcc foregrounds` for standard workflows.
- **Improved systematics control.** Switchable Galactic electron density models (NE2001 / YMW16) via `pygedm`.
- **Performance.** Optimized precomputation of $N(z)$ and $P(k)$ on the cosmological grid; caching of jackknife covariance between runs.
- **Documentation and reproducibility.** Sphinx API documentation, and Jupyter tutorials with end-to-end validation on Gaussian mocks.

Repository: [github.com/AntonPushkin260/fwcc-analysis](https://github.com/AntonPushkin260/fwcc-analysis). The PyPI package will be published in the coming days following the release.
