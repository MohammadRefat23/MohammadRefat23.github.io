---

title: "Stellar Spectroscopy and Chemical Abundance Analysis"
summary: "Developing and validating a spectroscopic analysis workflow for stellar parameter estimation and chemical-abundance measurements using high-resolution observations of red giants."
date: 2018-08-01
featured: true
weight: 40
authors:
  - admin

card_label: "Parameter Inference"

tags:
  - "Stellar Spectroscopy"
  - "Chemical Abundances"
  - "Scientific Computing"
  - "Data Analysis"
image:
  preview_only: true
---

**Project context:** AstroCom NYC Scholar · American Museum of Natural History · Advisor: [Allyson Sheffield](https://commons.gc.cuny.edu/members/asheffield/) · Aug 2018 – May 2020

## Overview

The chemical composition of a star preserves information about the environment in which it formed. Measuring these chemical signatures requires accurate estimates of stellar atmospheric parameters and elemental abundances.

In this project, I developed and validated a computational workflow for analyzing high-resolution spectra of red giants near the interface between the Galactic disk and halo. The objective was to establish a reliable procedure for subsequent chemical-tagging studies.

## My Contributions

- Developed a spectroscopic analysis workflow using Spectroscopy Made Harder (SMHr).
- Processed and normalized high-resolution echelle spectra.
- Measured absorption-line equivalent widths to determine elemental abundances.
- Iteratively estimated stellar atmospheric parameters using stellar-atmosphere models.
- Evaluated the accuracy of the workflow against published measurements of the benchmark red giant Arcturus.

## Methods

### Spectral Analysis

I normalized observed spectra to establish a consistent continuum and measured the equivalent widths of individual absorption lines.

These measurements provided the observational constraints needed to estimate elemental abundances and characterize the stellar atmosphere.

### Iterative Parameter Estimation

I iteratively adjusted stellar atmospheric parameters to obtain a consistent solution for effective temperature, surface gravity, and metallicity.

The resulting parameters were compared against independently published measurements to evaluate the accuracy of the analysis procedure.

## Key Results

The analysis of Arcturus produced the following atmospheric parameters:

| Parameter | Derived Value |
| :--- | ---: |
| Effective temperature | 4300 K |
| Surface gravity (log g) | 1.6 |
| Metallicity ([Fe/H]) | −0.65 dex |

All three parameters agreed with published measurements within their reported uncertainties.

The recovered effective temperature and metallicity were within 50 K and 0.07 dex of the reference values, respectively.

These results established a proof of concept for applying the workflow to a broader sample of red giants for chemical-tagging studies.

![Comparison between the stellar parameters derived for Arcturus and published literature values.](arcturus-results.png)

*Comparison of the atmospheric parameters derived for Arcturus using SMHr with published reference measurements. Agreement within the reported uncertainties supports the accuracy of the spectroscopic analysis workflow.*

## Limitations

The agreement with reference values for Arcturus tests the workflow at one point in stellar parameter space. It leaves open how accurately the same procedure recovers parameters for other red giants. That would require testing additional benchmark stars spanning a range of temperatures, surface gravities, and metallicities.

## Research Outputs

{{< button text="Watch Research Talk" url="/events/2019-07-31-talk-2/" />}}