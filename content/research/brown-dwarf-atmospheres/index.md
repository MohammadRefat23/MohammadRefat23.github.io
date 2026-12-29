---

title: "Mapping Brown Dwarf and Giant Exoplanet Atmospheres"
summary: "Investigating the origin of the Jhelum stellar stream through chemical-abundance analysis of APOGEE-2 spectra, with a subsequent reconstruction of the analysis using public astronomical catalogs."
date: 2021-05-01
featured: true
weight: 20
authors:
  - admin

card_label: "Spherical-Harmonic Modeling"

tags:
  - "Atmospheric Variability"
  - "Brown Dwarfs"
  - "Time-Series Analysis"
  - "Photometry"
image:
  preview_only: true
---

**Project context:** BDNYC Researcher · American Museum of Natural History · Advisor: [Johanna Vos](https://johannavos.github.io/) · May 2021 – Aug 2023

## Overview

Can the chemical composition and orbital properties of stars reveal the origin of a disrupted stellar system?

Stellar streams form when gravitational interactions disrupt globular clusters or dwarf galaxies, distributing their stars along extended orbital structures. These stars retain chemical signatures of their original environments, providing information about the assembly history of the Milky Way.

As part of the Sloan Digital Sky Survey Faculty and Student Team (SDSS FAST) program, I contributed to a collaborative investigation of the Jhelum stellar stream using high-resolution infrared spectroscopy from APOGEE-2 and astrometry from Gaia DR2.

The project resulted in a peer-reviewed publication in *The Astrophysical Journal* (2021), on which I am the third author.

## My Contributions

- Performed chemical-abundance analysis of APOGEE-2 observations across six fields targeting the Jhelum stellar stream.
- Compared elemental abundance ratios, including [Ca/Fe], [C/Fe], [Na/Fe], [Mg/Fe], and [Ni/Fe], as functions of stellar metallicity.
- Compared candidate stars with previously published high-resolution spectroscopic measurements of Jhelum members.
- Investigated chemical signatures associated with accreted stellar populations.
- Contributed to the interpretation of the chemical properties of a newly identified metal-poor Jhelum member.

## Methods

### Chemical-Abundance Analysis

I investigated the relationships between elemental abundance ratios and metallicity to characterize the chemical properties of candidate stream members.

Comparing multiple elements provided constraints on the chemical evolution of the disrupted progenitor and its relationship to other stellar populations in the Galactic halo.

### Collaborative Membership Analysis

The broader collaboration combined spectroscopic measurements, Gaia astrometry, red-giant selection, and Galactic-orbit calculations to identify candidate members and investigate their dynamical and chemical properties.

The analysis also examined whether the Jhelum stellar stream shared a common origin with the Gaia–Enceladus–Sausage merger population.

## Key Results

The published collaboration reported the following findings:

- **Candidate selection:** Seven stars from an initial sample of 289 APOGEE red giants exhibited astrometric properties consistent with the Jhelum stellar stream.
- **Member identification:** One new member was identified near the tip of the red giant branch, with a metallicity of [Fe/H] = −2.2.
- **Orbital properties:** The orbital properties of Jhelum stars were generally inconsistent with a shared origin with the selected Gaia–Enceladus–Sausage population.
- **Progenitor classification:** The observed chemical-abundance patterns favored an accreted dwarf-galaxy origin, although a globular-cluster origin could not be excluded.

![Spitzer light curve, fitted model, and reconstructed atmospheric map for 2M0030.](2mass0030-inversion.png)

*The inversion reproduced the overall variability of 2M0030 and recovered a large bright region that dominated the observed modulation.*

## Computational Significance

This project highlighted the importance of distinguishing between insufficient model complexity and limitations in the underlying physical assumptions.

A model with greater spatial resolution can represent more detailed atmospheric structure, but it cannot necessarily compensate for neglecting temporal evolution. This distinction informed my subsequent research into inverse problems and the reliability of physical parameter recovery.

## Scientific Software and Reproducibility

In 2026, I independently reconstructed the chemical-abundance component of this project as a documented and tested Python package using publicly available astronomical data.

The reconstructed workflow uses:

- **SDSS DR17:** Public APOGEE-2 spectroscopic measurements from the six Jhelum fields.
- **VizieR:** Published chemical-abundance measurements of Jhelum members from Ji et al. (2020).

The package implements data preparation, red-giant sample selection, chemical-abundance comparisons, and scientific visualization.

The original collaboration used an internal APOGEE dataset processed with an earlier version of the spectroscopic analysis pipeline. Because DR17 introduced updated processing and abundance measurements, this reconstruction provides a public-data reanalysis of my contribution. Numerical differences from the original publication are expected.

The source code, documentation, and tests are publicly available on GitHub.

## Research Outputs

{{< button text="View AAS Abstract" url="https://ui.adsabs.harvard.edu/abs/2022AAS...24021703R/abstract" />}}
{{< button text="View AAS Presentation" url="/events/2022-06-14-talk-5/" />}}
{{< button text="View Code" url="https://github.com/mohammadrefat23/StarryAtmospheres" />}}