---
title: "Resolved Stellar Clusters: Probabilistic Membership Inference"
summary: "Developing and validating probabilistic methods for stellar-cluster membership inference using Gaussian mixture models and Gaia measurement uncertainties."
date: 2026-09-01
hide_date: true
featured: true
weight: 5
authors:
  - admin
card_label: "Ongoing Statistical Modeling"
card_placeholder: "Ongoing project"
tags:
  - "Statistical Inference"
  - "Scientific Computing"
  - "Stellar Clusters"
---

**Project context:** Volunteer Researcher · American Museum of Natural History · Advisor: [Dave Zurek](https://www.amnh.org/research/staff-directory/david-zurek) · Sep 2026 – present

## Overview

How reliably can individual stars be assigned to a stellar cluster when their measured motions are uncertain and overlap with those of unrelated field stars?

This project uses Gaia astrometry to estimate stellar-cluster membership probabilities through statistical mixture modeling. A central challenge is distinguishing genuine cluster structure from background contamination while accounting for differences in measurement precision between individual stars.

## My Contributions

- Audited and corrected statistical calculations in an existing Python implementation of probabilistic stellar-cluster membership inference.
- Incorporated individual proper-motion measurement uncertainties into the mixture-model likelihood.
- Investigated how constraints on the background covariance matrix affect the separation of cluster and field-star populations.
- Evaluated the behavior of the model when fitting multiple candidate cluster components.
- Developed diagnostic calculations and visualizations to examine membership probabilities, model assumptions, and the influence of measurement uncertainties.

## Methods

The model represents the observed proper-motion distribution as a mixture of Gaussian components corresponding to candidate stellar clusters and the surrounding field population.

An expectation–maximization (EM) algorithm estimates the parameters of each component. Individual measurement uncertainties are incorporated into the likelihood so that membership inference accounts for the precision of each observation.

My work focuses on the statistical implementation of this model, including covariance constraints, uncertainty propagation, and the interpretation of the resulting membership probabilities.

## Current Status

I am validating the corrected statistical implementation and investigating how measurement uncertainties and background-model assumptions affect membership estimates.

Quantitative validation results and scientific conclusions will be added as the project progresses.