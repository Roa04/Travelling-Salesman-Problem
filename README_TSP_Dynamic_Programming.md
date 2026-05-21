# Travelling Salesman Problem (TSP) Using Dynamic Programming

> **Course:** ALGORITHMS ANALYSIS AND DESIGN COU 
> **Institution:** Arab American University – Palestine (AAUP)  
> **Team:** Roa'a Sawaftah (202210446) · Roaa Abualrob (202210514) · Saja Draghmeh (202210557)

---

## Overview

This project presents a solution to the classic **Travelling Salesman Problem (TSP)** using **Dynamic Programming** (specifically the Held-Karp algorithm). Given a set of cities and the distances between them, the goal is to find the shortest possible route that visits every city exactly once and returns to the starting point.

---

## Problem Statement

The TSP is one of the most well-known NP-hard optimization problems in computer science. It appears in real-world scenarios such as:

- Delivery route planning
- Logistics and supply chain optimization
- Circuit board drilling
- DNA sequencing
- Robotic arm movement in manufacturing

---

## Approaches Compared

| Approach | Time Complexity | Space Complexity | Notes |
|---|---|---|---|
| Brute Force | O(n!) | O(n) | Guarantees optimality, impractical for large n |
| Dynamic Programming (Held-Karp) | O(n² · 2ⁿ) | O(n · 2ⁿ) | Efficient for n ≤ 20 |
| Approximation (e.g., Nearest Neighbor) | O(n²) | O(n) | Fast, no optimality guarantee |

---

## Algorithm (Held-Karp)

### Key Concepts

- **State:** `dp[mask][u]` = minimum cost to visit all cities in `mask`, ending at city `u`
- **Bitmask:** represents the set of visited cities (e.g., `1011` means cities 0, 1, and 3 are visited)
- **Recurrence:** `dp[mask][u] = min over v (dp[mask \ {u}][v] + dist(v, u))`
- **Base case:** `dp[1][0] = 0` (start at city 0)
- **Final answer:** `min over u (dp[2ⁿ - 1][u] + dist(u, 0))`

### Algorithm Steps

1. Initialize `dp[mask][u]` with infinity
2. Set `dp[1][0] = 0`
3. Iterate over all possible masks (1 to 2ⁿ - 1)
4. For each mask, update the DP table by considering transitions from visited to unvisited cities
5. Compute the final answer by adding the return distance to the starting city

---

## Example

For 4 cities with the distance matrix below, the optimal tour `1 → 3 → 4 → 2 → 1` has a total cost of **32**.

```
Cities:  1    2    3    4
    1  [ 0,  11,   7,  15]
    2  [11,   0,  20,   9]
    3  [ 7,  20,   0,   5]
    4  [15,   9,   5,   0]
```

---

## C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

int totalCost(int mask, int curr, int n,
              vector<vector<int>> &cost, vector<vector<int>> &memo) {
    if (mask == (1 << n) - 1)
        return cost[curr][0];
    if (memo[curr][mask] != -1)
        return memo[curr][mask];

    int ans = INT_MAX;
    for (int i = 0; i < n; i++) {
        if ((mask & (1 << i)) == 0) {
            ans = min(ans, cost[curr][i] +
                      totalCost((mask | (1 << i)), i, n, cost, memo));
        }
    }
    return memo[curr][mask] = ans;
}

int tsp(vector<vector<int>> &cost) {
    int n = cost.size();
    vector<vector<int>> memo(n, vector<int>(1 << n, -1));
    return totalCost(1, 0, n, cost, memo);
}

int main() {
    vector<vector<int>> cost = {{0, 10, 15, 20},
                                 {10, 0, 35, 25},
                                 {15, 35, 0, 30},
                                 {20, 25, 30, 0}};
    cout << tsp(cost) << endl; // Output: 80
    return 0;
}
```

---

## Optimizations & Variations

- **Symmetric TSP:** If `dist[i][j] == dist[j][i]`, computations can be reduced by half
- **Bitmask Optimization:** Bitwise operations for faster subset checks
- **Branch and Bound:** Prune unnecessary paths early
- **Christofides Algorithm:** 1.5-approximation for large instances
- **Metaheuristics:** Genetic Algorithms, Ant Colony Optimization, Simulated Annealing for very large inputs

---

## Real-World Complexity Note

Real TSP instances are far more complex due to traffic conditions, time windows, multiple vehicles (Vehicle Routing Problem), and dynamic changes in routes.

---

## Conclusion

DP (Held-Karp) gives the optimal solution with O(n² · 2ⁿ) complexity, making it practical for small instances (n ≤ 20). For larger inputs, approximation algorithms or metaheuristics are preferred.
