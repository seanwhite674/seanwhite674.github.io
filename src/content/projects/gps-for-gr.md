---
title: "Gaussian Process Regression for Gravitational Waves"
date: "2025-04-01"
description: "Heteroscedastic Gaussian Process surrogates and MCMC hyperparameter UQ for predicting gravitational-wave waveform mismatches — UCD B.Sc. Thesis (First-Class Honours)."
external_url: "https://github.com/seanwhite674/GPs-for-GR"
image: "/images/gps-for-gr.png"
tags:
  - "Gaussian Processes"
  - "Uncertainty Quantification"
  - "Scientific ML"
  - "Python"
---

## Overview

Undergraduate dissertation completed as part of my B.Sc. in Applied and Computational Mathematics at University College Dublin (**First-Class Honours**, supervised by Dr Sarp Akçay). Uses **Gaussian Process Regression (GPR)** to predict waveform mismatches between the analytical gravitational-wave model **SEOBNRv5PHM** and Numerical Relativity surrogate **NRSur7dq4** across binary black hole parameter space — providing smooth, uncertainty-aware surrogates without costly new NR runs.

## Highlights

- **Systematic model benchmark:** Evaluated **32 GPR configurations** across kernels (RBF, Matérn, Rational Quadratic, Laplacian) and noise assumptions (homoscedastic vs. heteroscedastic) using 10-fold cross-validation over 1,000 mismatch points in a reduced 4-D parameter space.
- **Strong hold-out accuracy:** The best heteroscedastic additive **RBF + Matérn** model achieves $R^2 = 0.991$, `RMSE = 0.034`, `MAE = 0.020`, and Pearson $r = 0.996$ on the unseen 10% test set.
- **Hyperparameter uncertainty:** Applied **MCMC** posterior inference over kernel hyperparameters to quantify stability and identify which spin and lengthscale parameters are tightly vs. loosely constrained.

![Gravitational-wave waveform mismatch data across reduced binary black hole parameters](/images/gps-for-gr.png)

## Links

- [Code & visual walkthrough on GitHub](https://github.com/seanwhite674/GPs-for-GR)
- [Full thesis (PDF)](/docs/gps-for-gr-thesis.pdf)
