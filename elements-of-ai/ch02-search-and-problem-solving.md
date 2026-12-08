# Elements of AI — Chapter 2: Search & Problem Solving (Study Notes)

## 1. Core Concepts
- **State Space:** Set of all possible configurations (e.g., port-to-port routing states, container loading states).
- **Transitions & Costs:** Moving from state $A$ to state $B$ with an associated cost (nautical miles, EUR freight, or $\text{kg CO}_2\text{e}$).
- **Breadth-First Search (BFS) vs. Depth-First Search (DFS):**
  - **BFS:** Explores level-by-level; guarantees shortest path in unweighted graphs.
  - **DFS:** Explores deep branches first; low memory, no optimality guarantee.
- **Informed Search ($A^*$):** Uses $f(n) = g(n) + h(n)$, where $g(n)$ is actual cost so far and $h(n)$ is an admissible heuristic estimate to the goal.

## 2. Supply Chain & Maritime Application
- **Port-Call Optimization:** Evaluating permutations of port calls (e.g., `PAN → NYC → CAS → AMS → HEL`) to minimize fuel burn and $\text{CO}_2$ emissions.
- **Container Packing / Stowage:** Treating pallet/carton placement as a constrained search problem (maximizing cube utilization without exceeding payload limits).
