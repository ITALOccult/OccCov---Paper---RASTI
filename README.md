# OccCov — End-to-End Covariance Realism for Stellar-Occultation Prediction

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![AstDyn](https://img.shields.io/badge/depends%20on-AstDyn-informational)](https://github.com/ITALOccult/AstDyn)
[![DOI](https://img.shields.io/badge/DOI-pending-lightgrey.svg)](#citation)

Paper package for **SCOPE** (*Shadow-path COvariance Prediction Engine*): a validated pipeline
that transports the full 6×6 orbital covariance to the occultation epoch using the analytical
State Transition Matrix (STM) of [AstDyn](https://github.com/ITALOccult/AstDyn), projects it onto
the plane of the sky together with the Gaia astrometric covariance of the occulted star, and
produces a **calibrated** cross-track (ground-path) and along-track (timing) uncertainty band.

> **Status:** in preparation — manuscript targeted at *RAS Techniques and Instruments* (RASTI).
> Results, DOI, and arXiv identifier will be added on submission.

---

## Scientific question

Amateur/semi-professional occultation predictions (Occult4, NIMA/Lucky Star, OccultWatcher) give
1σ bands tied to a single ephemeris provider's covariance, without a validated end-to-end
propagation or a diagnostic of when the linear-Gaussian assumption holds. This work asks a
**falsifiable** question:

> On an ensemble of *N* real events, is the fraction of observed chords falling within the
> predicted 1σ band statistically consistent with 68%?

Systematically too-narrow or too-wide bands *are* the result: they quantify the realism of the
prediction chain.

## Method in one glance

The pipeline (see `docs/piano_A.pdf` for the full derivation):

1. **Covariance transport** — `C_x(t) = Φ(t,t₀) · C_x(t₀) · Φᵀ`, with Φ from the AstDyn analytical
   STM under the **full force model** (N-body + J₂, optional non-grav).
2. **Plane-of-sky projection** — 2×6 projection Jacobian `H_proj = (1/ρ)[êα ; êδ]` maps the state
   covariance to the angular offset.
3. **Gaia star covariance** — the 5-parameter DR3 solution is propagated to the event epoch with
   `C_star = J_star · C₅ · J_starᵀ`; the proper-motion term (∝ Δt²) is typically dominant and the
   full 5×5 correlation structure is carried, not just the diagonal.
4. **Cross/along-track rotation** — `C_nt = R(θ) · C_ξ · R(θ)ᵀ`, giving cross-track σ (→ ground km)
   and along-track σ (→ timing s).
5. **Validation** — (a) Monte Carlo vs the linear ellipse with Gaussianity tests; (b) calibration
   against real chord outcomes with no hindsight leakage; (c) a regime map for where linearity breaks.

## Repository layout

```
OccCov---Paper---RASTI/
├── README.md
├── LICENSE
├── docs/
│   └── piano_A.pdf            # full mathematical derivation (projection module)
├── paper/                     # RASTI manuscript (scope_final.tex, scope.bib, rasti.cls/bst)
├── scope/                     # the SCOPE Python package (thin wrapper over AstDyn)
│   ├── transport.py           # STM covariance transport
│   ├── projection.py          # plane-of-sky + cross/along-track decomposition
│   ├── star.py                # Gaia DR3 5-parameter propagation & covariance
│   └── validation.py          # Monte Carlo + chord-calibration harness
├── scripts/
│   ├── run_event.py           # single-event prediction + band export
│   ├── run_montecarlo.py      # transport validation (Fig. 2)
│   └── run_calibration.py     # ensemble reliability diagram (Fig. 4)
├── data/
│   ├── events.csv             # curated event list (main-belt + NEO)
│   ├── gaia/                  # cached Gaia DR3 5-param solutions + covariances
│   └── chords/                # QC-filtered observed chords (GPS/NTP timing only)
├── figures/                   # generated figures
└── notebooks/                 # exploratory analysis
```

## Requirements

- [AstDyn](https://github.com/ITALOccult/AstDyn) (C++20 library with Python bindings) — provides the
  analytical STM and the full force model.
- Python ≥ 3.10 with `numpy`, `scipy`, `astropy`, `astroquery` (Gaia), `matplotlib`, `pandas`.
- Reference data: NASA/JPL Horizons (cross-check), Minor Planet Center astrometry, Gaia DR3.

```bash
git clone https://github.com/ITALOccult/OccCov---Paper---RASTI.git
cd OccCov---Paper---RASTI
pip install -e .
```

## Reproducing the results

```bash
# Single-event prediction: transported band + timing
python scripts/run_event.py --event data/events.csv --row <ID>

# Transport validation (STM vs Monte Carlo, N=10000)
python scripts/run_montecarlo.py --event <ID> --nsamples 10000

# Ensemble calibration (reliability diagram over all events)
python scripts/run_calibration.py --events data/events.csv --out figures/
```

## Data availability

All source code, benchmark scripts, and the data underlying the figures will be released with the
accepted manuscript. Third-party inputs (Gaia DR3, MPC astrometry, JPL Horizons) are retrieved from
their public services; the ITALOccult chord archive subset used for calibration is redistributed
here under the terms agreed with the network, filtered to GPS/NTP-timed chords only.

## Relationship to AstDyn

OccCov/SCOPE is an **application layer** on top of AstDyn: it does not reimplement the integrator or
the STM. AstDyn (Bigi 2025, [github.com/ITALOccult/AstDyn](https://github.com/ITALOccult/AstDyn))
provides the analytical STM introduced in the AAS integrator paper
([AAS---Paper---MNRAS](https://github.com/ITALOccult/AAS---Paper---MNRAS), RASTI-26-061); this
repository builds the covariance-realism pipeline for occultation prediction on that foundation.

## Citation

If you use this code or method, please cite (details to be finalized on acceptance):

```bibtex
@article{Bigi_OccCov_2026,
  author  = {Bigi, Michele},
  title   = {End-to-End Covariance Realism for Stellar-Occultation Prediction},
  journal = {RAS Techniques and Instruments},
  year    = {2026},
  note    = {in preparation},
  doi     = {pending}
}
```

Please also cite the underlying integrator and STM: Bigi (2025), *AstDyn*, and the AAS paper
(RASTI-26-061).

## Author

**Michele Bigi** — Gruppo Astrofili Massesi / ITALOccult Team, Massa, Italy
Fellow of the Royal Astronomical Society (FRAS)
`michele.bigi@italoccult.it`

## Acknowledgements

This research makes use of the NASA/JPL Horizons ephemeris service, data from the ESA *Gaia*
mission (processed by the *Gaia* Data Processing and Analysis Consortium), and observations
contributed by the ITALOccult network. The author thanks the ITALOccult observers whose chord
timings make the calibration test possible.

## License

Code released under the MIT License (see [`LICENSE`](LICENSE)). Manuscript text and figures are
© the author; observational data remain under their respective providers' terms.
# OccCov---Paper---RASTI
