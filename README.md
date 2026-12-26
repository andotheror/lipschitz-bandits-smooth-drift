# Optimal Regret in Lipschitz Bandits under Smooth Drift of Any Order

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/optimal-regret-in-lipschitz-bandits-under-smooth-drift-of-any-order.html) | [DOI](https://doi.org/10.5281/zenodo.25645786)

Does smoother change over time keep making non-stationary Lipschitz bandits easier?

This paper studies continuum-armed bandits on [0,1]ᵈ in which rewards are Lipschitz in the action and suboptimality gaps are β-Hölder functions of time, while all rewards may share an arbitrary common drift. For known smoothness, the minimax dynamic regret over T rounds is of order T^(((d+1)β+1)/((d+2)β+1)) up to logarithmic factors for every β > 0. This answers an open question, since the earlier upper bound in one dimension kept the exponent 5/7 for all β > 2, whereas the optimal exponent (2β+1)/(3β+1) tends to the stationary value 2/3. The algorithm cancels the drift by randomized pairwise comparisons, fits polynomials in time to reward differences, and compares every active action with a hub of highest random priority that changes rarely.

Keywords: non-stationary bandits, continuum-armed bandits, Lipschitz bandits, dynamic regret, Hölder smoothness
