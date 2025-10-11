# Constraint Types: Comprehensive Constraint Catalog

This document provides a comprehensive catalog of constraint types used in constraint programming, from basic arithmetic constraints to advanced global constraints. Understanding these constraint types is essential for effective problem modeling.

## 📋 Table of Contents

1. [Basic Arithmetic Constraints](#basic-arithmetic-constraints)
2. [Logical Constraints](#logical-constraints)
3. [Global Constraints](#global-constraints)
4. [Temporal Constraints](#temporal-constraints)
5. [Resource Constraints](#resource-constraints)
6. [Advanced Constraints](#advanced-constraints)

## Basic Arithmetic Constraints

### **Equality and Inequality**

**Definition 1 (Equality Constraint):**
```
x = y
x = c (where c is a constant)
```

**Definition 2 (Inequality Constraint):**
```
x ≠ y
x ≠ c
```

**Definition 3 (Ordering Constraints):**
```
x < y, x ≤ y, x > y, x ≥ y
```

**Implementation Examples:**

These examples demonstrate how to implement basic arithmetic constraints in constraint programming frameworks. They show the syntax for equality, inequality, and ordering constraints using the OR-Tools CP-SAT solver.

```python
# Equality
model.Add(x == y)
model.Add(x == 5)

# Inequality
model.Add(x != y)
model.Add(x != 0)

# Ordering
model.Add(x < y)
model.Add(x <= 10)
```

### **Arithmetic Operations**

**Definition 4 (Linear Constraints):**
```
x + y = z
x - y = z
x * y = z
x / y = z
```

**Definition 5 (Polynomial Constraints):**
```
x² + y² = z²
x³ + y³ = z³
```

**Implementation Examples:**

These examples show how to implement arithmetic operations in constraint programming, including linear and polynomial constraints. They demonstrate the syntax for creating mathematical expressions involving variables.

```python
# Linear
model.Add(x + y == z)
model.Add(x - y == 5)
model.Add(x * 2 == y)

# Polynomial
model.Add(x * x + y * y == z * z)
```

### **Domain Constraints**

**Definition 6 (Domain Restriction):**
```
x ∈ {1, 2, 3, 4, 5}
x ∈ [0, 10]
x ∈ {even numbers}
```

**Definition 7 (Domain Intersection):**
```
x ∈ D₁ ∩ D₂
x ∈ {1, 2, 3} ∩ {2, 3, 4} = {2, 3}
```

**Implementation Examples:**

These examples demonstrate how to implement domain constraints by restricting variable domains during variable creation. They show how to create variables with specific value ranges and how domain intersection works in practice.

```python
# Domain restriction
x = model.NewIntVar(1, 5, 'x')  # x ∈ {1, 2, 3, 4, 5}

# Domain intersection
x = model.NewIntVar(2, 3, 'x')  # x ∈ {2, 3}
```

## Logical Constraints

### **Boolean Constraints**

**Definition 8 (Boolean Variables):**
```
x ∈ {0, 1}
x ∈ {false, true}
```

**Definition 9 (Logical Operations):**
```
x ∧ y (AND)
x ∨ y (OR)
¬x (NOT)
x → y (IMPLIES)
x ↔ y (IFF)
```

**Implementation Examples:**

This code demonstrates boolean constraint implementation in OR-Tools CP-SAT. It shows how to create boolean variables and implement logical operations including AND, OR, NOT, implication, and equivalence operations.

```python
# Boolean variables
x = model.NewBoolVar('x')
y = model.NewBoolVar('y')

# Logical operations
model.AddBoolAnd([x, y])  # x ∧ y
model.AddBoolOr([x, y])   # x ∨ y
model.AddBoolNot(x)      # ¬x
model.AddBoolImplication(x, y)  # x → y
model.AddBoolEquivalence(x, y)  # x ↔ y
```

### **Reified Constraints**

**Definition 10 (Reified Constraint):**
A reified constraint is a constraint that is controlled by a boolean variable.

**Examples:**
```
b ↔ (x = y)
b ↔ (x < y)
b ↔ (x ∈ {1, 2, 3})
```

**Implementation Examples:**

This code shows how to implement reified constraints where boolean variables control when constraints are enforced. It demonstrates conditional constraint activation using OnlyEnforceIf and OnlyEnforceIf with negation.

```python
# Reified equality
b = model.NewBoolVar('b')
model.Add(x == y).OnlyEnforceIf(b)
model.Add(x != y).OnlyEnforceIf(b.Not())

# Reified inequality
b = model.NewBoolVar('b')
model.Add(x < y).OnlyEnforceIf(b)
model.Add(x >= y).OnlyEnforceIf(b.Not())
```

## Global Constraints

### **AllDifferent Constraint**

**Definition 11 (AllDifferent):**
```
AllDifferent(x₁, x₂, ..., xₙ)
```
Ensures all variables have different values.

**Properties:**
- **Domain Consistency:** Can achieve domain consistency
- **Time Complexity:** O(n²) for propagation
- **Applications:** Assignment problems, scheduling, routing

**Implementation Examples:**

This code demonstrates the AllDifferent constraint implementation, ensuring all variables in a list have distinct values. It shows both basic usage and how to exclude specific variables from the constraint.

```python
# AllDifferent
model.AddAllDifferent([x[i] for i in range(n)])

# AllDifferent with exceptions
model.AddAllDifferent([x[i] for i in range(n) if i != j])
```

### **Cumulative Constraint**

**Definition 12 (Cumulative):**
```
Cumulative([start₁, start₂, ...], [duration₁, duration₂, ...], [resource₁, resource₂, ...], capacity)
```
Ensures resource capacity is not exceeded over time.

**Properties:**
- **Resource Scheduling:** Essential for resource-constrained scheduling
- **Time Complexity:** O(n log n) for propagation
- **Applications:** Project scheduling, resource allocation

**Implementation Examples:**

This code implements the Cumulative constraint for resource-constrained scheduling. It ensures that the total resource demand at any time point does not exceed the available capacity, with parameters for start times, durations, resource demands, and total capacity.

```python
# Cumulative constraint
model.AddCumulativeConstraint(
    starts=[start[i] for i in range(n)],
    durations=[duration[i] for i in range(n)],
    demands=[resource[i] for i in range(n)],
    capacity=total_capacity
)
```

### **Element Constraint**

**Definition 13 (Element):**
```
Element(index, [a₁, a₂, ..., aₙ], value)
```
Ensures `value = a[index]`.

**Properties:**
- **Table Lookup:** Efficient table access
- **Time Complexity:** O(1) for propagation
- **Applications:** Dynamic programming, table constraints

**Implementation Examples:**

This code demonstrates the Element constraint for table lookups, where a variable index selects a value from an array. It shows both basic element access and conditional element constraints with bounds checking.

```python
# Element constraint
model.AddElement(index, [a[i] for i in range(n)], value)

# Element with bounds
model.AddElement(index, [a[i] for i in range(n)], value).OnlyEnforceIf(bounds)
```

### **Circuit Constraint**

**Definition 14 (Circuit):**
```
Circuit([x₁, x₂, ..., xₙ])
```
Ensures the variables form a Hamiltonian circuit.

**Properties:**
- **Routing:** Essential for routing problems
- **Time Complexity:** O(n) for propagation
- **Applications:** TSP, vehicle routing, sequencing

**Implementation Examples:**

This code implements the Circuit constraint for Hamiltonian circuit problems, ensuring variables form a valid tour visiting each node exactly once. It shows both basic circuit constraints and cost-optimized circuit constraints for TSP-like problems.

```python
# Circuit constraint
model.AddCircuit([x[i] for i in range(n)])

# Circuit with costs
model.AddCircuitWithCosts([x[i] for i in range(n)], costs)
```

## Temporal Constraints

### **Precedence Constraints**

**Definition 15 (Precedence):**
```
x precedes y
x + duration[x] ≤ y
```

**Definition 16 (Temporal Ordering):**
```
x < y (x must finish before y starts)
x ≤ y (x can finish when y starts)
```

**Implementation Examples:**

This code demonstrates temporal constraint implementation for scheduling problems. It shows how to enforce precedence relationships between tasks, including strict ordering where one task must finish before another starts, and flexible ordering where tasks can overlap.

```python
# Precedence
model.Add(x + duration_x <= y)

# Temporal ordering
model.Add(x < y)  # x must finish before y starts
model.Add(x <= y)  # x can finish when y starts
```

### **Time Windows**

**Definition 17 (Time Window):**
```
earliest[x] ≤ x ≤ latest[x]
```

**Definition 18 (Flexible Time Windows):**
```
x ∈ [earliest, latest] with flexibility
```

**Implementation Examples:**

This code implements time window constraints for flexible scheduling. It shows how to enforce earliest and latest start time bounds for tasks, enabling flexible scheduling within specified time ranges while maintaining temporal feasibility.

```python
# Time windows
model.Add(earliest[i] <= start[i])
model.Add(start[i] <= latest[i])

# Flexible time windows
model.Add(earliest[i] <= start[i] <= latest[i])
```

## Resource Constraints

### **Capacity Constraints**

**Definition 19 (Capacity Constraint):**
```
Σᵢ resource_usage[i] ≤ capacity
```

**Definition 20 (Multi-Resource Constraint):**
```
Σᵢ resource_usage[i][j] ≤ capacity[j] for each resource j
```

**Implementation Examples:**

This code implements resource capacity constraints for multi-resource scheduling problems. It shows how to enforce capacity limits for both single and multiple resource types, ensuring total resource usage never exceeds available capacity.

```python
# Single resource capacity
model.Add(sum(resource_usage[i] for i in range(n)) <= capacity)

# Multi-resource capacity
for j in range(num_resources):
    model.Add(sum(resource_usage[i][j] for i in range(n)) <= capacity[j])
```

### **Resource Allocation**

**Definition 21 (Resource Allocation):**
```
assign[i][j] ∈ {0, 1} (task i assigned to resource j)
Σⱼ assign[i][j] = 1 (each task assigned to exactly one resource)
```

**Definition 22 (Resource Sharing):**
```
share[i][j] ∈ {0, 1} (task i shares resource j)
```

**Implementation Examples:**

This code implements resource allocation constraints for task-resource assignment problems. It creates boolean variables for each task-resource pair and ensures each task is assigned to exactly one resource, enabling optimal resource allocation in scheduling problems.

```python
# Resource allocation
assign = [[model.NewBoolVar(f'assign_{i}_{j}') for j in range(num_resources)] 
          for i in range(num_tasks)]

# Each task assigned to exactly one resource
for i in range(num_tasks):
    model.Add(sum(assign[i][j] for j in range(num_resources)) == 1)
```

## Advanced Constraints

### **Regular Constraint**

**Definition 23 (Regular):**
```
Regular([x₁, x₂, ..., xₙ], automaton)
```
Ensures the sequence of variables is accepted by a finite automaton.

**Properties:**
- **Pattern Matching:** Essential for sequence constraints
- **Time Complexity:** O(n|Q|) where |Q| is automaton states
- **Applications:** Scheduling patterns, sequence validation

**Implementation Examples:**

This code implements the Regular constraint for pattern matching in sequences. It ensures that a sequence of variables follows a pattern defined by a finite automaton, with optional cost optimization for finding the least expensive valid sequence.

```python
# Regular constraint
model.AddRegular([x[i] for i in range(n)], automaton)

# Regular with costs
model.AddRegularWithCosts([x[i] for i in range(n)], automaton, costs)
```

### **Table Constraint**

**Definition 24 (Table):**
```
Table([x₁, x₂, ..., xₙ], table)
```
Ensures the tuple of variables is in the given table.

**Properties:**
- **Flexibility:** Can represent any constraint
- **Time Complexity:** O(|table|) for propagation
- **Applications:** Complex business rules, data validation

**Implementation Examples:**

This code implements the Table constraint for enforcing complex business rules and data validation. It ensures that variable tuples match entries in a predefined table, with optional cost-based optimization for finding the most economical valid combinations.

```python
# Table constraint
model.AddTable([x[i] for i in range(n)], table)

# Table with costs
model.AddTableWithCosts([x[i] for i in range(n)], table, costs)
```

### **Stretch Constraint**

**Definition 25 (Stretch):**
```
Stretch([x₁, x₂, ..., xₙ], [min₁, max₁], [min₂, max₂], ...)
```
Ensures consecutive variables with the same value form stretches of specified lengths.

**Properties:**
- **Pattern Constraints:** Essential for scheduling patterns
- **Time Complexity:** O(n) for propagation
- **Applications:** Shift scheduling, work patterns

**Implementation Examples:**

This code implements the Stretch constraint for scheduling patterns and work sequences. It ensures that consecutive variables with the same value form stretches of specified minimum and maximum lengths, with optional value-specific stretch constraints for complex scheduling requirements.

```python
# Stretch constraint
model.AddStretch([x[i] for i in range(n)], [min_length, max_length])

# Stretch with values
model.AddStretchWithValues([x[i] for i in range(n)], values, [min_length, max_length])
```

## Constraint Combinations

### **Constraint Composition**

**Definition 26 (Constraint Composition):**
Combining multiple constraints to create complex relationships.

**Examples:**
```
x + y = z ∧ z < 10
x ∈ {1, 2, 3} ∧ y ∈ {2, 3, 4} ∧ x ≠ y
```

**Implementation Examples:**

This code demonstrates constraint composition by combining multiple constraints to create complex relationships. It shows how to chain arithmetic constraints and combine domain restrictions with inequality constraints for sophisticated problem modeling.

```python
# Constraint composition
model.Add(x + y == z)
model.Add(z < 10)

# Domain and inequality
model.Add(x != y)
model.Add(x >= 1)
model.Add(x <= 3)
```

### **Soft Constraints**

**Definition 27 (Soft Constraint):**
A constraint that can be violated with a penalty.

**Examples:**
```
x = y (preferred, penalty if violated)
x < y (preferred, penalty if violated)
```

**Implementation Examples:**

This code implements soft constraints that can be violated with penalties. It uses boolean variables to track violations and minimizes the total number of constraint violations, enabling flexible optimization where some constraints are preferred but not strictly required.

```python
# Soft constraint
violation = model.NewBoolVar('violation')
model.Add(x == y).OnlyEnforceIf(violation.Not())
model.Add(x != y).OnlyEnforceIf(violation)

# Minimize violations
model.Minimize(violation)
```

## Constraint Properties

### **Consistency Levels**

**Definition 28 (Consistency Levels):**
- **Node Consistency:** Each variable's domain is consistent with its unary constraints
- **Arc Consistency:** Each variable's domain is consistent with its binary constraints
- **Path Consistency:** Each pair of variables is consistent with all paths between them

### **Propagation Strength**

**Definition 29 (Propagation Strength):**
- **Weak Propagation:** Basic domain reduction
- **Strong Propagation:** Advanced constraint propagation
- **Global Propagation:** Global constraint-specific propagation

### **Constraint Complexity**

**Definition 30 (Constraint Complexity):**
- **Linear Constraints:** O(n) complexity
- **Quadratic Constraints:** O(n²) complexity
- **Exponential Constraints:** O(2ⁿ) complexity

## Practical Guidelines

### **Constraint Selection**

1. **Choose Appropriate Constraints:**
   - Use global constraints when possible
   - Avoid redundant constraints
   - Consider propagation strength

2. **Constraint Ordering:**
   - Add strong constraints first
   - Use symmetry breaking constraints
   - Consider constraint dependencies

3. **Performance Optimization:**
   - Use efficient constraint representations
   - Avoid unnecessary constraint variables
   - Consider constraint decomposition

### **Common Patterns**

1. **Assignment Patterns:**
   - Use AllDifferent for one-to-one assignments
   - Use Element for table lookups
   - Use Circuit for routing

2. **Scheduling Patterns:**
   - Use Cumulative for resource constraints
   - Use Precedence for task ordering
   - Use TimeWindows for flexible scheduling

3. **Optimization Patterns:**
   - Use soft constraints for preferences
   - Use objective functions for optimization
   - Use constraint relaxation for feasibility

---

**Mastering these constraint types provides the foundation for modeling complex real-world problems effectively and efficiently.**
