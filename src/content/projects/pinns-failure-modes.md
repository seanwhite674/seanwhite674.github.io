---
title: "Failure Modes of Physics-Informed Neural Networks"
date: "2026-03-01"
description: "Diagnosing and mitigating gradient stiffness, spectral bias, and non-convex transport failure modes in PINNs — Oxford M.Sc. Case Study (Distinction)."
external_url: "https://github.com/seanwhite674/PINNs"
image: "/images/pinns-fourier.png"
tags:
  - "Scientific ML"
  - "PINNs"
  - "PyTorch"
  - "PDEs"
---

## Overview

Scientific Computing case study completed as part of my M.Sc. in Mathematical Modelling and Scientific Computing at the University of Oxford, in which I received a **Distinction**. Systematically diagnoses three distinct failure modes of Physics-Informed Neural Networks across canonical ODE and PDE benchmarks, pairing each with a targeted remedy in PyTorch.

## Highlights

- **Gradient imbalance (Dirichlet ODE):** Adaptive gradient-statistic annealing and hard constraints eliminate oscillatory boundary-loss spikes caused by large fixed penalty weights.
- **Spectral bias ($n = 8$ heat equation):** Spatio-temporal Fourier Feature embeddings cut relative $L^2$ error **60×** (`0.860 → 0.0142 ± 0.0072` over 5 seeds) and PDE residual **4,500×** with no extra trainable parameters.
- **Non-convex transport ($\beta = 30$ convection):** Linearly ramping $\beta$ via curriculum learning cuts relative $L^2$ error **4×** (`1.37 → 0.338 ± 0.150` over 5 seeds).

![Plain PINN vs Fourier Feature PINN on the oscillatory heat equation](/images/pinns-fourier.png)

## Links

- [Code & visual walkthrough on GitHub](https://github.com/seanwhite674/PINNs)
- [Full paper (PDF)](https://github.com/seanwhite674/PINNs/blob/main/docs/paper.pdf)
