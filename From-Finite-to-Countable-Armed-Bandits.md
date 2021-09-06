# [From Finite to Countable-Armed Bandits](https://arxiv.org/pdf/2105.10721.pdf)
## Problem 
Propose the new type of problem: countably many arms bandit with finite types of arms (a type of arms has the same mean but unknown distributions, number of types is known, this paper studies 2 types) 
## Contributions 
1. regret lower bound of 2-pair instances (seems trivially follow the path øf MAB in books)
2. $\Delta$-aware: regret upper bound of the explore-then-commit algorithm
3. $\Delta$-agnostic: regret upper bound of the explore-then-commit framework(invoke principle algorithm), taking UCB1 as an example
4. study of the arm preference of different principles (e.g. UCB1, Thompson sampling) in the zero-gap setting
## Algorithm
1. Explore then commit(reward gap $\Delta$-aware): randomly choose a pair and play each for $O(log(n))$ times, conduct hypothesis: if the mean cannot be separated, then discard and choose a new pair; otherwise commit the better one

$ER^\pi_n \leq min[\Delta n, O(log(n))]$

This order is the same as MAB for the simple intuition:
1. you only need to wait a constant time(likely to be geometric r.v. scaled by a constant) until you pick up a heterogeneous pair
2. once you pick such a pair, the problem becomes a 2-arm bandit, therefore shares the same order
