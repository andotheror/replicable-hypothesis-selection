# Optimal Replicable Hypothesis Selection with Early Stopping

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-replicable-hypothesis-selection-with-early-stopping.html) | [DOI](https://doi.org/10.5281/zenodo.25793062) | [alphaXiv](https://www.alphaxiv.org/abs/2701.replicable-hypothesis-selection-early-stopping)

Two teams see independent samples from the same distribution and use the same random seed. How quickly can they agree on a good approximation from a known list? We determine the optimal sample complexity of replicable proper hypothesis selection in total variation at approximation factor three. For $M$ candidates, additive error $\varepsilon$, disagreement $\rho$ and failure $\delta$, one procedure uses $O(\varepsilon^{-2}(\rho^{-2}\log^2 M+\log(1/\delta)))$ observations in the worst case and replaces $\rho^{-2}$ by $\rho^{-1}$ in expectation. Both bounds are sharp. More generally, we determine the optimal upper quantiles of the sample count up to constant factors. The same rates hold in agnostic binary classification, even allowing improper learners in the lower bound. The classification lower bound in terms of VC dimension holds for every class on a known uniform marginal over a shattered set. Requiring the stopping times to agree as often as the answers eliminates the expected savings. For classification, a pilot also adapts the expected budget to the best error in the class. The algorithm adds bounded noise to block estimates of candidate scores and stops when the perturbed lead is decisive. The converse controls how quickly probabilities of early decisions can change in a Gaussian location experiment.

Research question: Can sequential sampling reduce the cost of selecting the same candidate distribution on independent data with shared randomness? Early stopping reduces the expected sample count while preserving the worst-case guarantee.

Keywords: replicable learning, hypothesis selection, total variation distance, sequential sampling, stopping time, VC dimension, agnostic classification

[Supplementary material](supplement.zip)

The [first release](main_old_2026-12-28.pdf) of December 28, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25713289)).
