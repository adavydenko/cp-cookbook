# Problem Identification: When to Use Constraint Programming

This guide helps you determine whether a problem is suitable for constraint programming and when to choose CP over other optimization paradigms. Understanding when to use CP is crucial for effective problem-solving and avoiding the common mistake of applying the wrong technique.

## 📋 Table of Contents

1. [The CP Suitability Test](#the-cp-suitability-test)
2. [Decision Framework](#decision-framework)
3. [Problem Type Indicators](#problem-type-indicators)
4. [Comparative Analysis](#comparative-analysis)
5. [Anti-Patterns: When NOT to Use CP](#anti-patterns-when-not-to-use-cp)
6. [Hybrid Approaches](#hybrid-approaches)
7. [Worked Examples](#worked-examples)

## The CP Suitability Test

Use this 5-question test to quickly assess if your problem is suitable for constraint programming:

### **Question 1: Discrete Decision Variables**
**Ask:** "Are the decisions discrete (yes/no, integer, categorical) rather than continuous?"

**CP Indicators:**
- ✅ Assignment decisions (who does what)
- ✅ Scheduling decisions (when to start tasks)
- ✅ Selection decisions (which items to choose)
- ✅ Routing decisions (which path to take)

**Non-CP Indicators:**
- ❌ Continuous resource allocation (how much to allocate)
- ❌ Continuous pricing decisions
- ❌ Continuous production quantities

### **Question 2: Complex Logical Constraints**
**Ask:** "Are there complex logical relationships between variables?"

**CP Indicators:**
- ✅ Logical constraints (if-then-else)
- ✅ Global constraints (AllDifferent, Cumulative)
- ✅ Conditional constraints
- ✅ Complex precedence relationships

**Non-CP Indicators:**
- ❌ Simple linear constraints only
- ❌ Basic capacity constraints
- ❌ Standard resource limits

### **Question 3: Feasibility vs Optimization**
**Ask:** "Is finding a feasible solution as important as finding the optimal solution?"

**CP Indicators:**
- ✅ Feasibility is primary concern
- ✅ Multiple valid solutions exist
- ✅ Constraint satisfaction is key
- ✅ Need to find ANY solution quickly

**Non-CP Indicators:**
- ❌ Optimization is primary concern
- ❌ Need provably optimal solution
- ❌ Large-scale continuous optimization

### **Question 4: Combinatorial Structure**
**Ask:** "Does the problem have combinatorial relationships between decisions?"

**CP Indicators:**
- ✅ Permutation problems (ordering, sequencing)
- ✅ Assignment problems (matching, allocation)
- ✅ Configuration problems (compatibility, rules)
- ✅ Scheduling problems (resource allocation, timing)

**Non-CP Indicators:**
- ❌ Independent decisions
- ❌ Simple resource allocation
- ❌ Linear programming structure

### **Question 5: Solution Requirements**
**Ask:** "Do you need all solutions, multiple solutions, or just one good solution?"

**CP Indicators:**
- ✅ Need all solutions
- ✅ Need multiple solutions
- ✅ Need one feasible solution
- ✅ Solution enumeration

**Non-CP Indicators:**
- ❌ Need single optimal solution
- ❌ Large-scale optimization
- ❌ Continuous improvement

## Decision Framework

```mermaid
flowchart TD
    A[Problem Analysis] --> B{Discrete Variables?}
    B -->|No| C[Linear Programming<br/>or<br/>Nonlinear Programming]
    B -->|Yes| D{Complex Logical<br/>Constraints?}
    D -->|No| E{Scale & Structure?}
    D -->|Yes| F{Feasibility vs<br/>Optimization?}
    E -->|Large Scale + Linear| G[Mixed Integer<br/>Programming]
    E -->|Small-Medium + Combinatorial| H[Constraint Programming]
    F -->|Feasibility Focus| H
    F -->|Optimization Focus| I{Problem Size?}
    I -->|Small-Medium| H
    I -->|Large Scale| J[Heuristic Methods<br/>or<br/>Decomposition]
    H --> K[CP Implementation]
    G --> L[MIP Implementation]
    C --> M[LP/NLP Implementation]
    J --> N[Hybrid Approach]
```

## Problem Type Indicators

### **Strong CP Indicators**

#### **1. Assignment Problems**
**Characteristics:**
- Match entities to resources
- One-to-one or many-to-one relationships
- Preference or compatibility constraints

**Examples:**
- Employee-to-project assignment
- Student-to-course enrollment
- Vehicle-to-route assignment
- Resource-to-task allocation

**CP Suitability:** ⭐⭐⭐⭐⭐ (Excellent)

#### **2. Scheduling Problems**
**Characteristics:**
- Tasks with durations and deadlines
- Resource capacity constraints
- Precedence relationships
- Time-based constraints

**Examples:**
- Project scheduling
- Exam timetabling
- Manufacturing scheduling
- Meeting room booking

**CP Suitability:** ⭐⭐⭐⭐⭐ (Excellent)

#### **3. Routing Problems**
**Characteristics:**
- Visit locations in sequence
- Path constraints and costs
- Time windows
- Vehicle capacity

**Examples:**
- Traveling Salesman Problem
- Vehicle routing
- Delivery optimization
- Tour planning

**CP Suitability:** ⭐⭐⭐⭐ (Very Good)

#### **4. Configuration Problems**
**Characteristics:**
- Component selection and arrangement
- Compatibility rules
- Resource constraints
- Preference optimization

**Examples:**
- Product configuration
- System design
- Layout planning
- Resource allocation

**CP Suitability:** ⭐⭐⭐⭐ (Very Good)

### **Moderate CP Indicators**

#### **5. Packing Problems**
**Characteristics:**
- Place items in containers
- Geometric constraints
- Capacity limitations
- Optimization objectives

**Examples:**
- Bin packing
- Container loading
- Warehouse layout
- Resource allocation

**CP Suitability:** ⭐⭐⭐ (Good, but MIP often better for large scale)

#### **6. Graph Problems**
**Characteristics:**
- Node and edge relationships
- Connectivity constraints
- Coloring and partitioning
- Path finding

**Examples:**
- Graph coloring
- Network design
- Clustering
- Matching

**CP Suitability:** ⭐⭐⭐ (Good for small-medium instances)

### **Weak CP Indicators**

#### **7. Continuous Optimization**
**Characteristics:**
- Continuous variables
- Linear or nonlinear objectives
- Large-scale problems
- Real-valued decisions

**Examples:**
- Portfolio optimization
- Production planning
- Resource allocation
- Pricing optimization

**CP Suitability:** ⭐ (Poor - use LP/MIP instead)

## Comparative Analysis

### **CP vs Linear Programming (LP)**

| Aspect | Constraint Programming | Linear Programming |
|--------|----------------------|-------------------|
| **Variables** | Discrete (integer, boolean) | Continuous |
| **Constraints** | Logical, global, complex | Linear equations/inequalities |
| **Objectives** | Feasibility + optimization | Pure optimization |
| **Scale** | Small-medium (thousands) | Large (millions) |
| **Solution** | All/multiple solutions | Single optimal |
| **Best For** | Combinatorial, logical | Continuous optimization |

**Example Decision:**
- **Use CP:** Employee scheduling with complex rules
- **Use LP:** Resource allocation with continuous amounts

### **CP vs Mixed Integer Programming (MIP)**

| Aspect | Constraint Programming | Mixed Integer Programming |
|--------|----------------------|---------------------------|
| **Constraints** | Global, logical, complex | Linear, mathematical |
| **Propagation** | Strong constraint propagation | LP relaxation bounds |
| **Modeling** | Natural, declarative | Mathematical formulation |
| **Scale** | Small-medium | Large scale |
| **Performance** | Good for logical constraints | Good for linear structure |
| **Best For** | Complex logical rules | Large-scale optimization |

**Example Decision:**
- **Use CP:** Course timetabling with complex rules
- **Use MIP:** Large-scale production planning

### **CP vs Heuristic Methods**

| Aspect | Constraint Programming | Heuristic Methods |
|--------|----------------------|-------------------|
| **Solution Quality** | Optimal or near-optimal | Approximate |
| **Guarantees** | Mathematical guarantees | No guarantees |
| **Speed** | Slower for large problems | Fast |
| **Scalability** | Limited by problem size | Scales well |
| **Best For** | Exact solutions needed | Fast approximate solutions |

**Example Decision:**
- **Use CP:** Small scheduling with exact solution needed
- **Use Heuristics:** Large-scale routing with time constraints

## Anti-Patterns: When NOT to Use CP

### **❌ Anti-Pattern 1: Continuous Optimization**
**Problem:** Portfolio optimization with continuous asset allocations
**Why Not CP:** CP is designed for discrete decisions, not continuous optimization
**Better Choice:** Linear Programming or Quadratic Programming

**Example:**
```
❌ CP Approach: Trying to model continuous stock weights as discrete variables
✅ LP Approach: Direct continuous optimization of portfolio weights
```

### **❌ Anti-Pattern 2: Large-Scale Linear Problems**
**Problem:** Supply chain optimization with thousands of continuous variables
**Why Not CP:** CP doesn't scale well for large linear problems
**Better Choice:** Mixed Integer Programming

**Example:**
```
❌ CP Approach: Modeling large-scale production planning with CP
✅ MIP Approach: Using MIP for large-scale linear optimization
```

### **❌ Anti-Pattern 3: Simple Resource Allocation**
**Problem:** Basic resource allocation with simple capacity constraints
**Why Not CP:** Overkill for simple problems
**Better Choice:** Linear Programming or simple algorithms

**Example:**
```
❌ CP Approach: Simple bin packing with basic capacity constraints
✅ LP Approach: Direct linear programming formulation
```

### **❌ Anti-Pattern 4: Stochastic Simulation**
**Problem:** Monte Carlo simulation with random variables
**Why Not CP:** CP is deterministic, not stochastic
**Better Choice:** Simulation or Stochastic Programming

**Example:**
```
❌ CP Approach: Trying to model random demand with CP
✅ Simulation: Monte Carlo simulation for stochastic demand
```

## Hybrid Approaches

Sometimes the best solution combines CP with other methods:

### **CP + Linear Programming**
**When to Use:** Problems with both logical constraints and continuous optimization
**Example:** Production scheduling with both discrete assignments and continuous resource allocation

### **CP + Heuristics**
**When to Use:** Large problems where CP provides good solutions but needs speed
**Example:** Large-scale vehicle routing with CP for route construction and heuristics for optimization

### **CP + Simulation**
**When to Use:** Problems with both deterministic constraints and stochastic elements
**Example:** Supply chain planning with both hard constraints and uncertain demand

## Worked Examples

### **Example 1: Employee Scheduling** ⭐⭐⭐⭐⭐

**Problem Description:**
A hospital needs to schedule nurses across different shifts with complex rules:
- Each nurse works exactly one shift per day
- No nurse can work more than 5 consecutive days
- Senior nurses must be present on each shift
- Nurses have different skill levels and preferences

**CP Suitability Analysis:**
1. **Discrete Variables:** ✅ Yes - which nurse works which shift
2. **Complex Constraints:** ✅ Yes - consecutive days, skill requirements, preferences
3. **Feasibility Focus:** ✅ Yes - finding valid schedule is primary
4. **Combinatorial:** ✅ Yes - assignment and sequencing
5. **Multiple Solutions:** ✅ Yes - many valid schedules possible

**Decision:** ✅ **Use CP** - Perfect match for CP strengths

**Why CP Works:**
- AllDifferent constraints for shift assignments
- Stretch constraints for consecutive day limits
- GlobalCardinality for skill level requirements
- Soft constraints for preferences

### **Example 2: Portfolio Optimization** ⭐

**Problem Description:**
An investment firm wants to optimize portfolio allocation across 1000+ assets with continuous weights, risk constraints, and return maximization.

**CP Suitability Analysis:**
1. **Discrete Variables:** ❌ No - continuous asset weights
2. **Complex Constraints:** ❌ No - mostly linear constraints
3. **Feasibility Focus:** ❌ No - optimization is primary
4. **Combinatorial:** ❌ No - continuous optimization
5. **Multiple Solutions:** ❌ No - need single optimal solution

**Decision:** ❌ **Don't Use CP** - Wrong paradigm

**Better Choice:** Quadratic Programming or Mixed Integer Programming

### **Example 3: Course Timetabling** ⭐⭐⭐⭐⭐

**Problem Description:**
A university needs to schedule courses with:
- Room capacity constraints
- Instructor availability
- Student enrollment conflicts
- Equipment requirements
- Time preferences

**CP Suitability Analysis:**
1. **Discrete Variables:** ✅ Yes - course-to-time-slot assignments
2. **Complex Constraints:** ✅ Yes - conflicts, preferences, capacity
3. **Feasibility Focus:** ✅ Yes - finding valid schedule is key
4. **Combinatorial:** ✅ Yes - assignment and scheduling
5. **Multiple Solutions:** ✅ Yes - many valid timetables

**Decision:** ✅ **Use CP** - Excellent match

**Why CP Works:**
- NoOverlap for room conflicts
- AllDifferent for instructor conflicts
- Cumulative for capacity constraints
- Soft constraints for preferences

### **Example 4: Large-Scale Production Planning** ⭐⭐

**Problem Description:**
A manufacturing company needs to optimize production across 50 factories, 1000 products, and 10000 time periods with linear cost minimization.

**CP Suitability Analysis:**
1. **Discrete Variables:** ✅ Yes - production quantities (integer)
2. **Complex Constraints:** ❌ No - mostly linear constraints
3. **Feasibility Focus:** ❌ No - optimization is primary
4. **Combinatorial:** ❌ No - linear structure
5. **Multiple Solutions:** ❌ No - need optimal solution

**Decision:** ⚠️ **Consider MIP instead** - Scale and linear structure favor MIP

**Why MIP Might Be Better:**
- Large scale (50×1000×10000 = 500M variables)
- Linear constraints and objectives
- Need for optimal solution
- MIP solvers handle this scale better

### **Example 5: Sudoku Puzzle Generation** ⭐⭐⭐⭐⭐

**Problem Description:**
Generate valid Sudoku puzzles with varying difficulty levels, ensuring unique solutions.

**CP Suitability Analysis:**
1. **Discrete Variables:** ✅ Yes - cell values (1-9)
2. **Complex Constraints:** ✅ Yes - AllDifferent for rows/columns/boxes
3. **Feasibility Focus:** ✅ Yes - finding valid puzzle is key
4. **Combinatorial:** ✅ Yes - permutation problem
5. **Multiple Solutions:** ✅ Yes - need to control solution count

**Decision:** ✅ **Use CP** - Perfect match

**Why CP Works:**
- AllDifferent constraints for uniqueness
- Global constraints for efficiency
- Natural modeling of Sudoku rules
- Easy to add difficulty constraints

## Decision Checklist

Use this checklist to make your final decision:

### **✅ Choose CP When:**
- [ ] Problem has discrete decision variables
- [ ] Complex logical constraints exist
- [ ] Feasibility is as important as optimization
- [ ] Problem size is small to medium (< 10,000 variables)
- [ ] Global constraints are natural
- [ ] Multiple solutions are acceptable
- [ ] Problem has combinatorial structure

### **❌ Avoid CP When:**
- [ ] Problem has mostly continuous variables
- [ ] Constraints are primarily linear
- [ ] Large-scale optimization is required
- [ ] Single optimal solution is needed
- [ ] Problem is purely continuous optimization
- [ ] Stochastic elements dominate
- [ ] Simple resource allocation problems

### **⚠️ Consider Hybrid When:**
- [ ] Problem has both discrete and continuous elements
- [ ] Large scale but with logical constraints
- [ ] Need both exact and approximate solutions
- [ ] Problem has multiple phases with different characteristics

## Summary

Constraint Programming is excellent for problems with:
- **Discrete decisions** with **complex logical constraints**
- **Combinatorial structure** where **feasibility matters**
- **Small to medium scale** with **global constraints**

Avoid CP for:
- **Continuous optimization** problems
- **Large-scale linear** problems
- **Simple resource allocation** without complex rules
- **Stochastic simulation** problems

The key is matching the problem characteristics to CP's strengths: discrete variables, logical constraints, and combinatorial structure. When in doubt, start with the 5-question suitability test and consider hybrid approaches for complex problems.

---

**Next Steps:** Once you've identified that CP is suitable, use the [Problem Analysis Framework](problem-analysis-framework.md) to systematically decompose your problem into variables, constraints, and objectives.
