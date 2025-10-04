# Variable Design Patterns: How to Choose and Structure Variables

This document provides comprehensive guidance on variable design patterns in constraint programming, covering how to choose appropriate variable representations and structure them effectively for different problem types.

## 📋 Table of Contents

1. [Variable Design Principles](#variable-design-principles)
2. [Basic Variable Patterns](#basic-variable-patterns)
3. [Advanced Variable Patterns](#advanced-variable-patterns)
4. [Variable Transformation Patterns](#variable-transformation-patterns)
5. [Performance Considerations](#performance-considerations)
6. [Common Pitfalls](#common-pitfalls)

## Variable Design Principles

### **Core Design Principles**

**Principle 1: Minimality**
- Use the minimum number of variables necessary
- Avoid redundant variables
- Prefer compact representations

**Principle 2: Clarity**
- Variables should have clear, intuitive meanings
- Use descriptive names
- Maintain consistent naming conventions

**Principle 3: Efficiency**
- Choose variable types that enable good propagation
- Consider domain size and constraint interactions
- Optimize for the solving algorithm

### **Variable Selection Criteria**

**Criteria 1: Problem Structure**
- Match variables to natural problem entities
- Consider problem symmetries
- Account for problem constraints

**Criteria 2: Constraint Interactions**
- Variables should enable effective constraint propagation
- Consider global constraint requirements
- Balance between local and global constraints

**Criteria 3: Search Efficiency**
- Variables should support good branching strategies
- Consider variable ordering heuristics
- Enable effective value selection

## Basic Variable Patterns

### **Assignment Variables**

**Pattern 1: Direct Assignment**

This pattern creates boolean variables for each entity-position pair, ensuring each entity is assigned to exactly one position and each position has at most one entity. It's ideal for assignment problems where you need explicit control over all possible assignments.

```python
# Pattern: Direct assignment of entities to positions
def direct_assignment_pattern(model, entities, positions):
    """Assign entities directly to positions"""
    assignments = {}
    for entity in entities:
        for position in positions:
            assignments[(entity, position)] = model.NewBoolVar(
                f'assign_{entity}_to_{position}'
            )
    
    # Each entity assigned to exactly one position
    for entity in entities:
        model.Add(sum(assignments[(entity, pos)] for pos in positions) == 1)
    
    # Each position assigned to at most one entity
    for position in positions:
        model.Add(sum(assignments[(ent, position)] for ent in entities) <= 1)
    
    return assignments
```

**Pattern 2: Index Variables**

This pattern uses integer variables to represent the position index of each entity, leveraging the AllDifferent constraint for uniqueness. It's more compact than direct assignment and works well when you only need to know which position each entity occupies.

```python
# Pattern: Use index variables for assignment
def index_assignment_pattern(model, entities, positions):
    """Use index variables for assignment"""
    # entity_to_position[entity] = position index
    entity_to_position = {}
    for entity in entities:
        entity_to_position[entity] = model.NewIntVar(
            0, len(positions) - 1, f'pos_{entity}'
        )
    
    # AllDifferent constraint ensures unique assignments
    model.AddAllDifferent([entity_to_position[entity] for entity in entities])
    
    return entity_to_position
```

### **Scheduling Variables**

**Pattern 3: Start Time Variables**

This pattern creates integer variables for task start times within their feasible time windows. It's the foundation of scheduling problems, allowing you to model temporal constraints and resource usage over time.

```python
# Pattern: Start time variables for scheduling
def start_time_pattern(model, tasks, time_horizon):
    """Use start time variables for task scheduling"""
    start_times = {}
    for task in tasks:
        start_times[task] = model.NewIntVar(
            task.earliest_start, 
            task.latest_start, 
            f'start_{task}'
        )
    
    # Duration constraints
    for task in tasks:
        model.Add(start_times[task] + task.duration <= time_horizon)
    
    return start_times
```

**Pattern 4: Interval Variables**

This pattern uses optional interval variables that can represent tasks that may or may not be scheduled. It's powerful for complex scheduling where tasks are optional, have flexible timing, or need to be conditionally included based on other decisions.

```python
# Pattern: Interval variables for complex scheduling
def interval_pattern(model, tasks, time_horizon):
    """Use interval variables for scheduling with optional tasks"""
    intervals = {}
    for task in tasks:
        # Optional interval: task may or may not be scheduled
        intervals[task] = model.NewOptionalIntervalVar(
            start_time=model.NewIntVar(0, time_horizon, f'start_{task}'),
            duration=task.duration,
            end_time=model.NewIntVar(0, time_horizon, f'end_{task}'),
            is_present=model.NewBoolVar(f'present_{task}'),
            name=f'interval_{task}'
        )
    
    return intervals
```

### **Resource Variables**

**Pattern 5: Resource Assignment**

This pattern creates boolean variables for task-resource assignments, ensuring each task is assigned to exactly one compatible resource. It's essential for resource-constrained scheduling problems where tasks have specific resource requirements.

```python
# Pattern: Resource assignment variables
def resource_assignment_pattern(model, tasks, resources):
    """Assign tasks to resources"""
    assignments = {}
    for task in tasks:
        for resource in resources:
            if resource.can_handle(task):
                assignments[(task, resource)] = model.NewBoolVar(
                    f'assign_{task}_to_{resource}'
                )
    
    # Each task assigned to exactly one compatible resource
    for task in tasks:
        compatible_resources = [
            assignments[(task, resource)]
            for resource in resources
            if (task, resource) in assignments
        ]
        model.Add(sum(compatible_resources) == 1)
    
    return assignments
```

**Pattern 6: Resource Usage Variables**

This pattern models resource usage over time by creating boolean variables for each task-resource-time combination. It enables complex resource capacity constraints and allows tracking of resource utilization patterns throughout the scheduling horizon.

```python
# Pattern: Resource usage variables
def resource_usage_pattern(model, tasks, resources, time_horizon):
    """Model resource usage over time"""
    usage = {}
    for task in tasks:
        for resource in resources:
            for time in range(time_horizon):
                usage[(task, resource, time)] = model.NewBoolVar(
                    f'usage_{task}_{resource}_{time}'
                )
    
    # Link usage to task scheduling
    for task in tasks:
        for resource in resources:
            if (task, resource) in task.resource_requirements:
                for time in range(time_horizon):
                    # Usage is 1 if task is active at this time on this resource
                    task_active = model.NewBoolVar(f'active_{task}_{time}')
                    model.Add(task_active == 1).OnlyEnforceIf([
                        model.NewBoolVar(f'started_{task}_{time}'),
                        model.NewBoolVar(f'not_finished_{task}_{time}')
                    ])
                    model.Add(usage[(task, resource, time)] == task_active)
    
    return usage
```

## Advanced Variable Patterns

### **Multi-Dimensional Variables**

**Pattern 7: Matrix Variables**

This pattern creates a 2D matrix of integer variables for problems requiring 2D assignments, such as Sudoku or Latin squares. It uses AllDifferent constraints on rows and columns to ensure uniqueness, making it ideal for grid-based constraint problems.

```python
# Pattern: Matrix variables for 2D assignments
def matrix_variable_pattern(model, rows, cols, domain_size):
    """Use matrix variables for 2D assignments"""
    matrix = {}
    for row in rows:
        for col in cols:
            matrix[(row, col)] = model.NewIntVar(
                0, domain_size - 1, f'matrix_{row}_{col}'
            )
    
    # Row constraints
    for row in rows:
        row_vars = [matrix[(row, col)] for col in cols]
        model.AddAllDifferent(row_vars)
    
    # Column constraints
    for col in cols:
        col_vars = [matrix[(row, col)] for row in rows]
        model.AddAllDifferent(col_vars)
    
    return matrix
```

**Pattern 8: Hierarchical Variables**

This pattern creates a hierarchical structure of variables for multi-level decision problems. It uses Element constraints to link variables across levels, enabling modeling of complex organizational structures or decision hierarchies.

```python
# Pattern: Hierarchical variable structure
def hierarchical_variable_pattern(model, levels, entities_per_level):
    """Use hierarchical variables for multi-level decisions"""
    hierarchy = {}
    
    for level in levels:
        hierarchy[level] = {}
        for entity in entities_per_level[level]:
            hierarchy[level][entity] = model.NewIntVar(
                0, len(entities_per_level[level + 1]) - 1 if level < len(levels) - 1 else 0,
                f'level_{level}_{entity}'
            )
    
    # Link levels with constraints
    for level in range(len(levels) - 1):
        for entity in entities_per_level[level]:
            current_var = hierarchy[level][entity]
            next_level_vars = [hierarchy[level + 1][next_entity] 
                             for next_entity in entities_per_level[level + 1]]
            # Link current level to next level
            model.AddElement(current_var, next_level_vars, 
                           model.NewIntVar(0, 1000, f'link_{level}_{entity}'))
    
    return hierarchy
```

### **Auxiliary Variables**

**Pattern 9: Indicator Variables**

This pattern creates boolean indicator variables that represent the truth value of conditions, enabling conditional logic in constraints. It's essential for modeling "if-then" relationships and conditional constraints in complex decision problems.

```python
# Pattern: Indicator variables for conditional logic
def indicator_variable_pattern(model, conditions, consequences):
    """Use indicator variables for conditional constraints"""
    indicators = {}
    
    for condition in conditions:
        indicators[condition] = model.NewBoolVar(f'indic_{condition}')
        
        # Link indicator to condition
        model.Add(condition).OnlyEnforceIf(indicators[condition])
        model.Add(condition.Not()).OnlyEnforceIf(indicators[condition].Not())
    
    # Link indicators to consequences
    for condition, consequence in zip(conditions, consequences):
        model.Add(consequence).OnlyEnforceIf(indicators[condition])
    
    return indicators
```

**Pattern 10: Aggregation Variables**

This pattern creates variables that represent aggregated values (sum, max, min) of other variables. It's useful for optimization objectives and constraints that depend on summary statistics, enabling efficient modeling of aggregate properties.

```python
# Pattern: Aggregation variables for summaries
def aggregation_variable_pattern(model, items, aggregation_type):
    """Use aggregation variables for summary statistics"""
    if aggregation_type == 'sum':
        total = model.NewIntVar(0, sum(item.max_value for item in items), 'total')
        model.Add(total == sum(item.variable for item in items))
        
    elif aggregation_type == 'max':
        maximum = model.NewIntVar(0, max(item.max_value for item in items), 'max')
        for item in items:
            model.Add(maximum >= item.variable)
        # At least one item equals the maximum
        model.AddBoolOr([maximum == item.variable for item in items])
        
    elif aggregation_type == 'min':
        minimum = model.NewIntVar(0, max(item.max_value for item in items), 'min')
        for item in items:
            model.Add(minimum <= item.variable)
        # At least one item equals the minimum
        model.AddBoolOr([minimum == item.variable for item in items])
    
    return locals()[aggregation_type]
```

### **Temporal Variables**

**Pattern 11: Time-Series Variables**

This pattern creates time-series variables that track entity states over time, enabling temporal modeling with state transitions. It's essential for dynamic problems where entities change state over time, such as inventory management or system state tracking.

```python
# Pattern: Time-series variables for temporal problems
def time_series_pattern(model, entities, time_horizon):
    """Use time-series variables for temporal modeling"""
    time_series = {}
    
    for entity in entities:
        time_series[entity] = []
        for time in range(time_horizon):
            time_series[entity].append(
                model.NewIntVar(0, 1, f'state_{entity}_{time}')
            )
    
    # Temporal constraints
    for entity in entities:
        for time in range(time_horizon - 1):
            # State transitions
            current_state = time_series[entity][time]
            next_state = time_series[entity][time + 1]
            
            # Example: If entity is active, it can stay active or become inactive
            model.AddImplication(current_state, 
                               model.NewBoolOr([current_state, next_state.Not()]))
    
    return time_series
```

**Pattern 12: Event Variables**

This pattern creates integer variables representing the time when discrete events occur, enabling modeling of event sequences and precedence relationships. It's ideal for project scheduling and event-based optimization problems.

```python
# Pattern: Event variables for discrete events
def event_variable_pattern(model, events, time_horizon):
    """Use event variables for discrete event modeling"""
    event_vars = {}
    
    for event in events:
        event_vars[event] = model.NewIntVar(0, time_horizon - 1, f'event_{event}')
    
    # Event ordering constraints
    for i, event1 in enumerate(events):
        for j, event2 in enumerate(events[i+1:], i+1):
            # Some events must occur before others
            if event1.must_precede(event2):
                model.Add(event_vars[event1] < event_vars[event2])
    
    return event_vars
```

## Variable Transformation Patterns

### **Domain Transformation**

**Pattern 13: Domain Mapping**

This pattern transforms variables from one domain to another using mapping functions, enabling domain-specific modeling while maintaining constraint relationships. It's useful when you need to work with different representations of the same underlying problem.

```python
# Pattern: Map variables to different domains
def domain_mapping_pattern(model, variables, mapping_function):
    """Map variables to different domains using transformation"""
    mapped_vars = {}
    
    for var_name, var in variables.items():
        # Create mapped variable
        mapped_vars[var_name] = model.NewIntVar(
            mapping_function.domain_min,
            mapping_function.domain_max,
            f'mapped_{var_name}'
        )
        
        # Add mapping constraint
        model.Add(mapped_vars[var_name] == mapping_function(var))
    
    return mapped_vars
```

**Pattern 14: Variable Decomposition**

This pattern breaks down complex variables into simpler components, making the problem more tractable and enabling better constraint propagation. It's particularly useful for large-scale problems where decomposition can improve solving performance.

```python
# Pattern: Decompose complex variables into simpler ones
def variable_decomposition_pattern(model, complex_var, decomposition):
    """Decompose complex variable into simpler components"""
    components = {}
    
    for component_name, component_info in decomposition.items():
        components[component_name] = model.NewIntVar(
            component_info['min'], component_info['max'], 
            f'{complex_var}_{component_name}'
        )
    
    # Reconstruction constraint
    model.Add(complex_var == sum(components.values()))
    
    # Component constraints
    for component_name, component_info in decomposition.items():
        if 'constraints' in component_info:
            for constraint in component_info['constraints']:
                model.Add(constraint(components[component_name]))
    
    return components
```

### **Symmetry Breaking Variables**

**Pattern 15: Lexicographic Ordering**

This pattern uses lexicographic ordering constraints to break symmetries in the solution space, reducing the search space and improving solving efficiency. It's essential for problems with many equivalent solutions that differ only in variable ordering.

```python
# Pattern: Lexicographic ordering for symmetry breaking
def lexicographic_ordering_pattern(model, variable_groups):
    """Use lexicographic ordering to break symmetries"""
    for i in range(len(variable_groups) - 1):
        current_group = variable_groups[i]
        next_group = variable_groups[i + 1]
        
        # Create lexicographic constraint
        model.AddLexicographicLessOrEqual(current_group, next_group)
```

**Pattern 16: Canonical Form Variables**

This pattern creates canonical form variables that represent a standardized version of the original variables, helping to break symmetries and reduce the solution space. It's particularly useful for problems with many equivalent solutions that can be transformed into a canonical representation.

```python
# Pattern: Canonical form variables for symmetry breaking
def canonical_form_pattern(model, variables, canonical_function):
    """Use canonical form variables to break symmetries"""
    canonical_vars = {}
    
    for var_name, var in variables.items():
        canonical_vars[var_name] = model.NewIntVar(
            canonical_function.domain_min,
            canonical_function.domain_max,
            f'canonical_{var_name}'
        )
        
        # Link to canonical form
        model.Add(canonical_vars[var_name] == canonical_function(var))
    
    return canonical_vars
```

## Performance Considerations

### **Variable Efficiency Guidelines**

**Guideline 1: Domain Size**
- Prefer smaller domains when possible
- Use appropriate variable types (Bool vs Int)
- Consider domain reduction techniques

**Guideline 2: Constraint Propagation**
- Choose variables that enable good propagation
- Consider global constraint requirements
- Balance between local and global constraints

**Guideline 3: Search Efficiency**
- Variables should support good branching
- Consider variable ordering heuristics
- Enable effective value selection

### **Performance Patterns**

**Pattern 17: Lazy Variables**

This pattern creates variables only when they are needed based on specific conditions, reducing memory usage and improving performance for large problems. It's particularly effective for problems where many variables might never be used in the final solution.

```python
# Pattern: Lazy variable creation for large problems
def lazy_variable_pattern(model, entities, create_condition):
    """Create variables only when needed"""
    variables = {}
    
    for entity in entities:
        if create_condition(entity):
            variables[entity] = model.NewIntVar(
                entity.domain_min, entity.domain_max, f'var_{entity}'
            )
    
    return variables
```

**Pattern 18: Variable Pooling**

This pattern reuses variables from a pool when possible, reducing memory allocation overhead and improving performance for problems with many similar variable types. It's particularly useful for problems where variables have similar domains and can be reused across different contexts.

```python
# Pattern: Variable pooling for memory efficiency
def variable_pooling_pattern(model, variable_pool, usage_tracking):
    """Reuse variables when possible"""
    active_variables = {}
    
    for usage in usage_tracking:
        # Find available variable in pool
        available_var = find_available_variable(variable_pool)
        if available_var:
            active_variables[usage] = available_var
            mark_variable_in_use(available_var)
        else:
            # Create new variable if pool is exhausted
            active_variables[usage] = model.NewIntVar(0, 1000, f'pool_var_{len(variable_pool)}')
            variable_pool.append(active_variables[usage])
    
    return active_variables
```

## Common Pitfalls

### **Pitfall 1: Over-Variableization**

**Problem:**

This code creates too many variables for a simple problem, leading to memory inefficiency and poor performance. The nested loops create 1,000,000 boolean variables when a much simpler representation would suffice.

```python
# Too many variables for simple problem
for i in range(100):
    for j in range(100):
        for k in range(100):
            x[i][j][k] = model.NewBoolVar(f'x_{i}_{j}_{k}')
```

**Solution:**

This improved code uses a single integer variable per item instead of a 3D boolean array, dramatically reducing the number of variables and improving performance while maintaining the same modeling capability.

```python
# Use appropriate variable structure
for i in range(100):
    x[i] = model.NewIntVar(0, 99, f'x_{i}')  # Single variable per item
```

### **Pitfall 2: Inefficient Variable Types**

**Problem:**

This code uses an integer variable for a boolean value, which is inefficient and wastes memory. Integer variables have larger domains and require more processing than boolean variables.

```python
# Using IntVar for boolean values
x = model.NewIntVar(0, 1, 'x')  # Inefficient
```

**Solution:**

This code uses the appropriate boolean variable type, which is more efficient and uses less memory than integer variables for binary decisions.

```python
# Use BoolVar for boolean values
x = model.NewBoolVar('x')  # Efficient
```

### **Pitfall 3: Missing Variable Relationships**

**Problem:**

This code creates variables without establishing relationships between them, leading to an under-constrained model that may have many unintended solutions or fail to capture the problem requirements.

```python
# Variables without proper relationships
x = model.NewIntVar(0, 10, 'x')
y = model.NewIntVar(0, 10, 'y')
# Missing: model.Add(x + y == 10)
```

**Solution:**

This code adds the missing constraint that links the variables together, ensuring they satisfy the problem requirements and creating a properly constrained model.

```python
# Add proper variable relationships
x = model.NewIntVar(0, 10, 'x')
y = model.NewIntVar(0, 10, 'y')
model.Add(x + y == 10)  # Link variables
```

### **Pitfall 4: Poor Variable Naming**

**Problem:**

This code uses generic variable names that don't convey meaning, making the model difficult to understand and maintain. Poor naming can lead to errors and makes debugging much harder.

```python
# Unclear variable names
x1 = model.NewIntVar(0, 10, 'x1')
x2 = model.NewIntVar(0, 10, 'x2')
```

**Solution:**

This code uses clear, descriptive variable names that immediately convey the purpose and meaning of each variable, making the model self-documenting and much easier to understand and maintain.

```python
# Clear, descriptive variable names
task_start_time = model.NewIntVar(0, 100, 'task_start_time')
task_duration = model.NewIntVar(1, 10, 'task_duration')
```

## Best Practices

### **Variable Design Checklist**

1. **Minimality**: Use minimum necessary variables
2. **Clarity**: Clear, intuitive variable meanings
3. **Efficiency**: Appropriate variable types and domains
4. **Relationships**: Proper variable constraints
5. **Naming**: Descriptive, consistent naming
6. **Performance**: Consider propagation and search efficiency

### **Variable Testing**

This code provides a testing framework for validating variable designs with various test scenarios, ensuring that the model behaves correctly under different conditions and produces expected results.

```python
def test_variable_design(model, variables, test_cases):
    """Test variable design with various scenarios"""
    for test_case in test_cases:
        # Set up test scenario
        for var_name, value in test_case.inputs.items():
            if var_name in variables:
                model.Add(variables[var_name] == value)
        
        # Solve and verify
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        if status == cp_model.OPTIMAL:
            # Verify solution
            for var_name, expected in test_case.outputs.items():
                if var_name in variables:
                    actual = solver.Value(variables[var_name])
                    assert actual == expected, f"Variable {var_name}: expected {expected}, got {actual}"
```

---

**Mastering variable design patterns is essential for effective constraint programming - the right variable structure can make the difference between an efficient solution and an intractable problem!**
