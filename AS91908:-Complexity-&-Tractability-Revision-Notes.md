
# AS91908: Complexity & Tractability Revision Notes

Welcome to the **Complexity and Tractability** revision guide for **NZQA NCEA Level 3 (91908)**. These notes are aligned with the 2026 Assessment Specifications and based on the [Computer Science Field Guide (CSFG)](https://www.csfieldguide.org.nz/en/chapters/complexity-and-tractability/).

---

## 1. Algorithm Complexity & Cases

Algorithm complexity measures how long an algorithm takes to run as the input size ($n$) grows.

* **Best-Case Complexity ($\Omega$):** The minimum execution time for optimal input (e.g., searching for an item that happens to be at the very start of a list).
* **Worst-Case Complexity ($O$):** The maximum time required for the worst possible input. *In computer science, we focus on worst-case because it guarantees an upper bound on performance.*
* **Average-Case Complexity ($\Theta$):** The expected running time over typical inputs.

---

## 2. Asymptotic Complexity (Big-O Notation)

Big-O notation describes the rate of growth of execution time relative to input size $n$, ignoring constant factors and lower-order terms.

| Big-O | Name | Time Growth ($n = 10 \to 100$) | Example |
| :--- | :--- | :--- | :--- |
| **$O(1)$** | Constant | Same time regardless of $n$ | Accessing an array element by index |
| **$O(\log n)$** | Logarithmic | Small increase as $n$ grows | Binary Search |
| **$O(n)$** | Linear | Time scales proportionally ($10\times$) | Linear Search |
| **$O(n^k)$** | Polynomial | Time scales by power $k$ ($10^2 = 100\times$ for $n^2$) | Bubble Sort ($O(n^2)$), Matrix Multiplication |
| **$O(2^n)$** | Exponential | Doubling $n$ squares the time | Travelling Salesperson (Brute Force), Towers of Hanoi |
| **$O(n!)$** | Factorial | Adding 1 item multiplies time by $n+1$ | Brute-force checking all permutations |

![Big-O Complexity Chart](https://upload.wikimedia.org/wikipedia/commons/7/7e/Comparison_computational_complexity.svg)  
*Image source: Wikimedia Commons (CC BY-SA 4.0)*

---

## 3. Tractability & Time Classes

Problems are classified into **tractable** and **intractable** based on their growth rates:


```

```
                      ┌──────────────────────────┐
                      │   All Decision Problems  │
                      └────────────┬─────────────┘
                                   │
            ┌──────────────────────┴──────────────────────┐
            ▼                                             ▼
 ┌─────────────────────┐                       ┌─────────────────────┐
 │   Tractable (P)     │                       │  Intractable (NP)   │
 │ Polynomial $O(n^k)$ │                       │ Non-Poly $O(2^n)$   │
 └─────────────────────┘                       └──────────┬──────────┘
                                                          │
                                              ┌───────────┴───────────┐
                                              ▼                       ▼
                                       ┌──────────────┐       ┌──────────────┐
                                       │  NP-Complete │       │  NP-Hard     │
                                       └──────────────┘       └──────────────┘

```

```

### Key Definitions

* **Polynomial Time ($P$):** Running time bounded by $O(n^k)$ where $k$ is a constant. These problems are **tractable** (solvable in reasonable time even for large $n$).
* **Non-Polynomial Time ($NP$):** Running times like $O(2^n)$ or $O(n!)$. These are **intractable** for large inputs because execution time grows uncontrollably.
* **Tractable Problem:** A problem that can be solved in Polynomial time ($P$).
* **Intractable Problem:** A problem that has no known polynomial-time solution ($NP$), making optimal solutions impractical for real-world sizes.
* **Undecidable Problem:** A problem that **cannot** be solved by any algorithm (e.g., The Halting Problem).

---

## 4. Key NP-Complete & Intractable Problems

### 1. The Travelling Salesperson Problem (TSP)
* **Problem:** Find the shortest possible route visiting $n$ cities and returning to the origin city.
* **Complexity:** Brute-force checking all routes takes $O(n!)$ time. 
* **Tractability:** Intractable for exact solutions on large datasets.

### 2. Bin Packing Problem
* **Problem:** Pack objects of different sizes into a minimal number of fixed-capacity bins.
* **Complexity:** Intractable ($NP$-hard).
* **Real-World Uses:** Loading shipping containers, memory allocation, scheduling tasks on CPUs.

### 3. The Knapsack Problem
* **Problem:** Given items with specific weights and values, maximize value in a knapsack of limited weight capacity.
* **Complexity:** $NP$-complete.

---

## 5. Solving Intractable Problems (Heuristics & Approximation)

Since optimal exact solutions to $NP$-complete problems take too long, engineers use alternative strategies:

### Heuristics & Approximation Algorithms
* **Heuristic:** An algorithm that finds a "good enough" solution quickly, but is not guaranteed to find the absolute mathematical optimum.
* **Approximation Algorithm:** A heuristic with a mathematically proven bound on how close the answer will be to the optimal solution.

### Common Heuristic Strategies
1. **Nearest Neighbour (for TSP):**
   * *Algorithm:* Start at a city, repeatedly visit the nearest unvisited city.
   * *Trade-off:* Runs fast ($O(n^2)$), but can yield sub-optimal total distances.
2. **First-Fit Decreasing (for Bin Packing):**
   * *Algorithm:* Sort items from largest to smallest, then put each item into the first bin that fits.
   * *Performance:* Guaranteed to use no more than $\approx 11/9 \times \text{Optimal Bins} + 4$.

---

## 6. The $P$ vs $NP$ Question

* **Class P:** Problems that can be **solved** in polynomial time.
* **Class NP:** Problems where a proposed solution can be **verified** in polynomial time.
* **NP-Complete:** The hardest problems in $NP$. If a polynomial algorithm is found for *one* $NP$-complete problem, **all** $NP$ problems can be solved in polynomial time.
* **Unsolved Question:** Does $P = NP$? (Most computer scientists believe $P \neq NP$).

---

## 7. Video Resources & Interactive Demos

* [CS Field Guide: Complexity and Tractability Chapter](https://www.csfieldguide.org.nz/en/chapters/complexity-and-tractability/)
* [YouTube: P vs. NP and the Computational Complexity Zoo (Hackers Choice)](https://www.youtube.com/watch?v=YX40hbAHx3s)
* [YouTube: The Travelling Salesperson Problem (Computerphile)](https://www.youtube.com/watch?v=1pmBjIZ20pE)
* [Interactive Demo: TSP Simulator on CSFG](https://www.csfieldguide.org.nz/en/interactives/travelling-salesperson/)

```