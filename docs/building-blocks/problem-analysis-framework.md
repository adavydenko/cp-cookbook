# Problem Analysis Framework: Systematic Decomposition for Constraint Programming

This guide provides a structured approach to analyze problems and decompose them into the essential components of constraint programming: variables, constraints, and objectives. This framework helps you systematically break down complex problems into manageable CP models.

## 📋 Table of Contents

1. [The 5-Question Analysis Method](#the-5-question-analysis-method)
2. [Variable Identification](#variable-identification)
3. [Constraint Recognition](#constraint-recognition)
4. [Objective Identification](#objective-identification)
5. [Constraint Type Mapping](#constraint-type-mapping)
6. [Worked Examples](#worked-examples)
7. [Common Pitfalls](#common-pitfalls)
8. [Analysis Checklist](#analysis-checklist)

## The 5-Question Analysis Method

This systematic approach helps you decompose any problem into CP components:

### **Q1: What are the DECISIONS? (Variables)**
**Ask:** "What needs to be decided? What changes? What's unknown?"

**Key Markers:**
- "assign", "choose", "schedule", "select", "allocate"
- "which", "who", "when", "where", "how many"
- "decide", "determine", "find"

**Variable Types:**
- **Assignment Variables:** `assign[i]` - which resource serves entity i
- **Scheduling Variables:** `start[i]` - when task i starts
- **Selection Variables:** `choose[i]` - whether to select item i
- **Routing Variables:** `next[i]` - which location comes after i
- **Configuration Variables:** `config[i]` - how to configure component i

### **Q2: What are the RULES? (Hard Constraints)**
**Ask:** "What rules exist? What's forbidden? What must be true?"

**Key Markers:**
- "must", "cannot", "required", "forbidden", "exactly"
- "always", "never", "only", "at least", "at most"
- "if", "then", "unless", "provided that"

**Constraint Categories:**
- **Capacity Constraints:** Resource limits, maximum loads
- **Precedence Constraints:** Ordering requirements, dependencies
- **Compatibility Constraints:** What works together, conflicts
- **Domain Constraints:** Value restrictions, valid ranges

### **Q3: What are the PREFERENCES? (Soft Constraints/Objectives)**
**Ask:** "What makes a solution better? What do we optimize?"

**Key Markers:**
- "prefer", "minimize", "maximize", "better", "optimize"
- "cost", "time", "quality", "efficiency", "fairness"
- "as much as possible", "as little as possible"

**Objective Types:**
- **Minimization:** Cost, time, distance, waste
- **Maximization:** Profit, satisfaction, utilization, quality
- **Multi-objective:** Balance competing goals

### **Q4: What are the RELATIONSHIPS? (Constraint Types)**
**Ask:** "How do variables relate? What patterns exist?"

**Key Markers:**
- "different", "before", "together", "capacity", "compatible"
- "sequence", "order", "group", "match", "assign"

**Relationship Patterns:**
- **Uniqueness:** AllDifferent, one-to-one assignments
- **Ordering:** Precedence, sequencing, scheduling
- **Grouping:** Clustering, partitioning, team formation
- **Resource Sharing:** Capacity, allocation, distribution

### **Q5: What's the GOAL? (Problem Type)**
**Ask:** "What do we want to achieve? What's the end result?"

**Goal Types:**
- **Feasibility:** "Find any solution that works"
- **Optimization:** "Find the best solution"
- **Enumeration:** "Find all possible solutions"
- **Counting:** "How many solutions exist?"

## Variable Identification

### **Systematic Variable Discovery**

#### **Step 1: Identify Decision Points**
Look for places where choices must be made:

```
Problem: "Assign 5 employees to 3 projects"
Decision Points:
- Which employee works on which project?
- How many employees per project?
- Which projects get staffed?
```

#### **Step 2: Determine Variable Types**
Choose appropriate variable representations:

```python
# Assignment Variables
assign[i] ∈ {1, 2, 3}  # Employee i assigned to project 1, 2, or 3

# Binary Selection Variables  
project_active[j] ∈ {0, 1}  # Project j is active or not

# Count Variables
num_employees[j] ∈ {0, 1, 2, 3, 4, 5}  # Number of employees on project j
```

#### **Step 3: Define Variable Domains**
Set appropriate bounds and restrictions:

```python
# Employee assignment (each employee to exactly one project)
assign[i] ∈ {1, 2, 3} for i ∈ {1, 2, 3, 4, 5}

# Project capacity (each project can have 0-5 employees)
num_employees[j] ∈ {0, 1, 2, 3, 4, 5} for j ∈ {1, 2, 3}

# Project activation (binary decision)
project_active[j] ∈ {0, 1} for j ∈ {1, 2, 3}
```

### **Variable Design Patterns**

#### **Pattern 1: Assignment Variables**
**When:** Matching entities to resources
**Format:** `assign[entity] = resource_id`

```python
# Employee to project assignment
assign[i] ∈ {1, 2, 3}  # Employee i assigned to project assign[i]

# Student to course enrollment
enroll[s][c] ∈ {0, 1}  # Student s enrolled in course c
```

#### **Pattern 2: Scheduling Variables**
**When:** Timing decisions
**Format:** `start[task] = time`, `duration[task] = length`

```python
# Task scheduling
start[i] ∈ {0, 1, 2, ..., 100}  # Task i starts at time start[i]
duration[i] ∈ {1, 2, 3, 4, 5}   # Task i takes duration[i] time units
```

#### **Pattern 3: Selection Variables**
**When:** Choosing items from sets
**Format:** `select[item] = 1` if selected, `0` otherwise

```python
# Item selection
select[i] ∈ {0, 1}  # Item i is selected if select[i] = 1

# Route selection
route[i][j] ∈ {0, 1}  # Route from i to j is used if route[i][j] = 1
```

#### **Pattern 4: Configuration Variables**
**When:** Setting up systems or arrangements
**Format:** `config[component] = setting`

```python
# System configuration
config[i] ∈ {1, 2, 3, 4}  # Component i configured as type config[i]

# Layout variables
position[i] ∈ {1, 2, 3, 4, 5, 6, 7, 8, 9}  # Item i placed at position[i]
```

## Constraint Recognition

### **Systematic Constraint Discovery**

#### **Step 1: Identify Hard Rules**
Look for absolute requirements that must be satisfied:

```
Problem: "Each employee must work on exactly one project"
Hard Rule: assign[i] must have exactly one value for each i
Constraint: Domain constraint - assign[i] ∈ {1, 2, 3}
```

#### **Step 2: Identify Capacity Limits**
Look for resource limitations:

```
Problem: "Each project can have at most 3 employees"
Capacity Rule: Count of employees per project ≤ 3
Constraint: GlobalCardinality or sum constraints
```

#### **Step 3: Identify Relationships**
Look for dependencies and interactions:

```
Problem: "Senior employees must work on different projects"
Relationship: Senior employees cannot be on same project
Constraint: AllDifferent for senior employee assignments
```

### **Constraint Type Recognition**

#### **Uniqueness Constraints**
**Markers:** "different", "unique", "distinct", "no duplicates"
**CP Constraint:** AllDifferent

```python
# All employees must work on different projects
model.AddAllDifferent([assign[i] for i in employees])

# All tasks must be scheduled at different times
model.AddAllDifferent([start[i] for i in tasks])
```

#### **Capacity Constraints**
**Markers:** "at most", "at least", "capacity", "limit", "maximum"
**CP Constraint:** GlobalCardinality, Cumulative, Sum

```python
# Each project has capacity limit
for project in projects:
    project_employees = [assign[i] for i in employees if assign[i] == project]
    model.Add(sum(project_employees) <= capacity[project])

# Resource capacity over time
model.AddCumulative(task_intervals, resource_usage, resource_capacity)
```

#### **Precedence Constraints**
**Markers:** "before", "after", "precedes", "follows", "sequence"
**CP Constraint:** Precedence, NoOverlap

```python
# Task A must finish before task B starts
model.Add(start[B] >= start[A] + duration[A])

# Tasks cannot overlap on same resource
model.AddNoOverlap([task_intervals[i] for i in tasks])
```

#### **Compatibility Constraints**
**Markers:** "compatible", "incompatible", "conflict", "cannot work together"
**CP Constraint:** Implication, Boolean logic

```python
# Incompatible employees cannot work together
for emp1, emp2 in incompatible_pairs:
    model.AddImplication(assign[emp1] == project, assign[emp2] != project)
```

## Objective Identification

### **Systematic Objective Discovery**

#### **Step 1: Identify Optimization Goals**
Look for what makes a solution "better":

```
Problem: "Minimize total project cost"
Optimization Goal: Cost minimization
Objective: Minimize sum of costs
```

#### **Step 2: Identify Multiple Objectives**
Look for competing goals:

```
Problem: "Minimize cost while maximizing employee satisfaction"
Multiple Objectives: Cost (minimize) + Satisfaction (maximize)
Approach: Weighted sum or lexicographic optimization
```

#### **Step 3: Identify Soft Constraints**
Look for preferences that can be violated:

```
Problem: "Prefer senior employees on important projects"
Soft Constraint: Preference, not requirement
Approach: Soft constraint with penalty
```

### **Objective Type Patterns**

#### **Minimization Objectives**
**Common Goals:** Cost, time, distance, waste, risk

```python
# Minimize total cost
total_cost = sum(cost[i] * select[i] for i in items)
model.Minimize(total_cost)

# Minimize makespan (maximum completion time)
makespan = model.NewIntVar(0, horizon, 'makespan')
for task in tasks:
    model.Add(makespan >= start[task] + duration[task])
model.Minimize(makespan)
```

#### **Maximization Objectives**
**Common Goals:** Profit, satisfaction, utilization, quality

```python
# Maximize total profit
total_profit = sum(profit[i] * select[i] for i in items)
model.Maximize(total_profit)

# Maximize employee satisfaction
total_satisfaction = sum(satisfaction[i][assign[i]] for i in employees)
model.Maximize(total_satisfaction)
```

#### **Multi-Objective Optimization**
**Approach 1: Weighted Sum**
```python
# Combine objectives with weights
combined = w1 * cost + w2 * satisfaction
model.Minimize(combined)
```

**Approach 2: Lexicographic**
```python
# Optimize primary objective first
model.Minimize(primary_objective)
# Then optimize secondary objective with primary fixed
model.Minimize(secondary_objective)
```

## Constraint Type Mapping

### **From Problem Language to CP Constraints**

| Problem Language | CP Constraint | Implementation |
|------------------|---------------|----------------|
| "Each X must be different" | AllDifferent | `model.AddAllDifferent(variables)` |
| "At most N items" | Cardinality | `model.Add(sum(items) <= N)` |
| "A must come before B" | Precedence | `model.Add(start[B] >= end[A])` |
| "Cannot overlap" | NoOverlap | `model.AddNoOverlap(intervals)` |
| "Resource capacity" | Cumulative | `model.AddCumulative(intervals, usage, capacity)` |
| "If A then B" | Implication | `model.AddImplication(condition, consequence)` |
| "Exactly one per group" | GlobalCardinality | `model.AddGlobalCardinality(variables, counts)` |

### **Global Constraint Selection Guide**

#### **AllDifferent**
**Use When:** All values must be unique
**Examples:** Employee assignments, task scheduling, route planning

```python
# Each employee assigned to different project
model.AddAllDifferent([assign[i] for i in employees])
```

#### **Cumulative**
**Use When:** Resource capacity over time
**Examples:** Project scheduling, resource allocation, production planning

```python
# Resource capacity constraint
model.AddCumulative(task_intervals, resource_usage, resource_capacity)
```

#### **NoOverlap**
**Use When:** Tasks cannot overlap on same resource
**Examples:** Machine scheduling, room booking, meeting scheduling

```python
# Tasks cannot overlap on same machine
model.AddNoOverlap([task_intervals[i] for i in tasks])
```

#### **GlobalCardinality**
**Use When:** Control count of each value
**Examples:** Balanced assignments, fair distribution, quota management

```python
# Each project gets exactly 2 employees
model.AddGlobalCardinality([assign[i] for i in employees], 
                          {1: 2, 2: 2, 3: 2})
```

## Worked Examples

### **Example 1: Employee Project Assignment**

**Problem Statement:**
"Assign 5 employees to 3 projects. Each employee works on exactly one project. Each project needs 1-3 employees. Senior employees (A, B) cannot work on the same project. Minimize total project cost."

#### **Step 1: Variable Identification**
**Q1: What are the DECISIONS?**
- Which project does each employee work on?
- Which projects are active?

**Variables:**
```python
# Employee to project assignment
assign[i] ∈ {1, 2, 3} for i ∈ {A, B, C, D, E}

# Project activation (optional)
project_active[j] ∈ {0, 1} for j ∈ {1, 2, 3}
```

#### **Step 2: Constraint Recognition**
**Q2: What are the RULES?**
- Each employee works on exactly one project
- Each project needs 1-3 employees
- Senior employees cannot work together

**Constraints:**
```python
# Each employee assigned to exactly one project (domain constraint)
for i in employees:
    assign[i] ∈ {1, 2, 3}

# Project capacity constraints
for j in projects:
    count = sum(1 for i in employees if assign[i] == j)
    model.Add(count >= 1)  # At least 1 employee
    model.Add(count <= 3)  # At most 3 employees

# Senior employees cannot work together
model.Add(assign[A] != assign[B])
```

#### **Step 3: Objective Identification**
**Q3: What are the PREFERENCES?**
- Minimize total project cost

**Objective:**
```python
# Minimize total cost
total_cost = sum(cost[assign[i]] for i in employees)
model.Minimize(total_cost)
```

#### **Step 4: Constraint Type Mapping**
**Q4: What are the RELATIONSHIPS?**
- Assignment relationships
- Capacity constraints
- Incompatibility constraints

**CP Constraints:**
```python
# Use GlobalCardinality for project capacity
model.AddGlobalCardinality([assign[i] for i in employees], 
                          {1: 1, 2: 1, 3: 1})  # Each project gets at least 1

# Use inequality for senior employee constraint
model.Add(assign[A] != assign[B])
```

#### **Step 5: Problem Type**
**Q5: What's the GOAL?**
- Optimization problem (minimize cost)

**Final Model:**
```python
from ortools.sat.python import cp_model

model = cp_model.CpModel()

# Variables
assign = {}
for i in ['A', 'B', 'C', 'D', 'E']:
    assign[i] = model.NewIntVar(1, 3, f'assign_{i}')

# Constraints
# Each employee assigned to exactly one project (domain)
# Project capacity: 1-3 employees per project
for j in [1, 2, 3]:
    project_employees = [assign[i] for i in ['A', 'B', 'C', 'D', 'E'] if assign[i] == j]
    model.Add(sum(project_employees) >= 1)
    model.Add(sum(project_employees) <= 3)

# Senior employees cannot work together
model.Add(assign['A'] != assign['B'])

# Objective: minimize total cost
total_cost = sum(cost[assign[i]] for i in ['A', 'B', 'C', 'D', 'E'])
model.Minimize(total_cost)

# Solve
solver = cp_model.CpSolver()
status = solver.Solve(model)
```

### **Example 2: Course Timetabling**

**Problem Statement:**
"Schedule 10 courses in 5 time slots using 3 rooms. Each course needs exactly one time slot and one room. No room can host two courses simultaneously. Some courses have prerequisites. Minimize student conflicts."

#### **Step 1: Variable Identification**
**Q1: What are the DECISIONS?**
- Which time slot for each course?
- Which room for each course?

**Variables:**
```python
# Course scheduling
time_slot[i] ∈ {1, 2, 3, 4, 5} for i ∈ courses
room[i] ∈ {1, 2, 3} for i ∈ courses
```

#### **Step 2: Constraint Recognition**
**Q2: What are the RULES?**
- Each course gets exactly one time slot and one room
- No room conflicts (two courses in same room/time)
- Prerequisites must be satisfied

**Constraints:**
```python
# Each course gets exactly one time slot and room (domain)
for i in courses:
    time_slot[i] ∈ {1, 2, 3, 4, 5}
    room[i] ∈ {1, 2, 3}

# No room conflicts
for i, j in course_pairs:
    model.AddImplication(
        (time_slot[i] == time_slot[j]) and (room[i] == room[j]),
        False
    )

# Prerequisites
for (prereq, course) in prerequisites:
    model.Add(time_slot[prereq] < time_slot[course])
```

#### **Step 3: Objective Identification**
**Q3: What are the PREFERENCES?**
- Minimize student conflicts (students taking multiple courses)

**Objective:**
```python
# Count student conflicts
conflicts = sum(conflict_penalty[i][j] * 
                (time_slot[i] == time_slot[j]) 
                for i, j in student_course_pairs)
model.Minimize(conflicts)
```

#### **Step 4: Constraint Type Mapping**
**Q4: What are the RELATIONSHIPS?**
- Assignment relationships
- No-overlap constraints
- Precedence constraints

**CP Constraints:**
```python
# Use NoOverlap for room conflicts
for room_id in [1, 2, 3]:
    room_courses = [i for i in courses if room[i] == room_id]
    intervals = [model.NewIntervalVar(time_slot[i], 1, time_slot[i] + 1, f'course_{i}') 
                 for i in room_courses]
    model.AddNoOverlap(intervals)

# Use precedence for prerequisites
for (prereq, course) in prerequisites:
    model.Add(time_slot[prereq] < time_slot[course])
```

### **Example 3: Vehicle Routing**

**Problem Statement:**
"Route 3 vehicles to visit 8 customers. Each vehicle starts and ends at the depot. Each customer must be visited exactly once. Vehicles have capacity limits. Minimize total travel distance."

#### **Step 1: Variable Identification**
**Q1: What are the DECISIONS?**
- Which vehicle visits which customer?
- What is the visit order for each vehicle?

**Variables:**
```python
# Vehicle assignment
vehicle[i] ∈ {1, 2, 3} for i ∈ customers

# Visit order (next customer after i)
next[i] ∈ {customers + depot} for i ∈ {customers + depot}
```

#### **Step 2: Constraint Recognition**
**Q2: What are the RULES?**
- Each customer visited exactly once
- Each vehicle starts/ends at depot
- Vehicle capacity limits
- Route continuity

**Constraints:**
```python
# Each customer visited exactly once
for i in customers:
    vehicle[i] ∈ {1, 2, 3}

# Route continuity
for i in customers:
    next[i] ∈ {customers + depot}

# Vehicle capacity
for v in vehicles:
    vehicle_customers = [i for i in customers if vehicle[i] == v]
    total_demand = sum(demand[i] for i in vehicle_customers)
    model.Add(total_demand <= capacity[v])
```

#### **Step 3: Objective Identification**
**Q3: What are the PREFERENCES?**
- Minimize total travel distance

**Objective:**
```python
# Minimize total distance
total_distance = sum(distance[i][next[i]] for i in all_locations)
model.Minimize(total_distance)
```

#### **Step 4: Constraint Type Mapping**
**Q4: What are the RELATIONSHIPS?**
- Assignment relationships
- Circuit constraints
- Capacity constraints

**CP Constraints:**
```python
# Use Circuit constraint for route continuity
model.AddCircuit([next[i] for i in all_locations])

# Use Cumulative for capacity constraints
model.AddCumulative(visit_intervals, demand, vehicle_capacity)
```

## Common Pitfalls

### **Pitfall 1: Over-Complex Variables**
**Problem:** Creating too many variables when simpler representation exists

```python
# ❌ Over-complex: Binary variables for each assignment
assign[i][j] ∈ {0, 1} for i ∈ employees, j ∈ projects

# ✅ Simple: Direct assignment variables
assign[i] ∈ {1, 2, 3} for i ∈ employees
```

### **Pitfall 2: Missing Constraints**
**Problem:** Forgetting important constraints

```python
# ❌ Missing: Project capacity constraints
# Only have: Each employee assigned to one project

# ✅ Complete: Include capacity constraints
for j in projects:
    model.Add(sum(1 for i in employees if assign[i] == j) <= capacity[j])
```

### **Pitfall 3: Wrong Constraint Types**
**Problem:** Using weak constraints when strong ones exist

```python
# ❌ Weak: Pairwise constraints
for i in range(n):
    for j in range(i+1, n):
        model.Add(x[i] != x[j])

# ✅ Strong: Global constraint
model.AddAllDifferent([x[i] for i in range(n)])
```

### **Pitfall 4: Unclear Objectives**
**Problem:** Vague or conflicting objectives

```python
# ❌ Unclear: "Minimize cost and maximize satisfaction"
# How to balance?

# ✅ Clear: Weighted combination
model.Minimize(0.7 * cost + 0.3 * (max_satisfaction - satisfaction))
```

## Analysis Checklist

Use this checklist to ensure complete problem analysis:

### **Variable Analysis**
- [ ] Identified all decision points
- [ ] Chosen appropriate variable types
- [ ] Set correct variable domains
- [ ] Avoided over-complex representations
- [ ] Considered auxiliary variables if needed

### **Constraint Analysis**
- [ ] Identified all hard constraints
- [ ] Recognized constraint types (uniqueness, capacity, precedence)
- [ ] Mapped to appropriate global constraints
- [ ] Avoided redundant constraints
- [ ] Considered constraint strengthening

### **Objective Analysis**
- [ ] Identified primary optimization goal
- [ ] Recognized multiple objectives if present
- [ ] Chosen appropriate combination method
- [ ] Considered soft constraints for preferences
- [ ] Balanced competing goals appropriately

### **Model Validation**
- [ ] All variables have appropriate domains
- [ ] All constraints are necessary and sufficient
- [ ] Objective function is well-defined
- [ ] Model captures problem requirements
- [ ] Considered alternative formulations

### **Implementation Readiness**
- [ ] Variables can be implemented in chosen solver
- [ ] Constraints map to solver functions
- [ ] Objective can be optimized
- [ ] Model is computationally reasonable
- [ ] Considered performance implications

## Summary

The 5-Question Analysis Method provides a systematic approach to decompose any problem into CP components:

1. **Q1 (Variables):** Identify what needs to be decided
2. **Q2 (Constraints):** Identify what rules must be followed  
3. **Q3 (Objectives):** Identify what makes solutions better
4. **Q4 (Relationships):** Identify how variables interact
5. **Q5 (Goals):** Identify what you want to achieve

This framework ensures you don't miss critical components and helps you build complete, correct CP models. Practice with the worked examples and use the analysis checklist to validate your models.

---

**Next Steps:** Once you've analyzed your problem, use the [Testing and Validation Guide](testing-validation.md) to ensure your model is correct and the [Scalability Guide](scalability-production.md) to optimize performance.
