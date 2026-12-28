# Optimal Replicable Hypothesis Selection with Early Stopping

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-replicable-hypothesis-selection-with-early-stopping.html) | [DOI](https://doi.org/10.5281/zenodo.25713289)

How quickly can two teams using independent samples and shared randomness agree on an accurate distribution from a finite list?

For M candidate distributions, the goal is total variation distance at most three times the best available plus ε, with failure probability δ and disagreement probability at most ρ. The optimal worst-case sample count is of order ((log M)²/ρ² + log(1/δ))/ε². Early stopping replaces 1/ρ² by 1/ρ in expectation. The paper gives matching bounds for intermediate runtime quantiles and quantifies the price of also requiring the teams to agree on their stopping times. The same approach yields lower bounds for agnostic classification on every shattered set, even when its uniform marginal is known.

Keywords: replicable learning, hypothesis selection, total variation distance, sequential sampling, stopping time, VC dimension
