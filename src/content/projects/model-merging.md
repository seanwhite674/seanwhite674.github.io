---
title: "Mode Connectivity and Model Merging under Different Optimisers"
date: "2025-12-01"
description: "Loss-landscape geometry, permutation symmetry, and weight-space model merging across SGD, GD, L-BFGS, and K-FAC — Oxford M.Sc. Special Topic (Distinction)."
external_url: "https://github.com/seanwhite674/Model-Merging"
image: "/images/model-merging.png"
tags:
  - "Deep Learning"
  - "Optimisation"
  - "Model Merging"
  - "PyTorch"
---

## Overview

Special Topic project (*Theories of Deep Learning*, C6.5) completed as part of my M.Sc. in Mathematical Modelling and Scientific Computing at the University of Oxford, in which I received a **Distinction**. Investigates how optimisation dynamics, parameter symmetries, and training-data overlap determine when independently trained neural networks can be merged directly in weight space.

## Highlights

- **Permutation dominates scale symmetry:** Exact Hungarian weight matching raises per-neuron $\ell_2$-norm correlation between independently trained SGD MLPs from $\rho \approx 0.02$ to $\rho \approx 0.71$.
- **Optimiser showdown (SGD, GD, L-BFGS, K-FAC):** Permutation alignment lowers interpolation barriers across every optimiser; SGD matches prediction-space ensembling after alignment, while K-FAC attains lower absolute barriers both before (`~0.185` vs. `~0.273`) and after (`~0.007` vs. `~0.012`) alignment.
- **Disjoint data threshold:** Models trained on disjoint MNIST splits (`0–4` vs. `5–9`) fail to merge at 0% overlap, but roughly **10% shared data** unlocks sharp merging gains.

![Linear interpolation vs optimised quadratic Bézier curve](/images/model-merging.png)

## Links

- [Code & visual walkthrough on GitHub](https://github.com/seanwhite674/Model-Merging)
- [Full paper (PDF)](https://github.com/seanwhite674/Model-Merging/blob/main/docs/paper.pdf)
