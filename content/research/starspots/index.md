---

title: "Starspot Inference Using Light Curve Inversion Techniques"
summary: "Investigating the limits of light-curve inversion using 1,000 synthetic stellar light curves to determine which physical properties can be reliably recovered from photometric observations."
date: 2023-08-01
featured: true
weight: 10
authors:
  - admin

card_label: "Inverse Problems"

tags:
  - "Inverse Problems"
  - "Light-Curve Inversion"
  - "Time-Series Analysis"
  - "Scientific Computing"
image:
  preview_only: true
---

**Project context:** M.S. thesis research · American Museum of Natural History and the CUNY Graduate Center · Advisor: [Lucy Lu](https://astronomy.osu.edu/people/lu.3234) · Aug 2023 – Sep 2025

## Overview

Can the surface of a star be reconstructed uniquely from its observed brightness over time?

Most stars cannot be spatially resolved, requiring astronomers to infer their surface properties indirectly from photometric observations. As a star rotates, surface features such as starspots produce variations in its observed brightness.

Reconstructing a two-dimensional surface from a one-dimensional light curve is an ill-posed inverse problem. Different surface configurations can produce nearly identical observations, making it difficult to determine which inferred properties are physically meaningful.

My M.S. thesis investigated the limits of this reconstruction and identified which stellar properties could be recovered reliably despite these degeneracies.

## My Contributions

- Developed Python workflows to analyze 1,000 synthetic light curves of stars with evolving starspot distributions.
- Implemented and compared two approaches to light-curve inversion using `starry` and `fleck`.
- Evaluated parameter recovery across variations in photometric noise, stellar inclination, and starspot configuration.
- Investigated degeneracies by comparing reconstructed surface maps that produced similar light-curve fits.
- Quantified relationships between simulated stellar activity, photometric variability, and spherical-harmonic power.

## Methods

### Forward Modeling

Synthetic light curves generated with `butterpy` provided a controlled dataset with known underlying stellar properties and evolving starspot distributions. This allowed the inferred properties to be compared directly against the simulation inputs.

### Inverse Modeling

I compared two representations of stellar surface structure:

- **Spherical-harmonic modeling (`starry`):** Represents the stellar surface brightness distribution as a weighted combination of spherical harmonics.
- **Discrete spot modeling (`fleck`):** Represents individual starspots as circular features with specified physical and geometric parameters.

Comparing these approaches allowed me to investigate how the choice of surface representation affects the interpretation of an inferred solution.

### Model Validation

I evaluated the recovery of stellar rotation, magnetic activity indicators, and surface structure across the simulated population.

The analysis examined both the agreement between modeled and simulated light curves and the extent to which reconstructed surface properties corresponded to the underlying physical configurations.

## Key Results

- **Stellar rotation:** Both inversion methods reliably recovered stellar rotation in the tested cases.
- **Surface reconstruction:** Substantially different surface maps could reproduce similar light curves, demonstrating that individual spot locations, sizes, and shapes were not uniquely constrained.
- **Starspot evolution:** Neither method consistently reproduced changes in light-curve amplitude associated with evolving starspots.
- **Stellar activity:** Greater simulated activity was associated with stronger photometric variability and increased power in higher-order spherical harmonics.

These results demonstrate that useful physical information can be recovered from an underdetermined inverse problem even when the underlying spatial configuration cannot be uniquely reconstructed.

![Relationship between simulated stellar activity and spherical-harmonic power.](activity-harmonic-power.png)

*Higher activity levels generally require greater power in higher-order spherical harmonics, providing a statistical connection between the inversion output and stellar magnetic activity.*

## Limitations

In the synthetic tests, I could compare each reconstructed map with the known input surface. For an observed star, agreement with the light curve alone cannot establish that the inferred spots occupy the correct locations. I therefore interpret the harmonic power as a statistical indicator of activity in these simulations.

## Research Outputs

{{< button text="Read Thesis" url="https://academicworks.cuny.edu/gc_etds/6480/" />}}
{{< button text="Watch Thesis Talk" url="/events/2025-06-10-talk-6/" />}}
