# Building AI — Chapter 2: Dealing with Uncertainty

- **Probability basics:** Expresses uncertainty as a number between 0 (impossible) and 1 (certain), enabling quantitative reasoning under incomplete information.
- **Conditional probability:** $P(A \mid B)$ captures how likely event $A$ is given that evidence $B$ has been observed.
- **Odds form of Bayes' rule:** Posterior odds equal prior odds multiplied by the likelihood ratio: $\frac{P(A \mid B)}{P(\neg A \mid B)} = \frac{P(A)}{P(\neg A)} \cdot \frac{P(B \mid A)}{P(B \mid \neg A)}$.
- **Updating beliefs sequentially:** When multiple pieces of evidence arrive, each new observation multiplies the current odds by its own likelihood ratio.
- **Naive Bayes classifier:** Estimates class probabilities by assuming features are conditionally independent given the class label—fast and effective even when the independence assumption is only approximate.
- **Multiplying feature likelihoods:** Under the naive assumption, total likelihood is the product of per-feature likelihoods, so a single feature with zero observed probability can wipe out the entire product.
- **Zero-probability & smoothing:** Adding a small constant (Laplace/additive smoothing) prevents unseen words or events from forcing posterior probability to zero.
- **Practical use in logistics:** Useful for estimating delay risk, screening documents for anomalies, or classifying shipment descriptions with noisy inputs.
