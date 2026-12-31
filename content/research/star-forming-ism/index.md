---

title: "Two-Point Statistics in the Star-Forming Interstellar Medium"
summary: "Computing two-point spatial correlation functions from magnetohydrodynamic simulations to characterize chemical inhomogeneity, turbulent mixing, and the evolution of characteristic length scales."
featured: true
weight: 50
authors:
  - admin

card_label: "Spatial Statistics"

tags:
  - "Interstellar Medium"
  - "Star Formation"
  - "Scientific Computing"
  - "Data Visualization"
image:
  preview_only: true
date: 2018-06-01
---

**Project context:** AstroCom NYC Scholar · Flatiron Institute, Center for Computational Astrophysics · Advisor: [Chang-Goo Kim](https://collaborate.princeton.edu/en/persons/changgoo-kim/) · Jun – Aug 2018

## Overview

How far apart can two regions of a turbulent physical system be while retaining correlated chemical properties?

In the interstellar medium, supernovae introduce localized concentrations of heavy elements, while turbulent gas motions redistribute these elements over time. The competition between enrichment and mixing determines the spatial distribution of chemical abundances in star-forming gas.

Understanding these characteristic scales is important for chemical tagging, a technique that uses stellar chemical abundances to identify stars that may have formed together.

In this project, I analyzed metallicity fluctuations in TIGRESS magnetohydrodynamic simulations to quantify the spatial coherence of chemical structure and investigate its temporal evolution.

<video controls playsinline muted loop aria-label="Animation of the TIGRESS metallicity fluctuation map (left) and its spatial correlation curve (right) as the simulation evolves." style="width: 100%; border-radius: 0.5rem;">
  <source src="PlotFluct.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>

*The simulation shows metallicity fluctuations evolving as supernovae inject metals and turbulence redistributes them through the interstellar medium.*

## My Contributions

- Developed Python routines to process and analyze numerical simulation data from TIGRESS.
- Implemented two-point spatial correlation functions to quantify the spatial coherence of metallicity fluctuations.
- Extracted characteristic correlation lengths from individual simulation snapshots.
- Tracked the temporal evolution of chemical inhomogeneity across the simulated system.
- Compared characteristic correlation lengths with supernova rates and turbulent gas velocity dispersions.
- Produced scientific visualizations of evolving metallicity distributions and spatial correlations.

## Methods

### Numerical Simulation Data

The TIGRESS simulations model the star-forming interstellar medium using magnetohydrodynamics, self-gravity, Galactic shear, star formation, and supernova feedback.

I analyzed simulation snapshots containing spatially distributed metallicity measurements to investigate how chemical structure evolved under the combined effects of localized enrichment and turbulent transport.

### Two-Point Spatial Correlations

I computed a two-point correlation function to measure how the similarity between metallicity fluctuations changed with spatial separation.

A characteristic length scale was defined as the separation at which the normalized correlation function decreased to one-half of its zero-separation value:

$$
C(r_{1/2}) = \frac{1}{2}C(0).
$$

Measuring this quantity across successive simulation snapshots allowed me to characterize the temporal evolution of chemical inhomogeneity.

### Turbulent Mixing Timescale

I estimated the characteristic turbulent mixing timescale using the dimensional relation

$$
t_{\mathrm{mix}} \sim \frac{L}{v_{\mathrm{turb}}},
$$

where \(L\) is a characteristic spatial scale and \(v_{\mathrm{turb}}\) is the turbulent gas velocity.

Using a representative length scale of approximately 100 pc and a turbulent velocity of 10 km/s yields a mixing timescale of approximately 10 Myr.

## Key Results

- **Characteristic length scale:** The metallicity half-correlation length averaged approximately \(120 \pm 25\) pc over the analyzed simulation interval.
- **Spatial decorrelation:** Metallicity correlations approached zero at separations of approximately 300 pc.
- **Mixing timescale:** Dimensional analysis yielded a characteristic turbulent mixing timescale of approximately 10 Myr.
- **Temporal evolution:** The half-correlation length fluctuated throughout the simulation as the metallicity distribution evolved.
- **Physical correlations:** The initial analysis revealed no clear direct relationship between the half-correlation length, supernova rate, and turbulent velocity dispersion.

These findings motivated further investigation of the time-dependent relationship between localized enrichment and turbulent mixing.

![Evolution of the metallicity half-correlation length in the TIGRESS simulation.](correlation-length.png)

*The characteristic scale at which the metallicity correlation falls to one-half fluctuates around approximately \(120 \pm 25\) pc.*

## Limitations

The half-correlation length describes the spatial pattern of metallicity over the simulated interval. The 10 Myr mixing time comes from dimensional analysis. Measuring how quickly an enrichment event disperses would require tracking its evolution directly.

## Computational Significance

This project introduced me to the use of spatial statistics for extracting characteristic physical scales from numerical simulations.

Two-point correlation functions provide a general framework for quantifying spatial organization in physical systems. Related methods are used to investigate structural correlations in liquids, molecular organization, phase separation, and other phenomena in condensed matter and soft matter physics.

## Scientific Software

I subsequently reconstructed the original analysis as a documented Python 3 repository containing computational routines for spatial correlation analysis, characteristic length-scale extraction, and scientific visualization.

The repository includes a synthetic demonstration of the analysis workflow that can be run independently of the original TIGRESS simulation data.

## Research Outputs

{{< button text="View Research Talk" url="/events/2018-08-02-talk-1/" />}}
{{< button text="View Project Repository" url="https://github.com/MohammadRefat23/tigress-metallicity-correlations" />}}
