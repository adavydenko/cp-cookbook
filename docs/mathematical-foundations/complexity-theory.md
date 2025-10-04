# Complexity Theory in Constraint Programming

This document explores the computational complexity of constraint programming problems, providing theoretical foundations for understanding the difficulty and tractability of various CSP and COP instances.

## 📋 Table of Contents

1. [Computational Complexity Classes](#computational-complexity-classes)
2. [CSP Complexity Analysis](#csp-complexity-analysis)
3. [Parameterized Complexity](#parameterized-complexity)
4. [Approximation Complexity](#approximation-complexity)
5. [Randomized Complexity](#randomized-complexity)
6. [Complexity of Global Constraints](#complexity-of-global-constraints)

## Computational Complexity Classes

### **Basic Complexity Classes**

**Definition 1 (P):**
P is the class of decision problems solvable in polynomial time by a deterministic Turing machine.

**Definition 2 (NP):**
NP is the class of decision problems solvable in polynomial time by a non-deterministic Turing machine.

**Definition 3 (NP-complete):**
A problem L is NP-complete if:
- L ∈ NP
- For every L' ∈ NP, L' ≤ₚ L (L' polynomial-time reduces to L)

**Definition 4 (NP-hard):**
A problem L is NP-hard if for every L' ∈ NP, L' ≤ₚ L.

### **Constraint Programming Complexity Classes**

**Definition 5 (CSP):**
CSP is the decision problem: Given a CSP instance (X, D, C), does there exist a solution?

**Theorem 1 (CSP Complexity):**
CSP is NP-complete.

**Proof Sketch:**
- **CSP ∈ NP:** Given a solution, we can verify it in polynomial time
- **CSP is NP-hard:** 3-SAT reduces to CSP (each clause becomes a constraint)

**Definition 6 (COP):**
COP is the optimization problem: Given a COP instance (X, D, C, f), find an optimal solution.

**Theorem 2 (COP Complexity):**
COP is NP-hard.

## CSP Complexity Analysis

### **Restricted CSP Classes**

**Definition 7 (2-SAT):**
2-SAT is the CSP where each constraint involves exactly 2 variables and each constraint is a disjunction of 2 literals.

**Theorem 3 (2-SAT Tractability):**
2-SAT can be solved in O(n²) time where n is the number of variables.

**Algorithm:**
1. Build implication graph G
2. Find strongly connected components
3. Check for contradiction (x and ¬x in same component)

**Definition 8 (Horn-SAT):**
Horn-SAT is the CSP where each constraint is a Horn clause (at most one positive literal).

**Theorem 4 (Horn-SAT Tractability):**
Horn-SAT can be solved in O(n + m) time where n is variables and m is constraints.

**Definition 9 (Tree-structured CSP):**
A CSP is tree-structured if its constraint graph is a tree.

**Theorem 5 (Tree CSP Tractability):**
Tree-structured CSPs can be solved in O(nd²) time where d is the maximum domain size.

**Algorithm:**
1. Choose root variable
2. Apply arc consistency from leaves to root
3. Backtrack from root to leaves

### **Binary CSP Complexity**

**Definition 10 (Binary CSP):**
A CSP is binary if all constraints involve at most 2 variables.

**Theorem 6 (Binary CSP Arc Consistency):**
For binary CSPs, arc consistency can be achieved in O(ed³) time where e is the number of edges.

**Definition 11 (Path Consistency):**
A binary CSP is path consistent if for any three variables xᵢ, xⱼ, xₖ and values (a, b) consistent with constraint c(xᵢ, xⱼ), there exists a value c such that (a, c) is consistent with c(xᵢ, xₖ) and (b, c) is consistent with c(xⱼ, xₖ).

**Theorem 7 (Path Consistency Complexity):**
Path consistency can be achieved in O(n³d³) time for binary CSPs.

### **Global Constraint Complexity**

**Definition 12 (AllDifferent Complexity):**
Checking if AllDifferent(x₁, x₂, ..., xₙ) is satisfiable is equivalent to finding a perfect matching in a bipartite graph.

**Theorem 8 (AllDifferent Tractability):**
AllDifferent can be checked in O(n².⁵) time using maximum matching algorithms.

**Definition 13 (Cumulative Complexity):**
The Cumulative constraint is NP-complete in general.

**Theorem 9 (Cumulative Special Cases):**
- If all tasks have unit duration: polynomial time
- If all tasks require unit resource: polynomial time
- General case: NP-complete

## Parameterized Complexity

### **Treewidth Parameterization**

**Definition 14 (Treewidth):**
The treewidth of a graph G is the minimum width over all tree decompositions of G.

**Definition 15 (Width of Tree Decomposition):**
The width of a tree decomposition (T, {Xᵥ}) is maxᵥ |Xᵥ| - 1.

**Theorem 10 (Treewidth and CSP):**
CSPs with bounded treewidth can be solved in time O(d^w · n) where:
- d = maximum domain size
- w = treewidth
- n = number of variables

**Algorithm:**
1. Compute tree decomposition
2. Use dynamic programming on tree structure
3. Combine solutions bottom-up

### **Other Structural Parameters**

**Definition 16 (Feedback Vertex Set):**
A feedback vertex set of a graph G is a set of vertices whose removal makes G acyclic.

**Theorem 11 (Feedback Vertex Set Parameterization):**
CSPs with feedback vertex set of size k can be solved in time O(d^k · poly(n)).

**Definition 17 (Clique Width):**
The clique width of a graph is the minimum number of labels needed to construct the graph using specific operations.

**Theorem 12 (Clique Width and CSP):**
CSPs with bounded clique width can be solved in polynomial time.

### **Constraint Graph Parameters**

**Definition 18 (Constraint Graph Density):**
The density of a constraint graph is |E|/|V|² where E is edges and V is vertices.

**Theorem 13 (Dense CSP Complexity):**
Dense CSPs (density > 1/2) are typically easier to solve due to over-constraint.

**Definition 19 (Constraint Graph Connectivity):**
The connectivity of a constraint graph is the minimum number of vertices whose removal disconnects the graph.

**Theorem 14 (Connectivity and Decomposition):**
CSPs with low connectivity can be decomposed into smaller subproblems.

## Approximation Complexity

### **Approximation Classes**

**Definition 20 (PTAS):**
A Polynomial-Time Approximation Scheme (PTAS) for an optimization problem is an algorithm that, for any ε > 0, produces a (1 + ε)-approximate solution in time polynomial in the input size (but may depend on ε).

**Definition 21 (FPTAS):**
A Fully Polynomial-Time Approximation Scheme (FPTAS) is a PTAS where the running time is polynomial in both the input size and 1/ε.

**Definition 22 (APX):**
APX is the class of optimization problems that admit constant-factor approximation algorithms.

**Definition 23 (APX-hard):**
A problem is APX-hard if it is NP-hard and every problem in APX reduces to it.

### **CSP Approximation Results**

**Theorem 15 (Max-CSP Approximation):**
Max-CSP (maximize number of satisfied constraints) is APX-hard in general.

**Theorem 16 (Max-2-SAT Approximation):**
Max-2-SAT admits a 0.878-approximation algorithm.

**Theorem 17 (Max-Cut Approximation):**
Max-Cut admits a 0.878-approximation algorithm using semidefinite programming.

### **COP Approximation**

**Definition 24 (COP Approximation):**
For a COP with optimal value OPT, an α-approximation algorithm produces a solution with value at most α · OPT (minimization) or at least (1/α) · OPT (maximization).

**Theorem 18 (TSP Approximation):**
Metric TSP admits a 3/2-approximation algorithm (Christofides algorithm).

**Theorem 19 (Knapsack FPTAS):**
Knapsack admits an FPTAS with running time O(n³/ε).

## Randomized Complexity

### **Randomized Algorithms**

**Definition 25 (RP):**
RP (Randomized Polynomial time) is the class of problems solvable by polynomial-time randomized algorithms with one-sided error.

**Definition 26 (BPP):**
BPP (Bounded-error Probabilistic Polynomial time) is the class of problems solvable by polynomial-time randomized algorithms with bounded error.

**Theorem 20 (Randomized CSP Solving):**
Randomized algorithms can solve some CSPs in expected polynomial time that are hard for deterministic algorithms.

### **Probabilistic Analysis**

**Definition 27 (Random CSP):**
A random CSP is generated by randomly selecting constraints from a constraint space.

**Theorem 21 (Phase Transition):**
Random CSPs exhibit a phase transition: below a threshold, solutions exist with high probability; above the threshold, no solutions exist with high probability.

**Definition 28 (Threshold Function):**
The threshold function for a random CSP is the constraint density at which the probability of satisfiability drops from 1 to 0.

## Complexity of Global Constraints

### **Propagation Complexity**

**Definition 29 (Propagation Time):**
The propagation time of a constraint is the time required to achieve a given level of consistency.

**Theorem 22 (AllDifferent Propagation):**
AllDifferent can be made domain consistent in O(n²) time.

**Theorem 23 (Cumulative Propagation):**
Cumulative can be made bound consistent in O(n log n) time.

### **Consistency Level Complexity**

**Definition 30 (Arc Consistency):**
Arc consistency can be achieved in O(ed³) time for binary CSPs.

**Definition 31 (Path Consistency):**
Path consistency can be achieved in O(n³d³) time for binary CSPs.

**Definition 32 (k-Consistency):**
k-consistency can be achieved in O(nᵏdᵏ) time.

### **Global Constraint Specific Complexity**

**Theorem 24 (Sequence Constraint):**
The Sequence constraint can be checked in O(n²) time.

**Theorem 25 (Regular Constraint):**
The Regular constraint can be checked in O(n|Q|) time where |Q| is the number of states in the automaton.

**Theorem 26 (Table Constraint):**
The Table constraint can be checked in O(|T|) time where |T| is the size of the table.

## Advanced Complexity Topics

### **Exponential Time Hypothesis**

**Definition 33 (ETH):**
The Exponential Time Hypothesis (ETH) states that 3-SAT cannot be solved in time 2^o(n).

**Theorem 27 (ETH and CSP):**
Under ETH, CSP cannot be solved in time 2^o(n) where n is the number of variables.

**Definition 34 (Strong ETH):**
Strong ETH states that k-SAT cannot be solved in time (2 - ε)^n for any ε > 0.

### **Circuit Complexity**

**Definition 35 (AC⁰):**
AC⁰ is the class of problems solvable by constant-depth, polynomial-size circuits with unbounded fan-in AND and OR gates.

**Theorem 28 (CSP and AC⁰):**
Some CSPs are not in AC⁰, requiring more powerful circuit classes.

### **Communication Complexity**

**Definition 36 (Communication Complexity):**
The communication complexity of a function f is the minimum number of bits that must be communicated to compute f.

**Theorem 29 (CSP Communication):**
Some CSPs have high communication complexity, making distributed solving difficult.

---

**Understanding complexity theory in constraint programming provides essential insights for algorithm design, problem classification, and performance analysis.**
