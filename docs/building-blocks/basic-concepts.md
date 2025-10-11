# Basic Concepts: Foundation of Constraint Programming – Variables, Domains, Constraints, and Solutions

This document provides the fundamental concepts of constraint programming, serving as the foundation for understanding more advanced topics. It covers the core building blocks that every CP practitioner must master before tackling complex problems.

## 📋 Table of Contents

1. [Variables and Domains](#variables-and-domains)
2. [Constraints](#constraints)
3. [Solutions](#solutions)
4. [Problem Types](#problem-types)
5. [Manual vs Framework Implementation](#manual-vs-framework-implementation)
6. [Common Pitfalls](#common-pitfalls)

## Variables and Domains

Variables represent the unknowns in your problem that the solver 
needs to determine values for.

### **Variable Definition**

**Definition 1 (Variable):**
A variable in constraint programming is a symbolic placeholder that can take on values from a specified domain. Variables represent the unknowns in a problem that we want to determine.

**Notation:**
- `x` ∈ D where D is the domain of x
- `x[i]` for indexed variables
- `x[i][j]` for multi-dimensional variables

### **Domain Types**

**Definition 2 (Domain):**
The domain of a variable is the set of all possible values that the variable can take.

**Common Domain Types:**

1. **Finite Domain (FD):**
   ```
   x ∈ {1, 2, 3, 4, 5}
   ```

2. **Boolean Domain:**
   ```
   x ∈ {0, 1} or x ∈ {false, true}
   ```

3. **Integer Domain:**
   ```
   x ∈ {1, 2, ..., 100}
   ```

4. **Continuous Domain:**
   ```
   x ∈ [0, 10] (real numbers)
   ```

### **Domain Operations**

**Definition 3 (Domain Operations):**
- **Intersection:** D₁ ∩ D₂ = {x | x ∈ D₁ and x ∈ D₂}
- **Union:** D₁ ∪ D₂ = {x | x ∈ D₁ or x ∈ D₂}
- **Restriction:** D|_c = {x ∈ D | x satisfies constraint c}

## Constraints

### **Constraint Definition**

Constraints define the relationships between variables that must 
be satisfied.

**Definition 4 (Constraint):**
A constraint is a logical relationship between variables that restricts the possible combinations of values they can take.

**Constraint Types:**

1. **Unary Constraints:**
   ```
   x > 5
   x ∈ {1, 3, 5, 7}
   ```

2. **Binary Constraints:**
   ```
   x ≠ y
   x + y = 10
   ```

3. **n-ary Constraints:**
   ```
   x + y + z = 15
   AllDifferent(x, y, z)
   ```

### **Constraint Satisfaction**

**Definition 5 (Constraint Satisfaction):**
A constraint is satisfied by an assignment if the assignment makes the constraint true.

**Example:**
- Constraint: `x + y = 10`
- Assignment: `x = 3, y = 7`
- Result: `3 + 7 = 10` ✓ (satisfied)

### **Global Constraints**

**Definition 6 (Global Constraints):**
Global constraints are high-level constraints that capture common patterns and provide efficient propagation.

**Common Global Constraints:**

1. **AllDifferent:**
   ```
   AllDifferent(x₁, x₂, ..., xₙ)
   ```
   Ensures all variables have different values.

2. **Cumulative:**
   ```
   Cumulative([start₁, start₂, ...], [duration₁, duration₂, ...], [resource₁, resource₂, ...], capacity)
   ```
   Ensures resource capacity is not exceeded.

3. **Element:**
   ```
   Element(index, [a₁, a₂, ..., aₙ], value)
   ```
   Ensures `value = a[index]`.

## Solutions

### **Solution Definition**

**Definition 7 (Solution):**
A solution to a constraint satisfaction problem is a complete assignment of values to all variables that satisfies all constraints.

**Solution Properties:**
- **Complete:** All variables have assigned values
- **Consistent:** All constraints are satisfied
- **Valid:** Assignment respects all domain restrictions

### **Solution Types**

1. **Feasible Solution:**
   Any assignment that satisfies all constraints

2. **Optimal Solution:**
   A feasible solution that optimizes an objective function

3. **Unique Solution:**
   The only solution that exists

4. **Multiple Solutions:**
   Several different valid assignments

## Problem Types

### **Constraint Satisfaction Problem (CSP)**

**Definition 8 (CSP):**
A CSP is a triple (X, D, C) where:
- X = {x₁, x₂, ..., xₙ} is a set of variables
- D = {D₁, D₂, ..., Dₙ} is a set of domains
- C = {c₁, c₂, ..., cₘ} is a set of constraints

**CSP Example:**

This example shows a simple constraint satisfaction problem with three variables, each having a domain of {1, 2, 3, 4}, and three binary constraints ensuring all variables have different values. This is a classic graph coloring problem in disguise.

```
Variables: x, y, z ∈ {1, 2, 3, 4}
Constraints: x ≠ y, y ≠ z, x ≠ z
```

### **Constraint Optimization Problem (COP)**

**Definition 9 (COP):**
A COP extends a CSP with an objective function to minimize or maximize.

**COP Example:**

This example extends the CSP with an objective function to minimize the sum of all variables. It demonstrates how constraint optimization problems combine constraint satisfaction with optimization goals, requiring the solver to find the best solution among all feasible ones.

```
Variables: x, y, z ∈ {1, 2, 3, 4}
Constraints: x ≠ y, y ≠ z, x ≠ z
Objective: Minimize x + y + z
```

## Manual vs Framework Implementation

### **Manual Implementation Example: Sudoku Solver**

**Problem:** Solve a 9×9 Sudoku puzzle

**Manual Implementation (80+ lines):**

This manual Sudoku solver implements backtracking search with explicit constraint checking. It manually validates each number placement by checking row, column, and 3x3 box constraints, demonstrating the complexity of manual constraint programming implementation.

```python
def manual_sudoku_solver(grid):
    """Manual backtracking solver for Sudoku"""
    
    def is_valid(grid, row, col, num):
        # Check row
        for x in range(9):
            if grid[row][x] == num:
                return False
        
        # Check column
        for x in range(9):
            if grid[x][col] == num:
                return False
        
        # Check 3x3 box
        start_row = row - row % 3
        start_col = col - col % 3
        for i in range(3):
            for j in range(3):
                if grid[i + start_row][j + start_col] == num:
                    return False
        
        return True
    
    def solve(grid):
        for row in range(9):
            for col in range(9):
                if grid[row][col] == 0:
                    for num in range(1, 10):
                        if is_valid(grid, row, col, num):
                            grid[row][col] = num
                            if solve(grid):
                                return True
                            grid[row][col] = 0
                    return False
        return True
    
    return solve(grid)
```

**Framework Implementation (20 lines):**

This framework-based Sudoku solver uses constraint programming libraries to automatically handle constraint propagation and search. It creates variables for empty cells, adds AllDifferent constraints for rows, columns, and boxes, then lets the framework solve the problem efficiently.

```python
def framework_sudoku_solver(grid):
    """CP framework solver for Sudoku"""
    from ortools.sat.python import cp_model
    
    model = cp_model.CpModel()
    solver = cp_model.CpSolver()
    
    # Create variables
    cells = {}
    for i in range(9):
        for j in range(9):
            if grid[i][j] == 0:
                cells[(i, j)] = model.NewIntVar(1, 9, f'cell_{i}_{j}')
            else:
                cells[(i, j)] = model.NewIntVar(grid[i][j], grid[i][j], f'cell_{i}_{j}')
    
    # Add constraints
    for i in range(9):
        # Row constraints
        row_vars = [cells[(i, j)] for j in range(9)]
        model.AddAllDifferent(row_vars)
        
        # Column constraints
        col_vars = [cells[(j, i)] for j in range(9)]
        model.AddAllDifferent(col_vars)
    
    # Box constraints
    for box_row in range(3):
        for box_col in range(3):
            box_vars = []
            for i in range(3):
                for j in range(3):
                    box_vars.append(cells[(box_row*3 + i, box_col*3 + j)])
            model.AddAllDifferent(box_vars)
    
    # Solve
    status = solver.Solve(model)
    if status == cp_model.OPTIMAL:
        return [[solver.Value(cells[(i, j)]) for j in range(9)] for i in range(9)]
    return None
```

### **Framework Advantages**

1. **Automatic Constraint Propagation:**
   - Frameworks handle constraint propagation automatically
   - Manual implementation requires explicit constraint checking

2. **Optimized Search:**
   - Frameworks use sophisticated search strategies
   - Manual implementation uses basic backtracking

3. **Clean Modeling:**
   - Frameworks provide high-level constraint expressions
   - Manual implementation requires low-level constraint checking

4. **Maintainability:**
   - Framework code is easier to understand and modify
   - Manual implementation is error-prone and hard to extend

## Common Pitfalls

### **Pitfall 1: Inefficient Variable Design**

**Problem:**

This inefficient approach creates too many binary variables when a single integer variable would suffice. It demonstrates the importance of choosing appropriate variable types to avoid unnecessary complexity and memory usage.

```python
# Inefficient: Too many variables
for i in range(100):
    for j in range(100):
        x[i][j] = model.NewIntVar(0, 1, f'x_{i}_{j}')
```

**Solution:**

This efficient approach uses a single integer variable per item instead of binary variables, reducing the problem size and improving solving performance. It demonstrates proper variable design for assignment problems.

```python
# Efficient: Use appropriate variable types
for i in range(100):
    x[i] = model.NewIntVar(0, 99, f'x_{i}')  # Single variable per item
```

### **Pitfall 2: Missing Constraints**

**Problem:**

This code demonstrates a common pitfall where essential constraints are missing from the model. The scheduling problem includes deadline constraints but lacks resource capacity constraints, which could lead to infeasible solutions.

```python
# Missing constraint: Resource capacity
for task in tasks:
    model.Add(start[task] + duration[task] <= deadline[task])
# Missing: model.Add(cumulative_constraint)
```

**Solution:**

This complete constraint set includes both deadline constraints and resource capacity constraints using the cumulative constraint. It demonstrates the importance of including all necessary constraints to ensure feasible and realistic solutions.

```python
# Complete constraint set
for task in tasks:
    model.Add(start[task] + duration[task] <= deadline[task])
# Add resource constraints
model.AddCumulativeConstraint(starts, durations, resources, capacity)
```

### **Pitfall 3: Inappropriate Constraint Types**

**Problem:**

This inefficient approach uses pairwise binary constraints to enforce AllDifferent, creating O(n²) constraints instead of using the efficient global AllDifferent constraint. It demonstrates the importance of choosing appropriate constraint types for better performance.

```python
# Inefficient: Binary constraints for AllDifferent
for i in range(n):
    for j in range(i+1, n):
        model.Add(x[i] != x[j])
```

**Solution:**

This efficient approach uses the global AllDifferent constraint instead of pairwise constraints, reducing the number of constraints from O(n²) to O(1) and improving solving performance significantly.

```python
# Efficient: Global constraint
model.AddAllDifferent([x[i] for i in range(n)])
```

### **Pitfall 4: Ignoring Domain Restrictions**

**Problem:**

This approach ignores the opportunity to restrict variable domains directly, instead using constraints to enforce bounds. It demonstrates inefficient modeling by not leveraging domain restrictions for better constraint propagation.

```python
# Ignoring domain bounds
x = model.NewIntVar(0, 100, 'x')
model.Add(x > 50)  # Should use domain restriction
```

**Solution:**

This proper approach restricts the variable domain directly during variable creation, eliminating the need for additional constraints and improving constraint propagation efficiency.

```python
# Proper domain restriction
x = model.NewIntVar(51, 100, 'x')  # Domain already restricted
```

## Learning Progression

### **Level 1: Basic Understanding**
1. **Variables and Domains:** Understand variable types and domain operations
2. **Simple Constraints:** Learn basic arithmetic and logical constraints
3. **Manual Implementation:** Implement simple problems manually

### **Level 2: Framework Usage**
1. **Framework Introduction:** Learn CP framework basics
2. **Global Constraints:** Master common global constraints
3. **Problem Modeling:** Translate problems to constraint models

### **Level 3: Advanced Techniques**
1. **Optimization:** Learn objective functions and optimization
2. **Complex Constraints:** Handle advanced constraint types
3. **Performance:** Optimize models for efficiency

### **Level 4: Expert Practice**
1. **Real-World Problems:** Solve complex, realistic problems
2. **Custom Constraints:** Implement domain-specific constraints
3. **Research:** Explore cutting-edge techniques

## Practical Exercises

### **Exercise 1: Basic Variable Design**
Design variables for a simple assignment problem:
- 5 tasks, 3 workers
- Each task needs exactly one worker
- Each worker can handle multiple tasks

### **Exercise 2: Constraint Modeling**
Model constraints for a scheduling problem:
- Tasks have durations and deadlines
- Some tasks must precede others
- Resources have limited capacity

### **Exercise 3: Framework Implementation**
Implement a simple CSP using a CP framework:
- Choose a framework (OR-Tools, Gecode, etc.)
- Model a basic problem (N-Queens, Sudoku, etc.)
- Compare with manual implementation

---

**Mastering these basic concepts provides the foundation for advanced constraint programming techniques and real-world problem solving.**