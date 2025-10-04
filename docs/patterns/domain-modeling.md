# Domain Modeling: Effective Domain Representation Strategies

This document provides comprehensive guidance on domain modeling in constraint programming, covering how to represent and manipulate variable domains effectively for different problem types.

## 📋 Table of Contents

1. [Domain Design Principles](#domain-design-principles)
2. [Basic Domain Patterns](#basic-domain-patterns)
3. [Advanced Domain Patterns](#advanced-domain-patterns)
4. [Domain Transformation Patterns](#domain-transformation-patterns)
5. [Performance Optimization](#performance-optimization)
6. [Common Pitfalls](#common-pitfalls)

## Domain Design Principles

### **Core Domain Principles**

**Principle 1: Minimality**
- Use the smallest domain that contains all possible values
- Avoid unnecessary domain elements
- Prefer compact representations

**Principle 2: Clarity**
- Domains should clearly represent problem semantics
- Use intuitive value representations
- Maintain consistent domain conventions

**Principle 3: Efficiency**
- Choose domains that enable good constraint propagation
- Consider domain size and constraint interactions
- Optimize for the solving algorithm

### **Domain Selection Criteria**

**Criteria 1: Problem Semantics**
- Match domain values to natural problem entities
- Consider problem constraints and requirements
- Account for problem symmetries

**Criteria 2: Constraint Propagation**
- Domains should enable effective constraint propagation
- Consider global constraint requirements
- Balance between local and global constraints

**Criteria 3: Search Efficiency**
- Domains should support good branching strategies
- Consider variable ordering heuristics
- Enable effective value selection

## Basic Domain Patterns

### **Finite Domain Patterns**

**Pattern 1: Enumeration Domains**

*Creates enumeration domains for categorical variables by mapping entities to integer indices representing different categories with appropriate domain constraints.*

```python
# Pattern: Enumeration domains for categorical values
def enumeration_domain_pattern(model, categories):
    """Use enumeration domains for categorical variables"""
    category_vars = {}
    
    for entity in entities:
        category_vars[entity] = model.NewIntVar(
            0, len(categories) - 1, f'category_{entity}'
        )
    
    # Domain constraints
    for entity in entities:
        model.Add(category_vars[entity] >= 0)
        model.Add(category_vars[entity] < len(categories))
    
    return category_vars
```

**Pattern 2: Range Domains**

*Implements range domains for numerical variables with specified minimum and maximum values, providing simple bounded integer domains.*

```python
# Pattern: Range domains for numerical values
def range_domain_pattern(model, entities, min_val, max_val):
    """Use range domains for numerical variables"""
    value_vars = {}
    
    for entity in entities:
        value_vars[entity] = model.NewIntVar(
            min_val, max_val, f'value_{entity}'
        )
    
    return value_vars
```

**Pattern 3: Sparse Domains**

*Creates sparse domains for specific allowed values using boolean indicators and integer variables, enabling efficient representation of restricted value sets.*

```python
# Pattern: Sparse domains for specific values
def sparse_domain_pattern(model, entities, allowed_values):
    """Use sparse domains for specific allowed values"""
    value_vars = {}
    
    for entity in entities:
        # Create boolean variables for each allowed value
        value_indicators = {}
        for value in allowed_values:
            value_indicators[value] = model.NewBoolVar(
                f'value_{entity}_{value}'
            )
        
        # Exactly one value must be selected
        model.Add(sum(value_indicators.values()) == 1)
        
        # Create integer variable with restricted domain
        value_vars[entity] = model.NewIntVar(
            min(allowed_values), max(allowed_values), f'value_{entity}'
        )
        
        # Link integer variable to boolean indicators
        for value in allowed_values:
            model.Add(value_vars[entity] == value).OnlyEnforceIf(value_indicators[value])
    
    return value_vars
```

### **Boolean Domain Patterns**

**Pattern 4: Boolean Variables**

*Implements boolean domain patterns for binary decisions using boolean variables, enabling efficient representation of yes/no choices.*

```python
# Pattern: Boolean variables for binary decisions
def boolean_domain_pattern(model, decisions):
    """Use boolean variables for binary decisions"""
    decision_vars = {}
    
    for decision in decisions:
        decision_vars[decision] = model.NewBoolVar(f'decision_{decision}')
    
    return decision_vars
```

**Pattern 5: Boolean Combinations**

*Creates boolean combination patterns for complex logical expressions using AND, OR, and NOT operations with boolean variables.*

```python
# Pattern: Boolean combinations for complex logic
def boolean_combination_pattern(model, logical_expressions):
    """Use boolean combinations for complex logical expressions"""
    expression_vars = {}
    
    for expr_name, expr in logical_expressions.items():
        expression_vars[expr_name] = model.NewBoolVar(f'expr_{expr_name}')
        
        # Link boolean variable to expression
        if expr.operator == 'AND':
            model.AddBoolAnd(expr.operands).OnlyEnforceIf(expression_vars[expr_name])
        elif expr.operator == 'OR':
            model.AddBoolOr(expr.operands).OnlyEnforceIf(expression_vars[expr_name])
        elif expr.operator == 'NOT':
            model.AddBoolNot(expr.operand).OnlyEnforceIf(expression_vars[expr_name])
    
    return expression_vars
```

### **Time Domain Patterns**

**Pattern 6: Time Slots**

*Implements time slot domains for task scheduling with earliest and latest start times, ensuring tasks complete within the time horizon.*

```python
# Pattern: Time slot domains for scheduling
def time_slot_domain_pattern(model, tasks, time_horizon):
    """Use time slot domains for task scheduling"""
    start_times = {}
    
    for task in tasks:
        start_times[task] = model.NewIntVar(
            task.earliest_start, task.latest_start, f'start_{task}'
        )
    
    # Time horizon constraints
    for task in tasks:
        model.Add(start_times[task] + task.duration <= time_horizon)
    
    return start_times
```

**Pattern 7: Time Intervals**

*Creates time interval domains for complex scheduling using interval variables that capture start, duration, and end times simultaneously.*

```python
# Pattern: Time interval domains for complex scheduling
def time_interval_domain_pattern(model, tasks, time_horizon):
    """Use time interval domains for complex scheduling"""
    intervals = {}
    
    for task in tasks:
        intervals[task] = model.NewIntervalVar(
            start=model.NewIntVar(0, time_horizon, f'start_{task}'),
            duration=task.duration,
            end=model.NewIntVar(0, time_horizon, f'end_{task}'),
            name=f'interval_{task}'
        )
    
    return intervals
```

## Advanced Domain Patterns

### **Multi-Dimensional Domains**

**Pattern 8: Matrix Domains**

*Implements matrix domains for 2D assignments with AllDifferent constraints on rows and columns, enabling Latin square and similar problems.*

```python
# Pattern: Matrix domains for 2D assignments
def matrix_domain_pattern(model, rows, cols, domain_size):
    """Use matrix domains for 2D assignments"""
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

**Pattern 9: Hierarchical Domains**

*Creates hierarchical domains for multi-level decisions where entities at each level are mapped to entities at the next level, enabling tree-like structures.*

```python
# Pattern: Hierarchical domains for multi-level decisions
def hierarchical_domain_pattern(model, levels, entities_per_level):
    """Use hierarchical domains for multi-level decisions"""
    hierarchy = {}
    
    for level in levels:
        hierarchy[level] = {}
        for entity in entities_per_level[level]:
            hierarchy[level][entity] = model.NewIntVar(
                0, len(entities_per_level[level + 1]) - 1 if level < len(levels) - 1 else 0,
                f'level_{level}_{entity}'
            )
    
    return hierarchy
```

### **Dynamic Domains**

**Pattern 10: Variable Domains**

*Implements variable domains that change during search based on other variables, enabling dynamic domain updates and adaptive constraint propagation.*

```python
# Pattern: Variable domains that change during search
def variable_domain_pattern(model, entities, domain_function):
    """Use variable domains that change during search"""
    domain_vars = {}
    
    for entity in entities:
        # Initial domain
        initial_domain = domain_function(entity, 0)
        domain_vars[entity] = model.NewIntVar(
            initial_domain[0], initial_domain[1], f'domain_{entity}'
        )
        
        # Domain updates based on other variables
        for other_entity in entities:
            if other_entity != entity:
                # Domain depends on other entity's value
                domain_update = model.NewIntVar(
                    domain_function(entity, other_entity)[0],
                    domain_function(entity, other_entity)[1],
                    f'domain_update_{entity}_{other_entity}'
                )
                
                # Link domain update to other entity
                model.Add(domain_update == domain_function(entity, other_entity))
    
    return domain_vars
```

**Pattern 11: Conditional Domains**

*Creates conditional domains based on boolean conditions, where different domain mappings are applied depending on condition values.*

```python
# Pattern: Conditional domains based on conditions
def conditional_domain_pattern(model, entities, conditions, domain_mappings):
    """Use conditional domains based on conditions"""
    domain_vars = {}
    
    for entity in entities:
        # Create condition variables
        condition_vars = {}
        for condition in conditions:
            condition_vars[condition] = model.NewBoolVar(f'cond_{entity}_{condition}')
        
        # Create domain variables for each condition
        domain_vars[entity] = {}
        for condition in conditions:
            domain_mapping = domain_mappings[condition]
            domain_vars[entity][condition] = model.NewIntVar(
                domain_mapping[0], domain_mapping[1], f'domain_{entity}_{condition}'
            )
        
        # Link conditions to domains
        for condition in conditions:
            model.Add(domain_vars[entity][condition] == domain_mappings[condition]).OnlyEnforceIf(
                condition_vars[condition]
            )
    
    return domain_vars
```

### **Specialized Domains**

**Pattern 12: Resource Domains**

*Implements resource domains for resource allocation using boolean variables to represent task-resource assignments with compatibility constraints.*

```python
# Pattern: Resource domains for resource allocation
def resource_domain_pattern(model, tasks, resources):
    """Use resource domains for resource allocation"""
    resource_assignments = {}
    
    for task in tasks:
        for resource in resources:
            if resource.can_handle(task):
                resource_assignments[(task, resource)] = model.NewBoolVar(
                    f'assign_{task}_to_{resource}'
                )
    
    # Each task assigned to exactly one compatible resource
    for task in tasks:
        compatible_resources = [
            resource_assignments[(task, resource)]
            for resource in resources
            if (task, resource) in resource_assignments
        ]
        model.Add(sum(compatible_resources) == 1)
    
    return resource_assignments
```

**Pattern 13: Capacity Domains**

*Creates capacity domains for resource constraints using integer variables bounded by capacity limits, enabling resource capacity management.*

```python
# Pattern: Capacity domains for resource constraints
def capacity_domain_pattern(model, resources, capacity_limits):
    """Use capacity domains for resource constraints"""
    capacity_vars = {}
    
    for resource in resources:
        capacity_vars[resource] = model.NewIntVar(
            0, capacity_limits[resource], f'capacity_{resource}'
        )
    
    # Capacity constraints
    for resource in resources:
        model.Add(capacity_vars[resource] <= capacity_limits[resource])
    
    return capacity_vars
```

## Domain Transformation Patterns

### **Domain Mapping**

**Pattern 14: Value Mapping**

*Implements value mapping patterns to transform domain values using mapping functions, enabling domain representation changes while preserving semantics.*

```python
# Pattern: Map domain values to different representations
def value_mapping_pattern(model, variables, mapping_function):
    """Map domain values to different representations"""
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

**Pattern 15: Domain Compression**

*Creates domain compression patterns to reduce domain size using compression functions, improving efficiency for large domain spaces.*

```python
# Pattern: Compress domains to reduce size
def domain_compression_pattern(model, variables, compression_function):
    """Compress domains to reduce size"""
    compressed_vars = {}
    
    for var_name, var in variables.items():
        # Create compressed variable
        compressed_vars[var_name] = model.NewIntVar(
            compression_function.domain_min,
            compression_function.domain_max,
            f'compressed_{var_name}'
        )
        
        # Add compression constraint
        model.Add(compressed_vars[var_name] == compression_function(var))
    
    return compressed_vars
```

### **Domain Decomposition**

**Pattern 16: Domain Splitting**

*Implements domain splitting patterns to decompose domains into subdomains using splitting functions, enabling domain decomposition strategies.*

```python
# Pattern: Split domains into subdomains
def domain_splitting_pattern(model, variables, splitting_function):
    """Split domains into subdomains"""
    split_vars = {}
    
    for var_name, var in variables.items():
        # Create split variables
        split_vars[var_name] = {}
        for subdomain in splitting_function(var):
            split_vars[var_name][subdomain] = model.NewIntVar(
                subdomain[0], subdomain[1], f'split_{var_name}_{subdomain}'
            )
        
        # Link split variables to original
        model.Add(var == sum(split_vars[var_name].values()))
    
    return split_vars
```

**Pattern 17: Domain Union**

*Creates domain union patterns to combine domains from multiple sources using union functions, enabling domain composition strategies.*

```python
# Pattern: Union domains from multiple sources
def domain_union_pattern(model, variables, union_function):
    """Union domains from multiple sources"""
    union_vars = {}
    
    for var_name, var in variables.items():
        # Create union variable
        union_vars[var_name] = model.NewIntVar(
            union_function.domain_min,
            union_function.domain_max,
            f'union_{var_name}'
        )
        
        # Add union constraint
        model.Add(union_vars[var_name] == union_function(var))
    
    return union_vars
```

## Performance Optimization

### **Domain Efficiency Guidelines**

**Guideline 1: Domain Size**
- Prefer smaller domains when possible
- Use appropriate domain types (Bool vs Int)
- Consider domain reduction techniques

**Guideline 2: Constraint Propagation**
- Choose domains that enable good propagation
- Consider global constraint requirements
- Balance between local and global constraints

**Guideline 3: Search Efficiency**
- Domains should support good branching
- Consider variable ordering heuristics
- Enable effective value selection

### **Performance Patterns**

**Pattern 18: Lazy Domain Creation**

*Implements lazy domain creation for large problems by creating domains only when specific conditions are met, improving memory efficiency.*

```python
# Pattern: Lazy domain creation for large problems
def lazy_domain_pattern(model, entities, create_condition):
    """Create domains only when needed"""
    domain_vars = {}
    
    for entity in entities:
        if create_condition(entity):
            domain_vars[entity] = model.NewIntVar(
                entity.domain_min, entity.domain_max, f'domain_{entity}'
            )
    
    return domain_vars
```

**Pattern 19: Domain Caching**

*Creates domain caching patterns to reuse domain variables when possible, reducing memory usage and improving performance for resource-constrained problems.*

```python
# Pattern: Domain caching for memory efficiency
def domain_caching_pattern(model, domain_cache, usage_tracking):
    """Cache domains for memory efficiency"""
    active_domains = {}
    
    for usage in usage_tracking:
        # Find available domain in cache
        available_domain = find_available_domain(domain_cache)
        if available_domain:
            active_domains[usage] = available_domain
            mark_domain_in_use(available_domain)
        else:
            # Create new domain if cache is exhausted
            active_domains[usage] = model.NewIntVar(0, 1000, f'cache_domain_{len(domain_cache)}')
            domain_cache.append(active_domains[usage])
    
    return active_domains
```

## Common Pitfalls

### **Pitfall 1: Over-Domainization**

**Problem:**

*Example of using unnecessarily large domains for simple problems, wasting computational resources and reducing efficiency.*

```python
# Too large domain for simple problem
x = model.NewIntVar(0, 10000, 'x')  # Unnecessarily large domain
```

**Solution:**

*Corrected approach using appropriately sized domains that match the problem requirements without unnecessary overhead.*

```python
# Use appropriate domain size
x = model.NewIntVar(0, 100, 'x')  # Appropriate domain size
```

### **Pitfall 2: Inefficient Domain Types**

**Problem:**

*Example of using inefficient domain types where boolean variables are represented as integer variables, wasting computational resources.*

```python
# Using IntVar for boolean values
x = model.NewIntVar(0, 1, 'x')  # Inefficient
```

**Solution:**

*Corrected approach using appropriate domain types that match the variable semantics and enable efficient constraint propagation.*

```python
# Use BoolVar for boolean values
x = model.NewBoolVar('x')  # Efficient
```

### **Pitfall 3: Missing Domain Constraints**

**Problem:**

*Example of creating domains without proper constraints linking them together, leading to disconnected model components.*

```python
# Domain without proper constraints
x = model.NewIntVar(0, 10, 'x')
y = model.NewIntVar(0, 10, 'y')
# Missing: model.Add(x + y == 10)
```

**Solution:**

*Corrected approach with proper domain constraints that link variables together and ensure model coherence.*

```python
# Add proper domain constraints
x = model.NewIntVar(0, 10, 'x')
y = model.NewIntVar(0, 10, 'y')
model.Add(x + y == 10)  # Link domains
```

### **Pitfall 4: Poor Domain Naming**

**Problem:**

*Example of using unclear, non-descriptive names for domain variables, making the model difficult to understand and maintain.*

```python
# Unclear domain names
x1 = model.NewIntVar(0, 10, 'x1')
x2 = model.NewIntVar(0, 10, 'x2')
```

**Solution:**

*Corrected approach using clear, descriptive names that explain the purpose and meaning of each domain variable.*

```python
# Clear, descriptive domain names
task_start_time = model.NewIntVar(0, 100, 'task_start_time')
task_duration = model.NewIntVar(1, 10, 'task_duration')
```

## Best Practices

### **Domain Design Checklist**

1. **Minimality**: Use minimum necessary domain size
2. **Clarity**: Clear, intuitive domain values
3. **Efficiency**: Appropriate domain types and sizes
4. **Constraints**: Proper domain constraints
5. **Naming**: Descriptive, consistent naming
6. **Performance**: Consider propagation and search efficiency

### **Domain Testing**

*Test framework for validating domain design by running test cases and verifying expected outputs match actual results.*

```python
def test_domain_design(model, domains, test_cases):
    """Test domain design with various scenarios"""
    for test_case in test_cases:
        # Set up test scenario
        for domain_name, value in test_case.inputs.items():
            if domain_name in domains:
                model.Add(domains[domain_name] == value)
        
        # Solve and verify
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        if status == cp_model.OPTIMAL:
            # Verify solution
            for domain_name, expected in test_case.outputs.items():
                if domain_name in domains:
                    actual = solver.Value(domains[domain_name])
                    assert actual == expected, f"Domain {domain_name}: expected {expected}, got {actual}"
```

---

**Mastering domain modeling is essential for effective constraint programming - the right domain representation can make the difference between an efficient solution and an intractable problem!**
