# Optimization Theory in Constraint Programming

This document covers the mathematical foundations of optimization in constraint programming, including linear programming, duality theory, approximation algorithms, and advanced optimization techniques.

## 📋 Table of Contents

1. [Linear Programming Foundations](#linear-programming-foundations)
2. [Duality Theory](#duality-theory)
3. [Integer Programming](#integer-programming)
4. [Approximation Algorithms](#approximation-algorithms)
5. [Lagrangian Relaxation](#lagrangian-relaxation)
6. [Cutting Plane Methods](#cutting-plane-methods)
7. [Branch and Cut](#branch-and-cut)

## Linear Programming Foundations

### **Linear Programming Formulation**

**Definition 1 (Linear Program):**
A linear program (LP) is an optimization problem of the form:

*This code block defines the standard mathematical formulation of a linear programming problem. It shows the canonical form with an objective function to minimize, linear inequality constraints, and non-negativity constraints on all variables. This is the foundation for all linear optimization problems.*
```
minimize: c^T x
subject to: Ax ≤ b
           x ≥ 0
```
where:
- x ∈ ℝⁿ is the decision variable vector
- c ∈ ℝⁿ is the objective coefficient vector
- A ∈ ℝᵐˣⁿ is the constraint matrix
- b ∈ ℝᵐ is the right-hand side vector

**Definition 2 (Standard Form):**
The standard form of an LP is:

*This code block shows the standard form of a linear program where all constraints are equalities rather than inequalities. This form is essential for the simplex method and other algorithmic approaches, as it provides a consistent mathematical structure for optimization algorithms.*
```
minimize: c^T x
subject to: Ax = b
           x ≥ 0
```

**Definition 3 (Dual Form):**
The dual of the LP above is:

*This code block presents the dual linear program, which is derived from the primal problem through a systematic transformation. The dual provides important theoretical insights and practical bounds for optimization problems, with the dual variables representing shadow prices of the primal constraints.*
```
maximize: b^T y
subject to: A^T y ≤ c
           y ≥ 0
```

### **Fundamental Theorems**

**Theorem 1 (Fundamental Theorem of Linear Programming):**
For any LP, exactly one of the following holds:
1. The LP has an optimal solution
2. The LP is infeasible
3. The LP is unbounded

**Theorem 2 (Strong Duality):**
If both primal and dual LPs have optimal solutions, then:
c^T x* = b^T y*
where x* and y* are optimal solutions.

**Theorem 3 (Complementary Slackness):**
For optimal solutions x* and y*:
- x*ᵢ > 0 ⟹ (A^T y*)ᵢ = cᵢ
- y*ᵢ > 0 ⟹ (Ax*)ᵢ = bᵢ

### **Simplex Method**

**Algorithm 1 (Simplex Method):**

*This code block implements the classic simplex algorithm for solving linear programs. The algorithm iteratively moves from one basic feasible solution to another by pivoting operations, improving the objective value at each step until optimality is reached. It's the foundation of linear programming solvers.*
```
function Simplex(c, A, b):
    // Convert to standard form
    (A', b', c') = convert_to_standard_form(A, b, c)
    
    // Find initial basic feasible solution
    x = find_initial_bfs(A', b')
    
    while True:
        // Check optimality
        if all_reduced_costs_non_negative(x):
            return x
        
        // Choose entering variable
        entering = choose_entering_variable(x)
        
        // Choose leaving variable
        leaving = choose_leaving_variable(x, entering)
        
        // Pivot
        x = pivot(x, entering, leaving)
```

**Properties:**
- **Time Complexity:** Exponential in worst case, polynomial in practice
- **Space Complexity:** O(mn) for tableau
- **Correctness:** Finds optimal solution if it exists

## Duality Theory

### **Weak and Strong Duality**

**Theorem 4 (Weak Duality):**
For any feasible solutions x of the primal and y of the dual:
c^T x ≥ b^T y

**Theorem 5 (Strong Duality):**
If the primal LP has an optimal solution, then the dual also has an optimal solution and their objective values are equal.

**Corollary 1 (Duality Gap):**
The duality gap is c^T x - b^T y ≥ 0 for any feasible solutions.

### **Dual Interpretation**

**Definition 4 (Shadow Prices):**
The dual variables y* represent the shadow prices of the primal constraints, indicating how much the objective value would change if the right-hand side bᵢ were increased by one unit.

**Definition 5 (Reduced Costs):**
The reduced cost of variable xⱼ is cⱼ - (A^T y*)ⱼ, representing the cost of increasing xⱼ from its current value.

### **Complementary Slackness Conditions**

**Theorem 6 (Complementary Slackness):**
For optimal solutions x* and y*:
1. x*ᵢ > 0 ⟹ (A^T y*)ᵢ = cᵢ
2. (A^T y*)ᵢ < cᵢ ⟹ x*ᵢ = 0
3. y*ᵢ > 0 ⟹ (Ax*)ᵢ = bᵢ
4. (Ax*)ᵢ < bᵢ ⟹ y*ᵢ = 0

## Integer Programming

### **Integer Linear Programming**

**Definition 6 (Integer Linear Program):**
An integer linear program (ILP) is:

*This code block defines an integer linear program where all decision variables must take integer values. This constraint makes the problem significantly harder to solve than continuous linear programs, requiring specialized algorithms like branch-and-bound or cutting plane methods.*
```
minimize: c^T x
subject to: Ax ≤ b
           x ∈ ℤⁿ
```

**Definition 7 (Mixed Integer Linear Program):**
A mixed integer linear program (MILP) is:

*This code block defines a mixed integer linear program where only a subset of variables must be integer while others can be continuous. This formulation is common in practical optimization problems where some decisions are discrete (like choosing items) while others are continuous (like quantities).*
```
minimize: c^T x
subject to: Ax ≤ b
           xᵢ ∈ ℤ for i ∈ I
           xⱼ ∈ ℝ for j ∉ I
```

### **LP Relaxation**

**Definition 8 (LP Relaxation):**
The LP relaxation of an ILP is obtained by relaxing the integrality constraints:

*This code block shows how to create a linear programming relaxation of an integer program by removing the integrality constraints. This relaxation provides a lower bound for the original problem and is the starting point for branch-and-bound algorithms.*
```
minimize: c^T x
subject to: Ax ≤ b
           x ≥ 0
```

**Theorem 7 (LP Relaxation Bound):**
The optimal value of the LP relaxation provides a lower bound for the ILP.

### **Branch and Bound for ILP**

**Algorithm 2 (Branch and Bound for ILP):**

*This code block implements the branch-and-bound algorithm for solving integer linear programs. The algorithm recursively divides the problem into subproblems by branching on fractional variables, using the LP relaxation to provide bounds and prune unpromising branches. It's the fundamental method for solving integer programming problems.*
```
function BranchAndBound(ILP):
    // Solve LP relaxation
    x_lp = solve_lp_relaxation(ILP)
    
    if x_lp is integer:
        return x_lp
    
    // Choose fractional variable
    var = choose_fractional_variable(x_lp)
    
    // Create two subproblems
    subproblem1 = add_constraint(ILP, var ≤ floor(x_lp[var]))
    subproblem2 = add_constraint(ILP, var ≥ ceil(x_lp[var]))
    
    // Recursively solve subproblems
    solution1 = BranchAndBound(subproblem1)
    solution2 = BranchAndBound(subproblem2)
    
    return best_solution(solution1, solution2)
```

## Approximation Algorithms

### **Approximation Ratio**

**Definition 9 (Approximation Ratio):**
For a minimization problem, an algorithm A is an α-approximation if:
A(I) ≤ α · OPT(I)
for all instances I, where OPT(I) is the optimal value.

**Definition 10 (PTAS):**
A Polynomial-Time Approximation Scheme (PTAS) is an algorithm that, for any ε > 0, produces a (1 + ε)-approximate solution in time polynomial in the input size.

**Definition 11 (FPTAS):**
A Fully Polynomial-Time Approximation Scheme (FPTAS) is a PTAS where the running time is polynomial in both the input size and 1/ε.

### **Classic Approximation Algorithms**

**Algorithm 3 (2-Approximation for Vertex Cover):**

*This code block implements a simple greedy algorithm for the vertex cover problem. The algorithm repeatedly selects an arbitrary edge and adds both endpoints to the cover, then removes all edges incident to those vertices. This greedy approach guarantees a solution within twice the optimal size.*
```
function VertexCoverApprox(G):
    C = {}
    E' = E
    
    while E' is not empty:
        (u, v) = arbitrary edge in E'
        C = C ∪ {u, v}
        E' = E' \ {edges incident to u or v}
    
    return C
```

**Theorem 8 (Vertex Cover Approximation):**
The algorithm above is a 2-approximation for Vertex Cover.

**Algorithm 4 (3/2-Approximation for Metric TSP):**

*This code block implements Christofides' algorithm for the metric traveling salesman problem. The algorithm constructs a minimum spanning tree, finds an Eulerian tour, and then shortcuts it to create a Hamiltonian cycle. This approach provides a 3/2-approximation for metric TSP instances.*
```
function MetricTSPApprox(G):
    // Find minimum spanning tree
    MST = find_mst(G)
    
    // Find Eulerian tour
    tour = find_eulerian_tour(MST)
    
    // Shortcut to get Hamiltonian cycle
    hamiltonian = shortcut(tour)
    
    return hamiltonian
```

**Theorem 9 (Metric TSP Approximation):**
Christofides' algorithm is a 3/2-approximation for Metric TSP.

### **LP Rounding**

**Algorithm 5 (LP Rounding for Set Cover):**

*This code block implements LP rounding for the set cover problem. The algorithm solves the linear programming relaxation and then rounds fractional solutions using a threshold-based approach. This method provides provable approximation guarantees for the set cover problem.*
```
function SetCoverLP(G):
    // Solve LP relaxation
    x_lp = solve_lp_relaxation(set_cover_lp)
    
    // Round fractional solutions
    for each set S:
        if x_lp[S] ≥ 1/f:
            x[S] = 1
        else:
            x[S] = 0
    
    return x
```

**Theorem 10 (Set Cover LP Rounding):**
LP rounding gives an f-approximation for Set Cover, where f is the maximum frequency of any element.

## Lagrangian Relaxation

### **Lagrangian Function**

**Definition 12 (Lagrangian Function):**
For an optimization problem:

*This code block shows the general form of a constrained optimization problem and its corresponding Lagrangian function. The Lagrangian incorporates the constraints into the objective function using Lagrange multipliers, transforming the constrained problem into an unconstrained one.*
```
minimize: f(x)
subject to: g(x) ≤ 0
           h(x) = 0
```
The Lagrangian function is:
L(x, λ, μ) = f(x) + λ^T g(x) + μ^T h(x)
where λ ≥ 0 and μ are Lagrange multipliers.

**Definition 13 (Lagrangian Dual):**
The Lagrangian dual is:

*This code block defines the Lagrangian dual problem, which maximizes the dual function over the Lagrange multipliers. The dual provides a lower bound for the original problem and is central to duality theory in optimization.*
```
maximize: d(λ, μ)
subject to: λ ≥ 0
```
where d(λ, μ) = min_x L(x, λ, μ).

### **Duality Gap**

**Theorem 11 (Weak Duality):**
For any feasible x and λ ≥ 0, μ:
f(x) ≥ d(λ, μ)

**Theorem 12 (Strong Duality):**
If the primal problem is convex and satisfies Slater's condition, then:
f(x*) = d(λ*, μ*)
where x* and (λ*, μ*) are optimal solutions.

### **Subgradient Method**

**Algorithm 6 (Subgradient Method):**

*This code block implements the subgradient method for solving Lagrangian dual problems. The algorithm iteratively updates the Lagrange multipliers using subgradient information, with adaptive step sizes to ensure convergence. This method is widely used for solving large-scale optimization problems with complicating constraints.*
```
function SubgradientMethod(problem):
    λ = initial_multipliers
    step_size = initial_step_size
    
    for iteration = 1 to max_iterations:
        // Solve Lagrangian subproblem
        x = solve_lagrangian_subproblem(λ)
        
        // Compute subgradient
        g = compute_subgradient(x, λ)
        
        // Update multipliers
        λ = max(0, λ + step_size * g)
        
        // Update step size
        step_size = step_size * decay_factor
    
    return x, λ
```

## Cutting Plane Methods

### **Valid Inequalities**

**Definition 14 (Valid Inequality):**
An inequality a^T x ≤ b is valid for a polyhedron P if it is satisfied by all points in P.

**Definition 15 (Cutting Plane):**
A cutting plane is a valid inequality that cuts off the current fractional solution.

### **Gomory Cuts**

**Algorithm 7 (Gomory Cuts):**

*This code block implements the Gomory cutting plane method for integer linear programming. The algorithm iteratively generates valid inequalities (cuts) that eliminate fractional solutions, forcing the LP relaxation toward integer solutions. This method is guaranteed to converge to the optimal integer solution.*
```
function GomoryCuts(ILP):
    x_lp = solve_lp_relaxation(ILP)
    
    while x_lp is not integer:
        // Choose fractional variable
        var = choose_fractional_variable(x_lp)
        
        // Generate Gomory cut
        cut = generate_gomory_cut(var, x_lp)
        
        // Add cut to problem
        ILP = add_constraint(ILP, cut)
        
        // Re-solve
        x_lp = solve_lp_relaxation(ILP)
    
    return x_lp
```

**Theorem 13 (Gomory Cuts Convergence):**
Gomory cuts converge to the optimal integer solution in a finite number of iterations.

### **Chvátal-Gomory Cuts**

**Definition 16 (Chvátal-Gomory Cut):**
For a constraint Σᵢ aᵢxᵢ ≤ b, the Chvátal-Gomory cut is:

*This code block defines Chvátal-Gomory cuts, which are derived by taking the floor of coefficients and the right-hand side of constraints. These cuts are valid for the integer hull of the polyhedron and are fundamental to cutting plane methods in integer programming.*
Σᵢ ⌊aᵢ⌋xᵢ ≤ ⌊b⌋

**Theorem 14 (Chvátal-Gomory Cuts):**
Chvátal-Gomory cuts are valid for the integer hull of the polyhedron.

## Branch and Cut

### **Combined Approach**

**Algorithm 8 (Branch and Cut):**

*This code block implements the branch-and-cut algorithm, which combines branch-and-bound with cutting plane methods. The algorithm first tries to improve the LP relaxation with cutting planes, then branches on fractional variables if necessary. This hybrid approach is the state-of-the-art method for solving integer linear programs.*
```
function BranchAndCut(ILP):
    // Solve LP relaxation
    x_lp = solve_lp_relaxation(ILP)
    
    if x_lp is integer:
        return x_lp
    
    // Generate cutting planes
    cuts = generate_cutting_planes(ILP, x_lp)
    ILP = add_constraints(ILP, cuts)
    
    // Re-solve with cuts
    x_lp = solve_lp_relaxation(ILP)
    
    if x_lp is integer:
        return x_lp
    
    // Branch on fractional variable
    var = choose_fractional_variable(x_lp)
    
    // Create subproblems
    subproblem1 = add_constraint(ILP, var ≤ floor(x_lp[var]))
    subproblem2 = add_constraint(ILP, var ≥ ceil(x_lp[var]))
    
    // Recursively solve
    solution1 = BranchAndCut(subproblem1)
    solution2 = BranchAndCut(subproblem2)
    
    return best_solution(solution1, solution2)
```

### **Cut Selection**

**Definition 17 (Cut Selection Criteria):**
1. **Violation:** Choose cuts that are most violated by the current solution
2. **Orthogonality:** Choose cuts that are orthogonal to previous cuts
3. **Stability:** Choose cuts that improve the LP bound significantly

**Algorithm 9 (Cut Selection):**

*This code block implements a cut selection strategy for branch-and-cut algorithms. The algorithm evaluates candidate cuts based on their violation of the current solution and selects the most promising ones while limiting the total number of cuts to maintain computational efficiency.*
```
function SelectCuts(ILP, x_lp, candidate_cuts):
    selected_cuts = {}
    
    for cut in candidate_cuts:
        violation = compute_violation(cut, x_lp)
        if violation > threshold:
            selected_cuts.add(cut)
    
    // Limit number of cuts
    if |selected_cuts| > max_cuts:
        selected_cuts = select_best_cuts(selected_cuts, max_cuts)
    
    return selected_cuts
```

## Advanced Optimization Techniques

### **Column Generation**

**Algorithm 10 (Column Generation):**

*This code block implements the column generation algorithm for solving large-scale linear programs with exponentially many variables. The algorithm iteratively solves a restricted master problem and generates new columns (variables) by solving a pricing subproblem, adding only profitable columns to improve the solution.*
```
function ColumnGeneration(problem):
    // Start with initial columns
    columns = initial_columns
    
    while True:
        // Solve restricted master problem
        x = solve_restricted_master(columns)
        
        // Solve pricing problem
        new_column = solve_pricing_problem(x)
        
        if new_column is profitable:
            columns.add(new_column)
        else:
            break
    
    return x
```

**Properties:**
- **Time Complexity:** Depends on pricing problem
- **Space Complexity:** O(number of columns)
- **Advantage:** Handles problems with exponentially many variables

### **Benders Decomposition**

**Algorithm 11 (Benders Decomposition):**

*This code block implements Benders decomposition for solving large-scale optimization problems with complicating variables. The algorithm alternates between solving a master problem and subproblems, generating cuts to iteratively improve the solution. This method is particularly effective for problems with block structure.*
```
function BendersDecomposition(problem):
    // Initialize master problem
    master = create_master_problem(problem)
    
    while True:
        // Solve master problem
        x = solve_master(master)
        
        // Solve subproblem
        (y, feasibility_cut) = solve_subproblem(x)
        
        if subproblem is feasible:
            if optimality_cut is tight:
                return x, y
            else:
                master.add(optimality_cut)
        else:
            master.add(feasibility_cut)
```

**Properties:**
- **Time Complexity:** Depends on subproblem
- **Space Complexity:** O(number of cuts)
- **Advantage:** Handles problems with complicating variables

### **Semidefinite Programming**

**Definition 18 (Semidefinite Program):**
A semidefinite program (SDP) is:

*This code block defines a semidefinite program, which is a generalization of linear programming where the decision variable is a matrix that must be positive semidefinite. SDPs provide powerful relaxations for many combinatorial optimization problems and are solved using interior-point methods.*
```
minimize: C • X
subject to: Aᵢ • X = bᵢ for i = 1, ..., m
           X ⪰ 0
```
where X ⪰ 0 means X is positive semidefinite.

**Theorem 15 (SDP Relaxation):**
SDP relaxations often provide tighter bounds than LP relaxations for combinatorial optimization problems.

---

**Optimization theory provides the mathematical foundation for understanding and solving complex constraint programming problems, enabling the development of efficient algorithms and approximation schemes.**
