# Optimal Execution under the Almgren-Chriss Framework

Author: Deepansh Makkar

Status: Preprint (not peer reviewed, not submitted to a journal)

Paper: [Deterministic and Stochastic Optimal Execution in the Almgren-Chriss Model.pdf](<Deterministic and Stochastic Optimal Execution in the Almgren-Chriss Model.pdf>)

## About

This repository implements and analyses the Almgren-Chriss optimal execution model (Almgren and Chriss, 2000) in deterministic and stochastic settings. Both versions are set up as finite-horizon linear-quadratic control problems.

The model and its closed-form solution are classical, and this work reproduces them. My own part is a discrete-time treatment: the KKT characterisation, convergence to the continuous-time solution, the Riccati feedback policy, a Monte Carlo comparison of open-loop and closed-loop execution, and an extension to nonlinear temporary impact solved by dynamic programming on a grid.

## Results

In the deterministic case with exact liquidation, the problem is a strictly convex quadratic program, so its KKT system gives a unique solution. As the time grid is refined, the discrete solution approaches the continuous-time closed form. Changing the risk aversion λ moves the cost-risk pairs along a single ray, and the inventory half-life scales as 1/√λ.

In the stochastic case, dynamic programming with a quadratic value function gives a linear feedback policy defined by a Riccati recursion. With the same parameters, this closed-loop policy has lower execution variance than the open-loop schedule in Monte Carlo simulation.

With nonlinear temporary impact the linear-quadratic structure no longer holds. The policy is then computed on a grid, and the notebook checks it under grid refinement and for monotonicity.

## Files

- `Deterministic and Stochastic Optimal Execution in the Almgren-Chriss Model.pdf`: the manuscript, covering the discrete and continuous formulations, KKT conditions, the Euler-Lagrange limit, dynamic programming, the Riccati recursion, Monte Carlo validation and parameter sensitivity.
- `deterministic_ac.ipynb`: the deterministic model. KKT solve, optimal trading and inventory paths, comparison with TWAP, the cost-risk split, sensitivity to λ, structural checks and continuous-time convergence.
- `stochastic_ac.ipynb`: the stochastic model. Price diffusion, the mean-variance objective, the Riccati policy, open-loop versus closed-loop Monte Carlo, parameter estimation, grid diagnostics and the nonlinear-impact extension.

## Running it

All figures and numbers come from the two notebooks. Monte Carlo runs use seed 42. Every input is simulated, so no data or API keys are needed.

```
pip install numpy matplotlib jupyter
jupyter notebook deterministic_ac.ipynb
```

## Reference

R. Almgren and N. Chriss, "Optimal execution of portfolio transactions," Journal of Risk, 3(2), 2000, pp. 5-39.

## Citation

Deepansh Makkar. Deterministic and Stochastic Optimal Execution in the Almgren-Chriss Model. Preprint, 2025. https://github.com/deepanshmakkar/Optimal-Execution-under-the-Almgren-Chriss-Framework
