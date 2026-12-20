# Building AI — Chapter 1: Getting Started (Optimization)

- **Optimization problem:** Finding the best solution from a set of feasible candidates according to a clear goal (e.g., shortest shipping route or lowest freight cost).
- **Objective / cost function:** A numeric score that evaluates how good a candidate solution is; maximization raises the score, minimization lowers the cost.
- **State space:** The set of all possible configurations or decisions a search method can explore.
- **Local vs. global optimum:** A local optimum is better than its immediate neighbors, while a global optimum is the best solution across the entire search space.
- **Hill climbing:** A simple iterative search that starts from a candidate solution, tests nearby neighbors, and moves to a better one until no neighbor improves the score.
- **Limitation of greedy moves:** Pure hill climbing can get stuck on local optima or plateaus because it never accepts a temporarily worse step.
- **Escaping local optima:** Techniques such as random restarts or simulated annealing allow broader exploration of the state space.
- **Trade-off:** Simple cost functions and heuristics scale fast for real-world logistics routing, even when exhaustive search over all permutations is impractical.
