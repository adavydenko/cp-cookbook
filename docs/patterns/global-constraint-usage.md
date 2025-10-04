# Global Constraint Usage: When to Use Specific Global Constraints

This document provides comprehensive guidance on when and how to use specific global constraints in constraint programming, covering their properties, applications, and implementation strategies.

## 📋 Table of Contents

1. [Global Constraint Principles](#global-constraint-principles)
2. [Assignment Global Constraints](#assignment-global-constraints)
3. [Scheduling Global Constraints](#scheduling-global-constraints)
4. [Sequence Global Constraints](#sequence-global-constraints)
5. [Resource Global Constraints](#resource-global-constraints)
6. [Advanced Global Constraints](#advanced-global-constraints)

## Global Constraint Principles

### **Core Principles**

**Principle 1: Efficiency**
- Global constraints provide better propagation than equivalent binary constraints
- Use global constraints when they capture the problem structure naturally
- Consider the trade-off between modeling simplicity and solving efficiency

**Principle 2: Clarity**
- Global constraints make models more readable and maintainable
- Use global constraints to express high-level problem requirements
- Avoid over-complex global constraints that obscure the problem structure

**Principle 3: Propagation**
- Global constraints enable stronger constraint propagation
- Use global constraints that provide good domain reduction
- Consider the propagation strength of different global constraints

### **When to Use Global Constraints**

**Use Case 1: Natural Problem Structure**
- When the problem naturally fits a global constraint pattern
- When binary constraints would be overly complex
- When the problem has inherent global relationships

**Use Case 2: Performance Requirements**
- When equivalent binary constraints perform poorly
- When strong propagation is needed
- When the problem size makes binary constraints impractical

**Use Case 3: Model Clarity**
- When global constraints make the model more understandable
- When the problem has high-level structural requirements
- When maintenance and debugging are important

## Assignment Global Constraints

### **AllDifferent Constraint**

**When to Use:**
- One-to-one assignment problems
- Permutation problems
- Scheduling with unique resource assignments

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(n²) for propagation
- **Applications:** Assignment, scheduling, routing

**Implementation:**

This code demonstrates basic AllDifferent constraint usage for one-to-one assignments. It shows how to apply AllDifferent with exceptions and conditional constraints, ensuring each variable gets a unique value while handling special cases.

```python
def alldifferent_usage_pattern(model, variables):
    """Use AllDifferent for one-to-one assignments"""
    # Basic AllDifferent
    model.AddAllDifferent(variables)
    
    # AllDifferent with exceptions
    filtered_variables = [var for var in variables if var not in exceptions]
    if filtered_variables:
        model.AddAllDifferent(filtered_variables)
    
    # AllDifferent with conditions
    for var, condition in zip(variables, conditions):
        model.Add(var != -1).OnlyEnforceIf(condition)
        model.Add(var == -1).OnlyEnforceIf(condition.Not())
    
    return variables
```

**Advanced Usage:**

This advanced pattern extends AllDifferent with value restrictions and domain constraints. It ensures variables stay within specified bounds while maintaining the uniqueness property, useful for complex assignment problems with additional requirements.

```python
def alldifferent_advanced_pattern(model, variables, constraints):
    """Advanced AllDifferent usage with additional constraints"""
    # AllDifferent with value restrictions
    for var in variables:
        model.Add(var >= 1)
        model.Add(var <= len(variables))
    
    # AllDifferent with domain restrictions
    for var, domain in zip(variables, domains):
        model.Add(var >= domain[0])
        model.Add(var <= domain[1])
    
    # Apply AllDifferent
    model.AddAllDifferent(variables)
    
    return variables
```

### **Element Constraint**

**When to Use:**
- Table lookups
- Dynamic programming
- Index-based assignments

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(1) for propagation
- **Applications:** Table constraints, dynamic programming

**Implementation:**

This code shows how to use Element constraints for table lookups and dynamic array access. It demonstrates basic Element usage with bounds checking and conditional enforcement, enabling efficient index-based value retrieval.

```python
def element_usage_pattern(model, index, array, value):
    """Use Element for table lookups"""
    # Basic Element constraint
    model.AddElement(index, array, value)
    
    # Element with bounds
    model.AddElement(index, array, value).OnlyEnforceIf(bounds)
    
    # Element with conditions
    for i, array_value in enumerate(array):
        model.Add(value == array_value).OnlyEnforceIf(index == i)
    
    return value
```

**Advanced Usage:**

This advanced Element pattern handles multiple conditional arrays and complex lookup scenarios. It links condition values to main values through reified constraints, enabling sophisticated table-based decision making.

```python
def element_advanced_pattern(model, index, array, value, conditions):
    """Advanced Element usage with conditions"""
    # Element with multiple conditions
    for condition, condition_array in conditions.items():
        condition_value = model.NewIntVar(0, 1000, f'condition_{condition}')
        model.AddElement(index, condition_array, condition_value)
        
        # Link condition value to main value
        model.Add(value == condition_value).OnlyEnforceIf(condition)
    
    return value
```

### **Circuit Constraint**

**When to Use:**
- Hamiltonian cycle problems
- Traveling salesman problems
- Vehicle routing problems

**Properties:**
- **Propagation:** Arc consistency
- **Time Complexity:** O(n) for propagation
- **Applications:** Routing, sequencing, TSP

**Implementation:**

This code implements Circuit constraints for Hamiltonian cycle problems and routing. It shows basic circuit formation with cost optimization and self-loop prevention, essential for traveling salesman and vehicle routing problems.

```python
def circuit_usage_pattern(model, variables):
    """Use Circuit for Hamiltonian cycles"""
    # Basic Circuit constraint
    model.AddCircuit(variables)
    
    # Circuit with costs
    model.AddCircuitWithCosts(variables, costs)
    
    # Circuit with conditions
    for i, var in enumerate(variables):
        model.Add(var != i)  # No self-loops
    
    return variables
```

**Advanced Usage:**

This advanced Circuit pattern combines cost optimization with capacity constraints. It calculates total costs while enforcing additional routing constraints, making it suitable for complex vehicle routing with resource limitations.

```python
def circuit_advanced_pattern(model, variables, costs, constraints):
    """Advanced Circuit usage with costs and constraints"""
    # Circuit with cost optimization
    total_cost = model.NewIntVar(0, sum(costs.values()), 'total_cost')
    model.AddCircuitWithCosts(variables, costs)
    model.Add(total_cost == sum(costs[variables[i]] for i in range(len(variables))))
    
    # Circuit with additional constraints
    for i, var in enumerate(variables):
        # No self-loops
        model.Add(var != i)
        
        # Capacity constraints
        if capacity_constraints[i]:
            model.Add(capacity_constraints[i])
    
    return variables
```

## Scheduling Global Constraints

### **Cumulative Constraint**

**When to Use:**
- Resource-constrained scheduling
- Project scheduling
- Resource allocation problems

**Properties:**
- **Propagation:** Bound consistency
- **Time Complexity:** O(n log n) for propagation
- **Applications:** Scheduling, resource allocation

**Implementation:**

This code demonstrates Cumulative constraints for resource-constrained scheduling. It creates task intervals with resource demands and enforces capacity limits, enabling efficient project scheduling and resource allocation.

```python
def cumulative_usage_pattern(model, tasks, resources, capacity):
    """Use Cumulative for resource-constrained scheduling"""
    # Create task intervals
    intervals = []
    demands = []
    
    for task in tasks:
        interval = model.NewIntervalVar(
            task.start, task.duration, task.start + task.duration, f'interval_{task}'
        )
        intervals.append(interval)
        demands.append(task.resource_need)
    
    # Apply Cumulative constraint
    model.AddCumulative(intervals, demands, capacity)
    
    return intervals
```

**Advanced Usage:**

This advanced Cumulative pattern handles multiple resources with different capacities and complex task constraints. It manages multi-resource scheduling with duration and timing constraints, suitable for large-scale project management.

```python
def cumulative_advanced_pattern(model, tasks, resources, capacities, constraints):
    """Advanced Cumulative usage with multiple resources and constraints"""
    # Multi-resource Cumulative
    for resource in resources:
        resource_intervals = []
        resource_demands = []
        
        for task in tasks:
            if resource in task.resource_requirements:
                interval = model.NewIntervalVar(
                    task.start, task.duration, task.start + task.duration, 
                    f'interval_{task}_{resource}'
                )
                resource_intervals.append(interval)
                resource_demands.append(task.resource_requirements[resource])
        
        if resource_intervals:
            model.AddCumulative(resource_intervals, resource_demands, capacities[resource])
    
    # Cumulative with additional constraints
    for task in tasks:
        # Task duration constraints
        model.Add(task.duration >= task.min_duration)
        model.Add(task.duration <= task.max_duration)
        
        # Task start time constraints
        model.Add(task.start >= task.earliest_start)
        model.Add(task.start <= task.latest_start)
    
    return intervals
```

### **NoOverlap Constraint**

**When to Use:**
- Non-overlapping intervals
- Rectangle packing
- Spatial scheduling

**Properties:**
- **Propagation:** Arc consistency
- **Time Complexity:** O(n²) for propagation
- **Applications:** Packing, spatial scheduling, interval scheduling

**Implementation:**

This code shows NoOverlap constraints for non-overlapping interval scheduling. It ensures intervals don't conflict while allowing optional intervals, useful for spatial scheduling and rectangle packing problems.

```python
def nooverlap_usage_pattern(model, intervals):
    """Use NoOverlap for non-overlapping intervals"""
    # Basic NoOverlap constraint
    model.AddNoOverlap(intervals)
    
    # NoOverlap with conditions
    for interval in intervals:
        model.Add(interval.present == 1)  # Interval must be present
    
    return intervals
```

**Advanced Usage:**

This advanced NoOverlap pattern handles optional intervals with complex duration and timing constraints. It manages interval presence conditions while enforcing additional scheduling requirements, enabling flexible resource allocation.

```python
def nooverlap_advanced_pattern(model, intervals, constraints):
    """Advanced NoOverlap usage with additional constraints"""
    # NoOverlap with optional intervals
    for interval in intervals:
        if interval.optional:
            model.Add(interval.present == 1).OnlyEnforceIf(interval.required)
            model.Add(interval.present == 0).OnlyEnforceIf(interval.required.Not())
    
    # Apply NoOverlap
    model.AddNoOverlap(intervals)
    
    # Additional constraints
    for interval in intervals:
        # Duration constraints
        model.Add(interval.duration >= interval.min_duration)
        model.Add(interval.duration <= interval.max_duration)
        
        # Start time constraints
        model.Add(interval.start >= interval.earliest_start)
        model.Add(interval.start <= interval.latest_start)
    
    return intervals
```

## Sequence Global Constraints

### **Regular Constraint**

**When to Use:**
- Pattern matching
- Sequence validation
- Grammar constraints

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(n|Q|) where |Q| is automaton states
- **Applications:** Pattern matching, sequence validation

**Implementation:**

This code demonstrates Regular constraints for pattern matching and sequence validation. It enforces automaton-based grammar constraints with cost optimization, enabling complex sequence validation and pattern recognition.

```python
def regular_usage_pattern(model, sequence_vars, automaton):
    """Use Regular for pattern matching"""
    # Basic Regular constraint
    model.AddRegular(sequence_vars, automaton)
    
    # Regular with costs
    model.AddRegularWithCosts(sequence_vars, automaton, costs)
    
    # Regular with conditions
    for i, var in enumerate(sequence_vars):
        model.Add(var >= automaton.min_value)
        model.Add(var <= automaton.max_value)
    
    return sequence_vars
```

**Advanced Usage:**

This advanced Regular pattern handles multiple automata and cost optimization. It manages complex sequence validation with position constraints and cost calculations, suitable for sophisticated pattern matching applications.

```python
def regular_advanced_pattern(model, sequence_vars, automaton, constraints):
    """Advanced Regular usage with additional constraints"""
    # Regular with multiple automata
    for automaton_name, automaton in automata.items():
        automaton_vars = [var for var in sequence_vars if var in automaton.variables]
        model.AddRegular(automaton_vars, automaton)
    
    # Regular with cost optimization
    total_cost = model.NewIntVar(0, automaton.max_cost, 'total_cost')
    model.AddRegularWithCosts(sequence_vars, automaton, costs)
    model.Add(total_cost == sum(costs[sequence_vars[i]] for i in range(len(sequence_vars))))
    
    # Regular with additional constraints
    for i, var in enumerate(sequence_vars):
        # Value constraints
        model.Add(var >= automaton.min_value)
        model.Add(var <= automaton.max_value)
        
        # Position constraints
        if position_constraints[i]:
            model.Add(position_constraints[i])
    
    return sequence_vars
```

### **Stretch Constraint**

**When to Use:**
- Work pattern scheduling
- Shift scheduling
- Sequence pattern constraints

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(n) for propagation
- **Applications:** Shift scheduling, work patterns

**Implementation:**

This code shows Stretch constraints for work pattern scheduling and shift management. It enforces minimum and maximum run lengths for specific values, essential for shift scheduling and work pattern constraints.

```python
def stretch_usage_pattern(model, sequence_vars, values, min_lengths, max_lengths):
    """Use Stretch for sequence patterns"""
    # Basic Stretch constraint
    model.AddStretch(sequence_vars, values, min_lengths, max_lengths)
    
    # Stretch with conditions
    for i, var in enumerate(sequence_vars):
        model.Add(var >= min(values))
        model.Add(var <= max(values))
    
    return sequence_vars
```

**Advanced Usage:**

This advanced Stretch pattern handles multiple value sets with cost optimization. It manages complex work patterns with position constraints and cost calculations, enabling sophisticated shift scheduling systems.

```python
def stretch_advanced_pattern(model, sequence_vars, values, min_lengths, max_lengths, constraints):
    """Advanced Stretch usage with additional constraints"""
    # Stretch with multiple value sets
    for value_set in values:
        model.AddStretch(sequence_vars, value_set, min_lengths, max_lengths)
    
    # Stretch with cost optimization
    total_cost = model.NewIntVar(0, max_cost, 'total_cost')
    model.AddStretchWithCosts(sequence_vars, values, min_lengths, max_lengths, costs)
    model.Add(total_cost == sum(costs[sequence_vars[i]] for i in range(len(sequence_vars))))
    
    # Stretch with additional constraints
    for i, var in enumerate(sequence_vars):
        # Value constraints
        model.Add(var >= min(values))
        model.Add(var <= max(values))
        
        # Position constraints
        if position_constraints[i]:
            model.Add(position_constraints[i])
    
    return sequence_vars
```

## Resource Global Constraints

### **GlobalCardinality Constraint**

**When to Use:**
- Distribution problems
- Quota constraints
- Resource allocation with quotas

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(n) for propagation
- **Applications:** Distribution, quota management

**Implementation:**

This code demonstrates GlobalCardinality constraints for distribution problems and quota management. It enforces exact counts for specific values across variables, essential for fair resource allocation and distribution problems.

```python
def globalcardinality_usage_pattern(model, variables, values, counts):
    """Use GlobalCardinality for distribution problems"""
    # Basic GlobalCardinality constraint
    model.AddGlobalCardinality(variables, values, counts)
    
    # GlobalCardinality with conditions
    for var in variables:
        model.Add(var >= min(values))
        model.Add(var <= max(values))
    
    return variables
```

**Advanced Usage:**

This advanced GlobalCardinality pattern handles multiple value sets with cost optimization. It manages complex distribution requirements with position constraints and cost calculations, enabling sophisticated quota management systems.

```python
def globalcardinality_advanced_pattern(model, variables, values, counts, constraints):
    """Advanced GlobalCardinality usage with additional constraints"""
    # GlobalCardinality with multiple value sets
    for value_set in values:
        model.AddGlobalCardinality(variables, value_set, counts[value_set])
    
    # GlobalCardinality with cost optimization
    total_cost = model.NewIntVar(0, max_cost, 'total_cost')
    model.AddGlobalCardinalityWithCosts(variables, values, counts, costs)
    model.Add(total_cost == sum(costs[variables[i]] for i in range(len(variables))))
    
    # GlobalCardinality with additional constraints
    for i, var in enumerate(variables):
        # Value constraints
        model.Add(var >= min(values))
        model.Add(var <= max(values))
        
        # Position constraints
        if position_constraints[i]:
            model.Add(position_constraints[i])
    
    return variables
```

### **Table Constraint**

**When to Use:**
- Complex business rules
- Data validation
- Constraint satisfaction with tables

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(|table|) for propagation
- **Applications:** Business rules, data validation

**Implementation:**

This code shows Table constraints for complex business rules and data validation. It enforces allowed combinations of variable values through lookup tables, enabling efficient implementation of complex business logic.

```python
def table_usage_pattern(model, variables, table):
    """Use Table for complex business rules"""
    # Basic Table constraint
    model.AddTable(variables, table)
    
    # Table with conditions
    for var in variables:
        model.Add(var >= min(table.values()))
        model.Add(var <= max(table.values()))
    
    return variables
```

**Advanced Usage:**

This advanced Table pattern handles multiple tables with cost optimization. It manages complex business rules with position constraints and cost calculations, enabling sophisticated rule-based decision making.

```python
def table_advanced_pattern(model, variables, table, constraints):
    """Advanced Table usage with additional constraints"""
    # Table with multiple tables
    for table_name, table_data in tables.items():
        model.AddTable(variables, table_data)
    
    # Table with cost optimization
    total_cost = model.NewIntVar(0, max_cost, 'total_cost')
    model.AddTableWithCosts(variables, table, costs)
    model.Add(total_cost == sum(costs[variables[i]] for i in range(len(variables))))
    
    # Table with additional constraints
    for i, var in enumerate(variables):
        # Value constraints
        model.Add(var >= min(table.values()))
        model.Add(var <= max(table.values()))
        
        # Position constraints
        if position_constraints[i]:
            model.Add(position_constraints[i])
    
    return variables
```

## Advanced Global Constraints

### **Sequence Constraint**

**When to Use:**
- Subsequence constraints
- Pattern matching
- Sequence validation

**Properties:**
- **Propagation:** Domain consistency
- **Time Complexity:** O(n²) for propagation
- **Applications:** Pattern matching, sequence validation

**Implementation:**

This code demonstrates Sequence constraints for subsequence pattern matching. It enforces occurrence counts of specific patterns within sequences, useful for quality control and pattern validation in manufacturing and data analysis.

```python
def sequence_usage_pattern(model, sequence_vars, pattern, min_count, max_count):
    """Use Sequence for subsequence constraints"""
    # Basic Sequence constraint
    model.AddSequence(sequence_vars, pattern, min_count, max_count)
    
    # Sequence with conditions
    for i, var in enumerate(sequence_vars):
        model.Add(var >= min(pattern))
        model.Add(var <= max(pattern))
    
    return sequence_vars
```

**Advanced Usage:**

This advanced Sequence pattern handles multiple patterns with cost optimization. It manages complex sequence validation with position constraints and cost calculations, enabling sophisticated pattern recognition and quality control systems.

```python
def sequence_advanced_pattern(model, sequence_vars, patterns, constraints):
    """Advanced Sequence usage with multiple patterns"""
    # Sequence with multiple patterns
    for pattern_name, pattern_data in patterns.items():
        model.AddSequence(sequence_vars, pattern_data['pattern'], 
                         pattern_data['min_count'], pattern_data['max_count'])
    
    # Sequence with cost optimization
    total_cost = model.NewIntVar(0, max_cost, 'total_cost')
    model.AddSequenceWithCosts(sequence_vars, patterns, costs)
    model.Add(total_cost == sum(costs[sequence_vars[i]] for i in range(len(sequence_vars))))
    
    # Sequence with additional constraints
    for i, var in enumerate(sequence_vars):
        # Value constraints
        model.Add(var >= min(pattern))
        model.Add(var <= max(pattern))
        
        # Position constraints
        if position_constraints[i]:
            model.Add(position_constraints[i])
    
    return sequence_vars
```

## Global Constraint Selection Guide

### **Problem Type Mapping**

| Problem Type | Recommended Global Constraints | Alternative Constraints |
|-------------|-------------------------------|------------------------|
| **Assignment** | AllDifferent, Element | Binary constraints |
| **Scheduling** | Cumulative, NoOverlap | Resource constraints |
| **Routing** | Circuit, Element | Path constraints |
| **Packing** | Cumulative, NoOverlap | Geometric constraints |
| **Sequencing** | Regular, Stretch | Sequence constraints |
| **Distribution** | GlobalCardinality, Table | Count constraints |

### **Performance Considerations**

**Constraint Propagation:**
- Choose global constraints with strong propagation
- Consider the trade-off between modeling simplicity and solving efficiency
- Use global constraints that provide good domain reduction

**Search Efficiency:**
- Global constraints should support good branching strategies
- Consider variable ordering heuristics
- Enable effective value selection

**Scaling Behavior:**
- Consider how global constraints perform as problems grow
- Use global constraints that scale well with problem size
- Consider decomposition for very large problems

### **Implementation Best Practices**

1. **Choose Appropriate Constraints**: Match global constraints to problem structure
2. **Consider Propagation Strength**: Use constraints that provide good domain reduction
3. **Balance Complexity**: Avoid over-complex global constraints
4. **Test Performance**: Benchmark different constraint formulations
5. **Document Choices**: Explain why specific global constraints were chosen

---

**Mastering global constraint usage is essential for effective constraint programming - the right global constraints can dramatically improve model clarity and solving efficiency!**
