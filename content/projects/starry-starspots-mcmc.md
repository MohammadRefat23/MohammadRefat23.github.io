---
title: "MCMC Fitting of Starspot Parameters"
summary: Using Markov chain Monte Carlo sampling to infer starspot properties from synthetic photometric observations and investigate parameter degeneracies.
date: 2023-12-11
hide_date: true
project: true
stack:
  - Python
  - NumPy
  - starry
  - emcee
  - corner
repo_url: https://github.com/MohammadRefat23/StarryStarSpots_MCMC
tags:
  - Bayesian Inference
  - Inverse Problems
  - Course Project
card_label: Course Project
card_image: /media/starry-starspots-mcmc-card.png
card_image_alt: "Corner plot of posterior samples for starspot contrast and spot fraction, with the true values marked."
---

**Course:** Computation Methods in Physics  
**Institution:** The Graduate Center, CUNY  
**Semester:** Fall 2023

## Overview

Can the physical properties of a starspot be recovered from variations in a star's observed brightness?

For this graduate course project, I implemented a Bayesian parameter estimation workflow using Markov chain Monte Carlo (MCMC) sampling to investigate the relationship between starspot size, contrast, and photometric variability.

## Forward Model

I used `starry` to generate a synthetic rotational light curve for a stellar surface containing a single starspot.

The model contained two free parameters:

- **Spot contrast:** The brightness difference between the starspot and the surrounding stellar surface.
- **Spot size:** A dimensionless parameter controlling the angular radius of the starspot.

The remaining geometric parameters were held fixed, allowing me to investigate the relationship between these two quantities under controlled conditions.

## Bayesian Inference

I used the `emcee` ensemble sampler to estimate the joint posterior distribution of both parameters.

The log-likelihood was defined using the sum of squared residuals between the synthetic and modeled light curves:

$$
\ln \mathcal{L}(\theta)
= -\frac{1}{2}
\sum_{i=1}^{N}
\left[F_i - F_{\mathrm{model}}(t_i;\theta)\right]^2.
$$

Both parameters were assigned uniform priors between zero and one.

The sampling configuration consisted of:

- 2 free parameters
- 64 walkers
- 1,000 sampling steps per walker

After discarding burn-in samples, I visualized the joint and marginal posterior distributions using `corner` and compared them against the known simulation inputs.

## Results

![Corner plot of posterior samples for starspot contrast and spot fraction.](/media/starry-starspots-mcmc-card.png)

*Joint and marginal posterior distributions for starspot contrast and size. Blue lines indicate the true input parameters used to generate the synthetic light curve.*

The posterior distribution included the true input values and revealed a strong anti-correlation between spot contrast and size.

A smaller, darker starspot can produce photometric variability similar to that of a larger spot with lower contrast. Consequently, multiple combinations of these parameters can explain similar observations.

This project illustrated how posterior distributions can reveal parameter degeneracies that may be difficult to identify from a single best-fitting solution.

## Related Research

I subsequently investigated more general questions of parameter recovery and surface reconstruction in my [M.S. thesis on starspot inference](/research/starspots/).

This course project was conducted independently of the thesis analysis.

## Source Code

{{< button text="View Code on GitHub" url="https://github.com/MohammadRefat23/StarryStarSpots_MCMC" />}}