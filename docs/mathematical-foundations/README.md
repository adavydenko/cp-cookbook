# Mathematical Foundations of Constraint Programming

This section provides the theoretical background necessary for understanding constraint programming at a deep level, including formal definitions, complexity analysis, and advanced theoretical concepts.

## 📚 Table of Contents

1. [Formal Definitions](formal-definitions.md) - CSP, variables, domains, constraints
2. [Complexity Theory](complexity-theory.md) - Computational complexity of constraint problems
3. [Consistency and Propagation](consistency-propagation.md) - Arc consistency, path consistency, and propagation algorithms
4. [Search Theory](search-theory.md) - Backtracking, search spaces, and optimization
5. [Constraint Satisfaction Algorithms](algorithms.md) - Classic algorithms and their properties
6. [Optimization Theory](optimization-theory.md) - Mathematical optimization in constraint programming

## 🎯 Core Mathematical Concepts

### **Constraint Satisfaction Problem (CSP)**

**Formal Definition:**
A CSP is a triple (X, D, C) where:
- X = {x₁, x₂, ..., xₙ} is a finite set of variables
- D = {D₁, D₂, ..., Dₙ} where Dᵢ is the domain of variable xᵢ
- C = {c₁, c₂, ..., cₘ} is a finite set of constraints

**Constraint Definition:**
A constraint cᵢ is a relation over a subset of variables var(cᵢ) ⊆ X:
```
cᵢ ⊆ D_{var(cᵢ)} = ×_{x_j ∈ var(cᵢ)} D_j
```

**Solution:**
An assignment A: X → ⋃D is a solution if:
- ∀xᵢ ∈ X: A(xᵢ) ∈ Dᵢ (domain consistency)
- ∀cᵢ ∈ C: (A(x₁), A(x₂), ..., A(xₖ)) ∈ cᵢ where var(cᵢ) = {x₁, x₂, ..., xₖ}

### **Constraint Optimization Problem (COP)**

**Formal Definition:**
A COP extends CSP with an objective function f: A → ℝ where A is the set of all solutions.

**Optimal Solution:**
For minimization: A* ∈ argmin_{A∈Solutions} f(A)
For maximization: A* ∈ argmax_{A∈Solutions} f(A)

## 🧮 Complexity Analysis

### **Decision Problems**

**CSP Decision Problem:**
- **Input**: CSP instance (X, D, C)
- **Question**: Does there exist a solution?
- **Complexity**: NP-complete (general case)

**Restricted Cases:**
- **2-SAT**: Polynomial time (O(n²))
- **Tree-structured CSPs**: Polynomial time (O(nd²))
- **Binary CSPs with specific constraint graphs**: May be tractable

### **Optimization Problems**

**COP Decision Problem:**
- **Input**: COP instance (X, D, C, f) and bound B
- **Question**: Does there exist a solution with f(A) ≤ B (minimization)?
- **Complexity**: NP-hard (general case)

**Approximation Complexity:**
- Some COPs admit polynomial-time approximation schemes
- Others are APX-hard (no PTAS unless P=NP)

### **Parameterized Complexity**

**Treewidth Parameterization:**
CSPs with bounded treewidth can be solved in time O(d^w · n) where:
- d = maximum domain size
- w = treewidth of constraint graph
- n = number of variables

## 🔄 Consistency and Propagation Theory

### **Local Consistency Definitions**

**Node Consistency (1-consistency):**
∀xᵢ ∈ X, ∀a ∈ Dᵢ: ∃ unary constraint satisfied by a

**Arc Consistency (2-consistency):**
∀constraint c(xᵢ, xⱼ), ∀a ∈ Dᵢ: ∃b ∈ Dⱼ such that (a,b) ∈ c

**Path Consistency (3-consistency):**
∀variables xᵢ, xⱼ, xₖ, ∀(a,b) consistent with c(xᵢ, xⱼ): ∃c ∈ Dₖ such that (a,c) ∈ c(xᵢ, xₖ) and (b,c) ∈ c(xⱼ, xₖ)

**k-Consistency:**
Any instantiation of k-1 variables can be extended to any kth variable consistently.

**Strong k-Consistency:**
The CSP is j-consistent for all j ≤ k.

### **Propagation Algorithms**

**AC-3 Algorithm (Arc Consistency):**
```
function AC3(CSP):
    queue = {(X_i, X_j) | constraint exists between X_i and X_j}
    while queue not empty:
        (X_i, X_j) = queue.pop()
        if Revise(X_i, X_j):
            if D_i is empty:
                return False
            for each X_k where constraint(X_k, X_i) exists:
                queue.add((X_k, X_i))
    return True

function Revise(X_i, X_j):
    revised = False
    for each x in D_i:
        if no value y in D_j satisfies constraint(x, y):
            D_i.remove(x)
            revised = True
    return revised
```

**Time Complexity:** O(ed³) where e = edges, d = max domain size

### **Global Consistency**

**Directional Arc Consistency (DAC):**
Ensures arc consistency along a variable ordering.

**Generalized Arc Consistency (GAC):**
Extension of arc consistency to n-ary constraints.

## 🔍 Search Theory

### **Search Space Structure**

**Search Tree:**
- Nodes represent partial assignments
- Edges represent variable-value assignments
- Leaves represent complete assignments (solutions or failures)

**Branching Factor:**
Average number of children per node = Σ|Dᵢ|/n

**Depth:**
Maximum depth = |X| (number of variables)

**Search Space Size:**
Upper bound: ∏|Dᵢ| (Cartesian product of domains)

### **Search Algorithms**

**Backtracking Algorithm:**
```
function Backtrack(assignment, CSP):
    if assignment is complete:
        return assignment
    
    var = SelectUnassignedVariable(assignment, CSP)
    for each value in OrderDomainValues(var, assignment, CSP):
        if value is consistent with assignment:
            assignment.add(var = value)
            inferences = Inference(assignment, CSP)
            if inferences ≠ failure:
                assignment.add(inferences)
                result = Backtrack(assignment, CSP)
                if result ≠ failure:
                    return result
            assignment.remove(var, inferences)
    return failure
```

**Time Complexity:** O(d^n) worst case
**Space Complexity:** O(n) (depth of recursion)

### **Heuristics Theory**

**Variable Ordering Heuristics:**
- **Most Constrained Variable (MCV):** Choose variable with smallest domain
- **Most Constraining Variable:** Choose variable involved in most constraints
- **Degree Heuristic:** Choose variable connected to most unassigned variables

**Value Ordering Heuristics:**
- **Least Constraining Value:** Choose value that eliminates fewest choices for neighbors
- **Random Value Selection:** Avoid systematic bias

**Mathematical Justification:**
MCV reduces branching factor: E[branches] = Σpᵢ|Dᵢ| where pᵢ = probability of choosing variable i

## 📈 Optimization Theory

### **Linear Programming Relaxation**

**Integer Linear Program (ILP) Formulation:**
```
minimize: c^T x
subject to: Ax ≤ b
           x ∈ {0,1}^n (or x ∈ Z^n)
```

**LP Relaxation:**
```
minimize: c^T x
subject to: Ax ≤ b
           0 ≤ x ≤ 1 (or x ∈ R^n)
```

**Duality Theory:**
- **Primal:** min c^T x subject to Ax ≥ b, x ≥ 0
- **Dual:** max b^T y subject to A^T y ≤ c, y ≥ 0
- **Strong Duality:** If both have optimal solutions, then c^T x* = b^T y*

### **Approximation Algorithms**

**Approximation Ratio:**
Algorithm A is an α-approximation if:
A(I) ≤ α · OPT(I) for minimization
A(I) ≥ (1/α) · OPT(I) for maximization

**Examples:**
- **Vertex Cover:** 2-approximation via LP rounding
- **TSP:** 3/2-approximation for metric TSP (Christofides)
- **Knapsack:** FPTAS with ratio (1+ε) and time O(n³/ε)

### **Lagrangian Relaxation**

**Lagrangian Function:**
L(x, λ) = f(x) + λ^T (g(x) - b)

**Lagrangian Dual:**
max_λ≥0 min_x L(x, λ)

**Weak Duality:**
Dual optimal ≤ Primal optimal

**Application to CSPs:**
Relax hard constraints with Lagrange multipliers, solve unconstrained problem.

## 🎓 Advanced Topics

### **Constraint Programming vs. Integer Programming**

**Strengths of CP:**
- Natural modeling of logical constraints
- Efficient global constraints
- Excellent for feasibility problems

**Strengths of IP:**
- Mature optimization theory
- Strong LP relaxation bounds
- Excellent for optimization problems

**Hybrid Approaches:**
- **Logic-based Benders Decomposition**
- **Constraint Programming + Column Generation**
- **Lagrangian Decomposition**

### **Symmetry in CSPs**

**Symmetry Definition:**
A bijection σ: S → S where S is the set of all solutions.

**Symmetry Breaking:**
Add constraints that eliminate symmetric solutions without removing optimal solutions.

**Example - Matrix Symmetry:**
For matrix variables X[i][j], add lexicographic ordering:
row₁ ≤lex row₂ ≤lex ... ≤lex rowₙ

### **Stochastic Constraint Programming**

**Chance Constraints:**
P(g(x, ξ) ≤ 0) ≥ 1 - α

where ξ is a random variable and α is the violation probability.

**Scenario-based Formulation:**
∀scenario s: g(x, ξₛ) ≤ 0

**Robust Optimization:**
min max f(x, ξ)
s.t. g(x, ξ) ≤ 0 for all ξ in uncertainty set U

## 📊 Theoretical Performance Bounds

### **Lower Bounds**

**Information-Theoretic Bounds:**
Any algorithm solving CSP must examine Ω(log|Solutions|) bits.

**Exponential Time Hypothesis (ETH):**
3-SAT cannot be solved in time 2^o(n).

### **Upper Bounds**

**Backtracking with Consistency:**
Time complexity often improved by consistency preprocessing.

**Parameterized Algorithms:**
FPT algorithms for specific parameters (treewidth, feedback vertex set).

---

**Understanding these mathematical foundations provides the theoretical framework for designing efficient constraint programming algorithms and analyzing their performance guarantees.**
