# [From Finite to Countable-Armed Bandits](https://arxiv.org/pdf/2105.10721.pdf)
## Problem 
Propose the new type of problem: countably many arms bandit with finite types of arms (a type of arms has the same mean but unknown distributions, number of types is known, this paper studies 2 types) 
## Contributions 
1. regret lower bound of 2-pair instances (seems trivially follow the path øf MAB in books)
2. $\Delta$-aware: regret upper bound of the explore-then-commit algorithm
3. $\Delta$-agnostic: regret upper bound of the explore-then-commit framework(invoke principle algorithm), taking UCB1 as an example
4. study of the arm preference of different principles (e.g. UCB1, Thompson sampling) in the zero-gap setting
## Algorithm
1. Explore then commit(reward gap $\Delta-aware$): randomly choose a pair and play each for $O(log(n))$ times, conduct hypothesis: if the mean cannot be separated, then discard and choose a new pair; otherwise commit the better one


$ER^\pi_n \leq min[\Delta n, O(log(n))]$


This order is the same as MAB for the simple intuition:
* you only need to wait a constant time(likely to be geometric r.v. scaled by a constant) until you pick up a heterogeneous pair
* once you pick such a pair, the problem becomes a 2-arm bandit, therefore shares the same order

2. Explore then commit ($\Delta-agnostic$), take ucb1 as an example
* basically scale the order of the original ucb1 regret by a constant which is the probability that two heterogeneous arm average sample rewards always can be separated, which means that there may be some cases that you are testing a heterogeneous pair but you discard it because the sample average reward gap is not significant at some time.
* so essentially, this analysis follows the previous order 

## Technique
* Doob’s Optional Stopping Theorem (under certain conditions, the expected value of a martingale at a stopping time is equal to its initial expected value): construct a martingale, first show that the mean of $W_n$ equals $W_1$, then apply the Markov inequality to prove the lower bound on the true negative rate
* KL-divergence: common methods used to prove lower bound of MAB, see the book Bandit Algorithm