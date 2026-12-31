---

title: "Mapping Brown Dwarf and Giant Exoplanet Atmospheres"
summary: "Testing spherical-harmonic atmospheric mapping against three-dimensional simulations and Spitzer observations to investigate the effects of model complexity and evolving cloud structures."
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

How accurately can atmospheric structure be reconstructed from the changing brightness of a rotating astronomical object?

Brown dwarfs and giant exoplanets exhibit photometric variability driven by heterogeneous atmospheric features, including evolving cloud structures. As these objects rotate, different regions of their atmospheres become visible, producing measurable variations in brightness.

This project investigated whether spherical-harmonic models could reconstruct large-scale atmospheric structure from time-series photometry and how the accuracy of these reconstructions depends on model complexity and atmospheric evolution.

## My Contributions

- Implemented Python-based atmospheric mapping workflows using `starry`.
- Tested light-curve inversion against synthetic observations generated from three-dimensional atmospheric circulation simulations.
- Compared reconstructions across different spherical-harmonic degrees to evaluate the relationship between model complexity and reconstruction quality.
- Applied the inversion framework to published Spitzer observations of two brown dwarfs.
- Investigated the limitations of static atmospheric models when applied to evolving photometric variability.

## Methods

### Spherical-Harmonic Modeling

I represented atmospheric brightness distributions using spherical harmonics, allowing spatial features of different characteristic scales to be modeled by varying the maximum harmonic degree.

Increasing the harmonic degree introduces additional spatial degrees of freedom. I compared models of varying complexity to determine how much spatial detail was necessary to reproduce the observed variability.

For an interactive introduction to this representation, see my [Spherical Harmonics Explorer](/projects/spherical-harmonics/).

### Synthetic Data Validation

Synthetic light curves generated from three-dimensional atmospheric circulation simulations provided a controlled environment for evaluating the inversion framework.

I compared reconstructed brightness distributions and modeled light curves across different harmonic degrees to assess which features could be recovered reliably.

### Observational Application

I applied the same framework to 20-hour Spitzer observations of two brown dwarfs:

- 2MASS J0030300−145033 (2M0030)
- 2MASS J06420559+4101599 (2M0642)

These observations allowed me to evaluate how well a static brightness distribution could describe atmospheric variability over multiple rotations.

## Key Results

- **Model complexity:** A maximum spherical-harmonic degree of \(l=5\) was sufficient to reproduce the principal features of the synthetic light curves.
- **Atmospheric reconstruction:** The model reproduced the overall variability of 2M0030 and inferred a dominant bright atmospheric region.
- **Temporal evolution:** The static model performed substantially worse for 2M0642, whose light curve evolved during the observation.
- **Model limitations:** Increasing spatial complexity alone could not account for the effects of atmospheric evolution, motivating rotation-by-rotation analysis.

![Spitzer light curve, fitted model, and reconstructed atmospheric map for 2M0030.](2mass0030-inversion.png)

*The inversion reproduced the overall variability of 2M0030 and recovered a large bright region that dominated the observed modulation.*

## Limitations

The static map assumes that atmospheric features persist throughout the observation. At a given rotational phase, the model predicts the same brightness on every rotation. For 2M0642, a map fitted across the full observation can therefore obscure changes between rotations.

## Computational Significance

This project highlighted the importance of distinguishing between insufficient model complexity and limitations in the underlying physical assumptions.

A model with greater spatial resolution can represent more detailed atmospheric structure, but it cannot necessarily compensate for neglecting temporal evolution. This distinction informed my subsequent research into inverse problems and the reliability of physical parameter recovery.

## Research Outputs

{{< button text="View AAS Abstract" url="https://ui.adsabs.harvard.edu/abs/2022AAS...24021703R/abstract" />}}
{{< button text="View AAS Presentation" url="/events/2022-06-14-talk-5/" />}}
{{< button text="View Code" url="https://github.com/mohammadrefat23/StarryAtmospheres" />}}