---
title: "Adaptive Sequential Testing with Local Chemical Context"
date: "2026-09-01"
description: "Probabilistic sequential testing and exact Bellman dynamic programming for chemical hazard identification — Oxford M.Sc. Dissertation (Distinction)."
external_url: "https://github.com/seanwhite674/Optimal-Chemical-Testing"
image: "/images/chemical-testing.png"
tags:
  - "Bayesian ML"
  - "Sequential Decision-Making"
  - "Dynamic Programming"
  - "Python"
---

## Overview

Dissertation completed as part of my M.Sc. in Mathematical Modelling and Scientific Computing at the University of Oxford, in which I received a **Distinction**. Replaces rigid regulatory testing checklists (such as OECD Guideline 497) with a probabilistic sequential framework that adapts to each chemical — deciding which lab assay to run next, when to stop, and which uncertain cases to flag for review.

## Highlights

- **Better accuracy & safety with fewer tests:** Achieves **85.0% accuracy** and only **6 false negatives** (vs. 79.6% and 22–35 FN for OECD defined approaches), requiring fewer than two tests per chemical on average under nested leave-one-out CV.
- **Uncertainty-based review:** Reviewing the top **30% most uncertain** predictions under the local model leaves only **4 errors** unflagged (**AUC = 0.845**).
- **Exact look-ahead planning:** Exact Bellman dynamic programming reaches **85.6% accuracy** (`0.094` Brier) and shifts the initial test choice for **56.3%** of chemicals relative to a greedy one-step policy.

![Chemical information ladder interaction](/images/chemical-testing.png)

## Links

- [Code & visual walkthrough on GitHub](https://github.com/seanwhite674/Optimal-Chemical-Testing)
- [Full thesis (PDF)](https://github.com/seanwhite674/Optimal-Chemical-Testing/blob/main/docs/thesis.pdf)
