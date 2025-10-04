# Formal Definitions in Constraint Programming

This document provides rigorous mathematical definitions for the core concepts in constraint programming, establishing the formal foundation for understanding CSPs, COPs, and related optimization problems.

## 📋 Table of Contents

1. [Basic Definitions](#basic-definitions)
2. [Constraint Satisfaction Problems](#constraint-satisfaction-problems)
3. [Constraint Optimization Problems](#constraint-optimization-problems)
4. [Variable and Domain Definitions](#variable-and-domain-definitions)
5. [Constraint Definitions](#constraint-definitions)
6. [Solution Concepts](#solution-concepts)
7. [Problem Transformations](#problem-transformations)

## Basic Definitions

### **Alphabet and Notation**

**Sets:**
- ℕ = {0, 1, 2, ...} (natural numbers)
- ℤ = {..., -2, -1, 0, 1, 2, ...} (integers)
- ℝ = real numbers
- [n] = {1, 2, ..., n} for n ∈ ℕ

**Functions:**
- f: A → B denotes a function from set A to set B
- f⁻¹ denotes the inverse function (when it exists)
- |A| denotes the cardinality of set A

**Relations:**
- R ⊆ A × B denotes a binary relation from A to B
- R(x, y) means (x, y) ∈ R
- R⁻¹ = {(y, x) | (x, y) ∈ R} (inverse relation)

## Constraint Satisfaction Problems

### **Core Definition**

**Definition 1 (Constraint Satisfaction Problem):**
A Constraint Satisfaction Problem (CSP) is a triple P = (X, D, C) where:

- **X = {x₁, x₂, ..., xₙ}** is a finite set of variables
- **D = {D₁, D₂, ..., Dₙ}** is a set of domains where Dᵢ ⊆ U for some universe U
- **C = {c₁, c₂, ..., cₘ}** is a finite set of constraints

**Domain Constraint:**
For each variable xᵢ ∈ X, the domain Dᵢ specifies the set of values that xᵢ can take.

**Constraint Definition:**
Each constraint cᵢ ∈ C is defined as:
- **Scope:** var(cᵢ) ⊆ X (the variables involved in the constraint)
- **Relation:** rel(cᵢ) ⊆ ×_{xⱼ ∈ var(cᵢ)} Dⱼ (the allowed combinations)

### **Constraint Types**

**Definition 2 (Unary Constraint):**
A constraint c is unary if |var(c)| = 1.

**Definition 3 (Binary Constraint):**
A constraint c is binary if |var(c)| = 2.

**Definition 4 (n-ary Constraint):**
A constraint c is n-ary if |var(c)| = n.

**Definition 5 (Global Constraint):**
A constraint c is global if it involves all variables: var(c) = X.

### **Constraint Graph**

**Definition 6 (Constraint Graph):**
For a CSP P = (X, D, C), the constraint graph G = (V, E) is defined as:
- V = X (vertices are variables)
- E = {(xᵢ, xⱼ) | ∃c ∈ C such that {xᵢ, xⱼ} ⊆ var(c)}

**Definition 7 (Hypergraph):**
For CSPs with n-ary constraints (n > 2), the constraint hypergraph H = (V, E) is:
- V = X
- E = {var(c) | c ∈ C}

## Constraint Optimization Problems

### **Core Definition**

**Definition 8 (Constraint Optimization Problem):**
A Constraint Optimization Problem (COP) is a quadruple P = (X, D, C, f) where:
- (X, D, C) is a CSP (the underlying constraint satisfaction problem)
- f: A → ℝ is the objective function where A is the set of all solutions

**Definition 9 (Feasible Solution):**
An assignment A: X → ⋃D is feasible if:
- ∀xᵢ ∈ X: A(xᵢ) ∈ Dᵢ (domain consistency)
- ∀cᵢ ∈ C: (A(x₁), A(x₂), ..., A(xₖ)) ∈ rel(cᵢ) where var(cᵢ) = {x₁, x₂, ..., xₖ}

**Definition 10 (Optimal Solution):**
For a COP P = (X, D, C, f):
- **Minimization:** A* ∈ argmin_{A∈Feasible(P)} f(A)
- **Maximization:** A* ∈ argmax_{A∈Feasible(P)} f(A)

### **Objective Function Types**

**Definition 11 (Linear Objective):**
f(A) = Σᵢ wᵢ · A(xᵢ) where wᵢ ∈ ℝ are weights

**Definition 12 (Quadratic Objective):**
f(A) = Σᵢⱼ wᵢⱼ · A(xᵢ) · A(xⱼ) where wᵢⱼ ∈ ℝ

**Definition 13 (Lexicographic Objective):**
f(A) = (f₁(A), f₂(A), ..., fₖ(A)) where f₁, f₂, ..., fₖ are component objectives

## Variable and Domain Definitions

### **Variable Types**

**Definition 14 (Finite Domain Variable):**
A variable xᵢ has finite domain if |Dᵢ| < ∞.

**Definition 15 (Boolean Variable):**
A variable xᵢ is boolean if Dᵢ = {0, 1} or Dᵢ = {false, true}.

**Definition 16 (Integer Variable):**
A variable xᵢ is integer if Dᵢ ⊆ ℤ.

**Definition 17 (Continuous Variable):**
A variable xᵢ is continuous if Dᵢ ⊆ ℝ.

### **Domain Operations**

**Definition 18 (Domain Intersection):**
For domains D₁ and D₂: D₁ ∩ D₂ = {x | x ∈ D₁ and x ∈ D₂}

**Definition 19 (Domain Union):**
For domains D₁ and D₂: D₁ ∪ D₂ = {x | x ∈ D₁ or x ∈ D₂}

**Definition 20 (Domain Restriction):**
For domain D and constraint c: D|_c = {x ∈ D | x satisfies c}

## Constraint Definitions

### **Constraint Satisfaction**

**Definition 21 (Constraint Satisfaction):**
A constraint c is satisfied by assignment A if:
(A(x₁), A(x₂), ..., A(xₖ)) ∈ rel(c) where var(c) = {x₁, x₂, ..., xₖ}

**Definition 22 (Constraint Violation):**
A constraint c is violated by assignment A if it is not satisfied.

### **Common Constraint Types**

**Definition 23 (Equality Constraint):**
c(xᵢ, xⱼ) = {(a, b) | a = b} where a ∈ Dᵢ, b ∈ Dⱼ

**Definition 24 (Inequality Constraint):**
c(xᵢ, xⱼ) = {(a, b) | a ≠ b} where a ∈ Dᵢ, b ∈ Dⱼ

**Definition 25 (AllDifferent Constraint):**
For variables {x₁, x₂, ..., xₖ}:
AllDifferent(x₁, x₂, ..., xₖ) = {(a₁, a₂, ..., aₖ) | aᵢ ≠ aⱼ for all i ≠ j}

**Definition 26 (Element Constraint):**
Element(i, [a₁, a₂, ..., aₙ], x) = {(i, x) | x = aᵢ and 1 ≤ i ≤ n}

### **Global Constraints**

**Definition 27 (Global Constraint):**
A constraint c is global if it involves multiple variables and cannot be decomposed into binary constraints without exponential blowup.

**Definition 28 (Cumulative Constraint):**
For tasks with start times, durations, and resource requirements:
Cumulative([s₁, s₂, ..., sₙ], [d₁, d₂, ..., dₙ], [r₁, r₂, ..., rₙ], C) =
{assignments | Σ_{i: sᵢ ≤ t < sᵢ + dᵢ} rᵢ ≤ C for all time t}

## Solution Concepts

### **Complete Solutions**

**Definition 29 (Complete Assignment):**
An assignment A: X → ⋃D is complete if ∀xᵢ ∈ X: A(xᵢ) is defined.

**Definition 30 (Partial Assignment):**
An assignment A: X → ⋃D ∪ {⊥} is partial if ∃xᵢ ∈ X: A(xᵢ) = ⊥ (undefined).

**Definition 31 (Solution):**
A complete assignment A is a solution if it satisfies all constraints.

### **Solution Properties**

**Definition 32 (Unique Solution):**
A CSP has a unique solution if there exists exactly one solution.

**Definition 33 (Multiple Solutions):**
A CSP has multiple solutions if there exist at least two different solutions.

**Definition 34 (No Solution):**
A CSP has no solution if the set of solutions is empty.

### **Solution Quality**

**Definition 35 (Optimality):**
For a COP, a solution A* is optimal if:
- **Minimization:** f(A*) ≤ f(A) for all feasible solutions A
- **Maximization:** f(A*) ≥ f(A) for all feasible solutions A

**Definition 36 (Approximate Solution):**
For a COP with optimal value OPT, a solution A is α-approximate if:
- **Minimization:** f(A) ≤ α · OPT
- **Maximization:** f(A) ≥ (1/α) · OPT

## Problem Transformations

### **Problem Equivalence**

**Definition 37 (Problem Equivalence):**
Two CSPs P₁ = (X₁, D₁, C₁) and P₂ = (X₂, D₂, C₂) are equivalent if:
- They have the same set of solutions
- There exists a bijection between their solution sets

**Definition 38 (Problem Reduction):**
CSP P₁ reduces to CSP P₂ (P₁ ≤ P₂) if:
- Any solution to P₂ can be transformed to a solution to P₁
- The transformation is computable in polynomial time

### **Common Transformations**

**Definition 39 (Dual Transformation):**
For a CSP P = (X, D, C), the dual CSP P' = (C, D', C') where:
- Variables are constraints from P
- Domains are the possible constraint relations
- Constraints ensure consistency between original variables

**Definition 40 (Hidden Variable Transformation):**
For a CSP P = (X, D, C), introduce hidden variables Y and constraints C' to create P' = (X ∪ Y, D ∪ D', C ∪ C') such that P and P' are equivalent.

### **Problem Decomposition**

**Definition 41 (Problem Decomposition):**
A CSP P = (X, D, C) decomposes into subproblems P₁, P₂, ..., Pₖ if:
- X = ⋃ᵢ Xᵢ where Xᵢ are disjoint
- Each Pᵢ = (Xᵢ, Dᵢ, Cᵢ) is a valid CSP
- Solutions to P can be constructed from solutions to Pᵢ

**Definition 42 (Tree Decomposition):**
A tree decomposition of CSP P is a tree T = (V, E) where:
- Each node v ∈ V corresponds to a subset Xᵥ ⊆ X
- ⋃ᵥ Xᵥ = X
- For each constraint c ∈ C, there exists a node v such that var(c) ⊆ Xᵥ
- For each variable x ∈ X, the set {v | x ∈ Xᵥ} forms a connected subtree

## Advanced Concepts

### **Soft Constraints**

**Definition 43 (Soft Constraint):**
A soft constraint c is a constraint with an associated weight w(c) ∈ ℝ⁺ representing its importance.

**Definition 44 (Weighted CSP):**
A Weighted CSP (WCSP) is a tuple (X, D, C, W) where:
- (X, D, C) is a CSP
- W: C → ℝ⁺ assigns weights to constraints

**Definition 45 (Soft Solution):**
For a WCSP, a solution A has cost:
cost(A) = Σ_{c ∈ C: A violates c} w(c)

### **Stochastic Constraints**

**Definition 46 (Chance Constraint):**
A chance constraint has the form:
P(g(x, ξ) ≤ 0) ≥ 1 - α
where ξ is a random variable and α ∈ [0, 1] is the violation probability.

**Definition 47 (Stochastic CSP):**
A Stochastic CSP (SCSP) extends CSP with:
- Random variables ξ₁, ξ₂, ..., ξₖ
- Chance constraints involving both decision variables and random variables

---

**These formal definitions provide the mathematical foundation for understanding, analyzing, and implementing constraint programming algorithms and systems.**
