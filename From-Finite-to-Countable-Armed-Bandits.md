# [From Finite to Countable-Armed Bandits](https://arxiv.org/pdf/2105.10721.pdf)
## Problem 
Propose the new type of problem: countably many arms bandit with finite types of arms (a type of arms has the same mean but unknown distributions, number of types is known, this paper studies 2 types) 
## Contributions 
1. regret lower bound of 2-pair instances (seems trivially follow the path øf MAB)
2. $\Delta$-aware: regret upper bound of the explore-then-commit algorithm
3. $\Delta$-agnostic: regret upper bound of the explore-then-commit framework(invoke principle algorithm), taking UCB1 as an example
4. study of the arm preference of different principles (e.g. UCB1, Thompson sampling) in the zero-gap setting
## Algorithm
1. Explore then commit(reward gap $\Delta$-aware): randomly choose a pair and play each for $O(log(n))$ times, conduct hypothesis: if the mean cannot be separated, then discard and choose a new pair; otherwise commit the better one
2. 