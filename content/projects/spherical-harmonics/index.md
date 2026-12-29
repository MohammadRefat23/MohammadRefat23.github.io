---
title: Spherical Harmonics Explorer
summary: An interactive introduction to spherical harmonics and their application to stellar surface reconstruction and atmospheric mapping.
date: 2026-10-30
hide_date: true
project: true
stack:
  - Python
  - Manim
  - JavaScript
  - HTML Canvas
repo_url: https://github.com/MohammadRefat23/MohammadRefat23.github.io/blob/main/layouts/shortcodes/spherical-harmonics.html
project_url: /projects/spherical-harmonics/
tags:
  - Data Visualization
  - Interactive Tools
  - Scientific Computing
card_label: Research Visualization
card_image: /media/spherical-harmonics-card.jpg
card_image_alt: "Frame from the spherical-harmonics animation showing the l = 2, m = 2 harmonic."
---

Spherical harmonics are central to several of my research projects. I created this visualization to illustrate how they can be used to represent the surfaces of stars, brown dwarfs, and giant exoplanets.

## What Are Spherical Harmonics?

Much like Fourier series represent functions using combinations of sines and cosines, spherical harmonics represent functions defined on the surface of a sphere.

A surface brightness distribution can be expressed as

$$
f(\theta,\phi) =
\sum_{\ell=0}^{\infty}
\sum_{m=-\ell}^{\ell}
a_{\ell m}Y_{\ell}^{m}(\theta,\phi).
$$

Each spherical harmonic is characterized by two integers:

- **Degree (\(\ell\)):** Determines the angular complexity of the pattern.
- **Order (\(m\)):** Determines how the pattern varies around the sphere's axis.

The coefficients \(a_{\ell m}\) determine how strongly each pattern contributes to the resulting surface.

## Visualization

The following animation illustrates how spherical-harmonic patterns change with degree and order.

{{< site-video src="media/spherical-harmonics.mp4" label="Animation of spherical-harmonic surface patterns as degree and order change." >}}

## Interactive Explorer

Adjust the degree and order below to explore individual spherical harmonics. Drag the sphere to examine each pattern from different viewing angles.

{{< spherical-harmonics >}}

## How This Relates to My Research

As a star or brown dwarf rotates, different regions of its surface become visible. Variations in surface brightness produce changes in the total observed light, creating a light curve.

By combining spherical harmonics with different coefficients, we can construct surface brightness maps and calculate their corresponding light curves.

The inverse problem is to determine which combination of spherical harmonics could have produced an observed light curve. Multiple surface maps can produce nearly identical observations, making this reconstruction inherently challenging.

I investigated these problems in two research projects:

- [Starspot Inference Using Light Curve Inversion Techniques](/research/starspots/) — determining which stellar properties can be reliably recovered from photometric observations.
- [Mapping Brown Dwarf and Giant Exoplanet Atmospheres](/research/brown-dwarf-atmospheres/) — reconstructing atmospheric brightness distributions and investigating the effects of evolving cloud structures.

## Source Code

- [Interactive visualization](https://github.com/MohammadRefat23/MohammadRefat23.github.io/blob/main/layouts/shortcodes/spherical-harmonics.html)
- [Manim animation](https://github.com/MohammadRefat23/MohammadRefat23.github.io/blob/main/manim/spherical_harmonics.py)