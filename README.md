# Uniform MLE Explorer — Quant Story

**Live site:** [abo7mied.github.io](https://abo7mied.github.io)

An interactive derivation and exploration of Maximum Likelihood Estimation for the Uniform distribution, motivated by a quantitative finance problem.

## What's inside

- **Full MLE derivation** across all parameter cases (5 exhaustive cases with boxed results)
- **Live likelihood chart** — profile likelihood over θ with feasible region and MLE marker
- **Support endpoint chart** — see how changing θ moves the support boundaries
- **MLE invariance section** — downstream trading quantities (expected edge, hit probability, Q₀.₉₅, support width) derived by substitution
- **Interactive sliders** — adjust model parameters `a, b, c, d, n` and observed extremes in real time

## Math

The model is:

$$X_i \sim Unif(a\theta + b,\; c\theta + d)$$

The MLE is a boundary estimator. The derivation covers all cases of `c − a` (positive, negative, zero, and degenerate).


---

*Ahmed Alzahrani*
