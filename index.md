---
layout: home
permalink: /
hero_lede: >-
  Building open-source infrastructure for computational economics — from raw
  data acquisition to model-ready analysis.
hero_links:
  - label: GitHub
    url: https://github.com/nikhilxsunder
  - label: toros-dev
    url: https://toros-dev.github.io/
  - label: PyPI
    url: https://pypi.org/user/nikhil.sunder
  - label: ORCID
    url: https://orcid.org/0009-0007-3323-1760
  - label: LinkedIn
    url: https://www.linkedin.com/in/nikhil-sunder
---

I am an undergraduate in Quantitative Economics &amp; Finance at the [University of Miami Herbert Business School](https://www.mbs.miami.edu), a Research Fellow at the [Intelligent Computer Systems Research Institute](https://www.herbert.miami.edu/faculty-research/research-labs-centers-institutes/icsri/index.html), and founder of [toros-dev](https://toros-dev.github.io/). My work sits at the intersection of econometrics, machine learning, and research-grade software engineering: I build the data infrastructure that quantitative research depends on, and I use it to study non-stationary dynamics and monetary policy.

The through-line is a single stack. **Acquisition** libraries pull economic and disclosure data from primary sources. **Representation** layers turn that data into typed, validated structures. A **data layer** gathers the clients under one import. **Modeling** libraries, linear and neural, sit on top of a **numerical engine** published as its own distribution. The top-level packages are released as durable, documented, independently useful artifacts rather than as research code.

---

### Software

Production Python packages on PyPI and conda-forge, built to a consistent standard: full type coverage, strict sync/async parity, defensive validation, OpenSSF Best Practices certification, and archived releases with citable DOIs. `cultivars-data` and `cultivars-engine` are component distributions of cultivars, early in their `0.0.x` series and working toward that standard.

| Project | Role in the stack | Status |
|---|---|---|
| [`fedfred`](https://github.com/nikhilxsunder/fedfred) | FRED / ALFRED / GeoFRED / FRASER client | Released |
| [`edgar-sec`](https://github.com/toros-dev/edgar-sec) | SEC EDGAR REST API client | Released |
| [`toros`](https://github.com/toros-dev/toros) | Self-validating financial data representation | In development |
| [`cultivars-data`](https://github.com/nikhilxsunder/cultivars-data) | Data layer: provider clients under one import | Early release (0.0.x) |
| [`cultivars-engine`](https://github.com/nikhilxsunder/cultivars-engine) | Numerical engine behind cultivars | Early release (0.0.x) |
| [`cultivars`](https://github.com/nikhilxsunder/cultivars) | Time series econometrics: ARIMA to state space, VAR, Bayesian and spectral methods | Pre-release |
| [`ns-sdn`](https://github.com/nikhilxsunder/ns-sdn) | Neural spectral state-space architecture | Released |

[**See all projects →**](/development/)

---

### Research

Current work centers on state-space models, spectral decomposition, and reinforcement learning for monetary policy.

- **NS-SDN** — a neural state-space architecture that decomposes non-stationary time series into a time-varying trend plus adaptive spectral components, published at [FLAIRS-39](https://journals.flvc.org/FLAIRS/article/view/141588) with a follow-up published at [IEEE-ORSS 2026](https://ieeexplore.ieee.org/document/11684282).
- **Autonomous Fed** — reframing monetary policy as a control problem, benchmarking an RL agent against Hinterlang &amp; Tänzer (Bundesbank DP 51/2021) across linear TVP-SVAR and nonlinear NSSM environments.

[**Read the papers →**](/research/)

---

### Affiliations

[**ICSRI · toros-dev →**](/affiliations/) &nbsp;·&nbsp; [**Press &amp; coverage →**](/press/) &nbsp;·&nbsp; [**About me →**](/about/)

---

[Get in touch](mailto:nsunder724@gmail.com){: .btn }
