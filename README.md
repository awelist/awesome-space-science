# Awesome Space Science



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

## Table of Contents

- [Astrophysics & Astronomy Toolkits](#astrophysics-astronomy-toolkits)
- [Astrodynamics & Orbital Mechanics](#astrodynamics-orbital-mechanics)
- [Space Weather & Solar Physics](#space-weather-solar-physics)
- [Astronomical Archives & Open Datasets](#astronomical-archives-open-datasets)
  - [Sky Surveys & Catalog Archives](#sky-surveys-catalog-archives)
  - [Solar System & Ephemeris Data](#solar-system-ephemeris-data)
- [Visualization & Simulation Engines](#visualization-simulation-engines)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

> A curated list of resources for space science, astronomy, astrophysics, orbital mechanics, space weather, astrodynamics toolkits, and open astronomical datasets.

Space science encompasses computational astrophysics, orbital trajectory simulation, planetary observation data pipelines, and deep-space astronomy. By unifying open APIs, specialized Python libraries, and high-precision ephemeris engines, software developers and research scientists can model $N$-body gravitational interactions, analyze stellar spectra, and monitor solar wind telemetry. This list is intended for astrophysicists, aerospace software engineers, orbital analysts, and space data scientists.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Astrophysics & Astronomy Toolkits

Core programming libraries, spectral processing engines, and FITS file parsers used across modern computational astronomy.

- [Astropy](https://github.com/astropy/astropy) — Core Python package providing fundamental data structures for astronomy, including celestial coordinates, FITS file I/O, and physical units.
- [SunPy](https://github.com/sunpy/sunpy) — Open-source Python library designed for solar physics research, data acquisition, and solar image processing.
- [PentaPy / AstroPy Ecosystem](https://github.com/astropy) — Ecosystem of specialized packages for stellar modeling, photometry, and astronomical data reduction.
- [Healpy](https://github.com/healpy/healpy) — Python wrapper for HEALPix (Hierarchical Equal Area isoLatitude Pixelisation) handling spherical spatial discretization and cosmic microwave background maps.
- [Gradients / GALFIT](https://users.obs.carnegiescience.edu/peng/work/galfit/galfit.html) — Structural analysis code for fitting 2D light profiles of galaxies in digital sky images.

## Astrodynamics & Orbital Mechanics

Libraries, orbit propagation solvers, and SPICE ephemeris kernels for computing spacecraft and satellite trajectories.

- [Orekit](https://github.com/CS-SI/Orekit) — Low-level, high-performance space flight dynamics library written in Java providing orbit propagation, attitude, and maneuver modeling.
- [Poliastro](https://github.com/poliastro/poliastro) — Open-source Python collection of analytical and numerical engines for astrodynamics and orbital mechanics.
- [SPICE Toolkit (NAIF)](https://naif.jpl.nasa.gov/naif/toolkit.html) — NASA NAIF information system providing C, Fortran, and Python libraries to calculate spacecraft trajectory and geometry data.
- [Celestrak Tools](https://celestrak.org/) — Reference data feeds and algorithmic utilities for parsing NORAD Two-Line Element (TLE) sets and satellite orbits.
- [Rebound](https://github.com/hannorein/rebound) — Multi-purpose $N$-body integrator written in C and Python for simulating gravitational particle motion and planetary dynamics.

## Space Weather & Solar Physics

Telemetry models, magnetospheric boundary calculators, and solar irradiance analytics engines.

- [SpacePy](https://github.com/spacepy/spacepy) — Python package for space science research supporting magnetospheric physics, particle drift, and solar activity indices.
- [PyTplot](https://github.com/MAVENSDC/pytplot) — Time-series visualization and manipulation library tailored for satellite telemetry and magnetospheric data.
- [Kamodo](https://github.com/CCMC-COSMOS/Kamodo) — CCMC functional API for accessing, interpolating, and visualizing space weather data models.
- [Geopack](https://github.com/tsyganenko/geopack) — Fortran and Python software libraries for calculating geomagnetic field lines and solar magnetospheric coordinate transformations.

## Astronomical Archives & Open Datasets

Federated database portals, mission archive APIs, and deep-space catalog repositories.

### Sky Surveys & Catalog Archives

- [SIMBAD Database API](https://simbad.u-strasbg.fr/simbad/) — Identifications, measurements, and bibliographic records for astronomical objects beyond the Solar System.
- [VizieR Service](https://vizier.cds.unistra.fr/) — Standardized access library to thousands of published astronomical catalogs and observational data tables.
- [NASA High Energy Astrophysics Science Archive (HEASARC)](https://heasarc.gsfc.nasa.gov/) — Primary NASA data archive for X-ray, gamma-ray, and cosmic microwave background observations.
- [Mikulski Archive for Space Telescopes (MAST)](https://archive.stsci.edu/) — NASA archive providing optical, ultraviolet, and near-IR datasets from Hubble, JWST, and Kepler missions.

### Solar System & Ephemeris Data

- [NASA JPL HORIZONS](https://ssd.jpl.nasa.gov/horizons/) — High-precision ephemeris computation system for Solar System planets, moons, asteroids, and comets.
- [IAU Minor Planet Center (MPC)](https://www.minorplanetcenter.net/) — Official organization responsible for collecting and processing observational data regarding asteroids, comets, and outer satellites.

## Visualization & Simulation Engines

3D rendering tools, interactive sky maps, and spatial simulators designed for astronomical visualization.

- [Gaia Sky](https://github.com/mastroserio/gaiasky) — Real-time 3D astronomy visualization software developed for ESA's Gaia mission dataset.
- [Celestia](https://github.com/CelestiaProject/Celestia) — Real-time 3D space simulation enabling interactive navigation across stellar systems and space probe trajectories.
- [Stellarium](https://github.com/Stellarium/stellarium) — Open-source planetarium renderer showing an accurate, 3D sky view in real time.
- [KStars](https://github.com/KDE/kstars) — Desktop astronomy visualization software featuring graphical night sky simulations, observing planners, and telescope controls.

## Related Awesome Lists

- [Awesome Biology](https://github.com/brandonhimpfen/awesome-biology) — Computational biology, bioinformatics pipelines, sequence alignment tools, and molecular network engines.
- [Awesome Geospatial & GIS](https://github.com/brandonhimpfen/awesome-geospatial-gis) — Geographic Information Systems, spatial databases, and web mapping frameworks.
- [Awesome Open Data](https://github.com/brandonhimpfen/awesome-open-data) — Open public datasets, scientific archives, and metadata directories.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Best practices, licensing standards, and community management frameworks for open projects.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
