# Basic Constraint Templates: Common Constraint Formulations

This document provides a comprehensive library of basic constraint templates that appear frequently in constraint programming problems. These templates serve as building blocks for more complex constraint models.

## 📋 Table of Contents

1. [Arithmetic Constraint Templates](#arithmetic-constraint-templates)
2. [Logical Constraint Templates](#logical-constraint-templates)
3. [Assignment Constraint Templates](#assignment-constraint-templates)
4. [Scheduling Constraint Templates](#scheduling-constraint-templates)
5. [Resource Constraint Templates](#resource-constraint-templates)
6. [Sequence Constraint Templates](#sequence-constraint-templates)

## Arithmetic Constraint Templates

### **Linear Constraint Templates**

**Template 1: Linear Equality**

*Implements linear equality constraints by creating weighted sums of variables that must equal a target value, commonly used for resource allocation and assignment problems.*

```python
def linear_equality_template(model, variables, coefficients, target):
    """Template for linear equality constraints: Σ(ai * xi) = target"""
    linear_sum = sum(coefficients[i] * variables[i] for i in range(len(variables)))
    model.Add(linear_sum == target)
    return linear_sum
```

**Template 2: Linear Inequality**

*Creates linear inequality constraints with configurable operators (≤, ≥, <, >), enabling capacity limits, budget constraints, and resource bounds.*

```python
def linear_inequality_template(model, variables, coefficients, target, operator='<='):
    """Template for linear inequality constraints: Σ(ai * xi) ≤ target"""
    linear_sum = sum(coefficients[i] * variables[i] for i in range(len(variables)))
    
    if operator == '<=':
        model.Add(linear_sum <= target)
    elif operator == '>=':
        model.Add(linear_sum >= target)
    elif operator == '<':
        model.Add(linear_sum < target)
    elif operator == '>':
        model.Add(linear_sum > target)
    
    return linear_sum
```

**Template 3: Linear Range**

*Implements linear range constraints that bound weighted sums between minimum and maximum values, useful for flexible resource allocation and quality control.*

```python
def linear_range_template(model, variables, coefficients, min_target, max_target):
    """Template for linear range constraints: min_target ≤ Σ(ai * xi) ≤ max_target"""
    linear_sum = sum(coefficients[i] * variables[i] for i in range(len(variables)))
    model.Add(linear_sum >= min_target)
    model.Add(linear_sum <= max_target)
    return linear_sum
```

### **Quadratic Constraint Templates**

**Template 4: Quadratic Equality**

*Creates quadratic equality constraints combining quadratic and linear terms with constants, commonly used in optimization problems with quadratic objectives.*

```python
def quadratic_equality_template(model, variables, quadratic_coeffs, linear_coeffs, constant):
    """Template for quadratic equality: Σ(ai * xi²) + Σ(bi * xi) + c = 0"""
    quadratic_sum = sum(quadratic_coeffs[i] * variables[i] * variables[i] for i in range(len(variables)))
    linear_sum = sum(linear_coeffs[i] * variables[i] for i in range(len(variables)))
    model.Add(quadratic_sum + linear_sum + constant == 0)
    return quadratic_sum + linear_sum + constant
```

**Template 5: Quadratic Inequality**

*Implements quadratic inequality constraints with configurable operators, enabling non-linear optimization and complex mathematical relationships.*

```python
def quadratic_inequality_template(model, variables, quadratic_coeffs, linear_coeffs, constant, operator='<='):
    """Template for quadratic inequality: Σ(ai * xi²) + Σ(bi * xi) + c ≤ 0"""
    quadratic_sum = sum(quadratic_coeffs[i] * variables[i] * variables[i] for i in range(len(variables)))
    linear_sum = sum(linear_coeffs[i] * variables[i] for i in range(len(variables)))
    total = quadratic_sum + linear_sum + constant
    
    if operator == '<=':
        model.Add(total <= 0)
    elif operator == '>=':
        model.Add(total >= 0)
    
    return total
```

### **Polynomial Constraint Templates**

**Template 6: Polynomial Equality**

*Creates polynomial equality constraints of specified degree, enabling complex mathematical relationships and higher-order optimization problems.*

```python
def polynomial_equality_template(model, variables, coefficients, degree, target):
    """Template for polynomial equality: Σ(ai * xi^degree) = target"""
    polynomial_sum = sum(coefficients[i] * (variables[i] ** degree) for i in range(len(variables)))
    model.Add(polynomial_sum == target)
    return polynomial_sum
```

**Template 7: Polynomial Inequality**

*Implements polynomial inequality constraints with configurable operators, supporting complex mathematical relationships and non-linear optimization.*

```python
def polynomial_inequality_template(model, variables, coefficients, degree, target, operator='<='):
    """Template for polynomial inequality: Σ(ai * xi^degree) ≤ target"""
    polynomial_sum = sum(coefficients[i] * (variables[i] ** degree) for i in range(len(variables)))
    
    if operator == '<=':
        model.Add(polynomial_sum <= target)
    elif operator == '>=':
        model.Add(polynomial_sum >= target)
    
    return polynomial_sum
```

## Logical Constraint Templates

### **Boolean Constraint Templates**

**Template 8: Boolean AND**

*Implements boolean AND logic requiring all variables to be true, commonly used for conjunction constraints and logical requirements.*

```python
def boolean_and_template(model, variables):
    """Template for boolean AND: all variables must be true"""
    model.AddBoolAnd(variables)
    return variables
```

**Template 9: Boolean OR**

*Creates boolean OR logic requiring at least one variable to be true, enabling disjunction constraints and alternative requirements.*

```python
def boolean_or_template(model, variables):
    """Template for boolean OR: at least one variable must be true"""
    model.AddBoolOr(variables)
    return variables
```

**Template 10: Boolean NOT**

*Implements boolean NOT logic requiring a variable to be false, enabling negation constraints and logical complement operations.*

```python
def boolean_not_template(model, variable):
    """Template for boolean NOT: variable must be false"""
    model.AddBoolNot(variable)
    return variable
```

**Template 11: Boolean Implication**

*Creates boolean implication logic where antecedent implies consequent, enabling conditional constraints and logical dependencies.*

```python
def boolean_implication_template(model, antecedent, consequent):
    """Template for boolean implication: antecedent → consequent"""
    model.AddBoolImplication(antecedent, consequent)
    return (antecedent, consequent)
```

**Template 12: Boolean Equivalence**

*Implements boolean equivalence logic requiring two variables to have the same value, enabling logical equivalence and bidirectional constraints.*

```python
def boolean_equivalence_template(model, variable1, variable2):
    """Template for boolean equivalence: variable1 ↔ variable2"""
    model.AddBoolEquivalence(variable1, variable2)
    return (variable1, variable2)
```

### **Reified Constraint Templates**

**Template 13: Reified Equality**

*Creates reified equality constraints using boolean indicators to represent whether two variables are equal, enabling conditional logic and constraint reification.*

```python
def reified_equality_template(model, variable1, variable2, indicator):
    """Template for reified equality: indicator ↔ (variable1 = variable2)"""
    model.Add(variable1 == variable2).OnlyEnforceIf(indicator)
    model.Add(variable1 != variable2).OnlyEnforceIf(indicator.Not())
    return indicator
```

**Template 14: Reified Inequality**

*Implements reified inequality constraints with configurable operators, using boolean indicators to represent inequality relationships.*

```python
def reified_inequality_template(model, variable1, variable2, indicator, operator='<='):
    """Template for reified inequality: indicator ↔ (variable1 ≤ variable2)"""
    if operator == '<=':
        model.Add(variable1 <= variable2).OnlyEnforceIf(indicator)
        model.Add(variable1 > variable2).OnlyEnforceIf(indicator.Not())
    elif operator == '>=':
        model.Add(variable1 >= variable2).OnlyEnforceIf(indicator)
        model.Add(variable1 < variable2).OnlyEnforceIf(indicator.Not())
    
    return indicator
```

**Template 15: Reified Domain**

*Creates reified domain constraints using boolean indicators to represent whether a variable belongs to a specific domain set.*

```python
def reified_domain_template(model, variable, domain_values, indicator):
    """Template for reified domain: indicator ↔ (variable ∈ domain_values)"""
    domain_indicators = []
    for value in domain_values:
        domain_indicator = model.NewBoolVar(f'domain_{value}')
        model.Add(variable == value).OnlyEnforceIf(domain_indicator)
        domain_indicators.append(domain_indicator)
    
    model.Add(sum(domain_indicators) >= 1).OnlyEnforceIf(indicator)
    model.Add(sum(domain_indicators) == 0).OnlyEnforceIf(indicator.Not())
    
    return indicator
```

## Assignment Constraint Templates

### **AllDifferent Constraint Templates**

**Template 16: Basic AllDifferent**

*Implements basic AllDifferent constraints ensuring all variables have distinct values, commonly used in assignment and permutation problems.*

```python
def basic_alldifferent_template(model, variables):
    """Template for basic AllDifferent constraint"""
    model.AddAllDifferent(variables)
    return variables
```

**Template 17: AllDifferent with Exceptions**

*Creates AllDifferent constraints with exceptions by filtering out specified variables, enabling partial uniqueness requirements.*

```python
def alldifferent_exceptions_template(model, variables, exceptions):
    """Template for AllDifferent with exceptions"""
    # Create filtered variables list
    filtered_variables = [var for var in variables if var not in exceptions]
    
    if filtered_variables:
        model.AddAllDifferent(filtered_variables)
    
    return filtered_variables
```

**Template 18: AllDifferent with Conditions**

*Implements conditional AllDifferent constraints using auxiliary variables to handle cases where uniqueness applies only under certain conditions.*

```python
def alldifferent_conditions_template(model, variables, conditions):
    """Template for AllDifferent with conditions"""
    # Create conditional variables
    conditional_variables = []
    for var, condition in zip(variables, conditions):
        conditional_var = model.NewIntVar(0, 1000, f'conditional_{var}')
        model.Add(conditional_var == var).OnlyEnforceIf(condition)
        model.Add(conditional_var == -1).OnlyEnforceIf(condition.Not())
        conditional_variables.append(conditional_var)
    
    # Apply AllDifferent to conditional variables
    model.AddAllDifferent(conditional_variables)
    
    return conditional_variables
```

### **Assignment Constraint Templates**

**Template 19: One-to-One Assignment**

*Creates one-to-one assignment constraints ensuring each entity is assigned to exactly one position and each position has at most one entity.*

```python
def one_to_one_assignment_template(model, entities, positions):
    """Template for one-to-one assignment"""
    assignments = {}
    
    # Create assignment variables
    for entity in entities:
        for position in positions:
            assignments[(entity, position)] = model.NewBoolVar(f'assign_{entity}_{position}')
    
    # Each entity assigned to exactly one position
    for entity in entities:
        model.Add(sum(assignments[(entity, pos)] for pos in positions) == 1)
    
    # Each position assigned to at most one entity
    for position in positions:
        model.Add(sum(assignments[(ent, position)] for ent in entities) <= 1)
    
    return assignments
```

**Template 20: Many-to-One Assignment**

*Implements many-to-one assignment with capacity constraints, allowing multiple entities to be assigned to groups while respecting capacity limits.*

```python
def many_to_one_assignment_template(model, entities, groups, capacity):
    """Template for many-to-one assignment with capacity"""
    assignments = {}
    
    # Create assignment variables
    for entity in entities:
        for group in groups:
            assignments[(entity, group)] = model.NewBoolVar(f'assign_{entity}_{group}')
    
    # Each entity assigned to exactly one group
    for entity in entities:
        model.Add(sum(assignments[(entity, group)] for group in groups) == 1)
    
    # Group capacity constraints
    for group in groups:
        model.Add(sum(assignments[(entity, group)] for entity in entities) <= capacity[group])
    
    return assignments
```

**Template 21: One-to-Many Assignment**

*Creates one-to-many assignment constraints where each entity requires multiple resources while respecting resource capacity limits.*

```python
def one_to_many_assignment_template(model, entities, resources, requirements):
    """Template for one-to-many assignment with requirements"""
    assignments = {}
    
    # Create assignment variables
    for entity in entities:
        for resource in resources:
            assignments[(entity, resource)] = model.NewBoolVar(f'assign_{entity}_{resource}')
    
    # Each entity assigned to required number of resources
    for entity in entities:
        model.Add(sum(assignments[(entity, resource)] for resource in resources) == requirements[entity])
    
    # Resource capacity constraints
    for resource in resources:
        model.Add(sum(assignments[(entity, resource)] for entity in entities) <= resource.capacity)
    
    return assignments
```

## Scheduling Constraint Templates

### **Precedence Constraint Templates**

**Template 22: Basic Precedence**

*Implements basic precedence constraints ensuring one task finishes before another starts, commonly used in project scheduling and workflow management.*

```python
def basic_precedence_template(model, task1, task2, duration1):
    """Template for basic precedence: task1 must finish before task2 starts"""
    model.Add(task1.start + duration1 <= task2.start)
    return (task1, task2)
```

**Template 23: Precedence with Gap**

*Creates precedence constraints with mandatory gaps between tasks, ensuring sufficient time buffers for setup, cleanup, or safety requirements.*

```python
def precedence_gap_template(model, task1, task2, duration1, gap):
    """Template for precedence with gap: task1 must finish gap time before task2 starts"""
    model.Add(task1.start + duration1 + gap <= task2.start)
    return (task1, task2)
```

**Template 24: Precedence with Resource**

*Implements precedence constraints that only apply when tasks share the same resource, enabling resource-specific scheduling constraints.*

```python
def precedence_resource_template(model, task1, task2, duration1, resource):
    """Template for precedence with resource: task1 must finish before task2 starts on same resource"""
    # Only apply precedence if both tasks use the same resource
    same_resource = model.NewBoolVar('same_resource')
    model.Add(same_resource == 1).OnlyEnforceIf([
        task1.resource == resource,
        task2.resource == resource
    ])
    
    model.Add(task1.start + duration1 <= task2.start).OnlyEnforceIf(same_resource)
    return (task1, task2)
```

### **Time Window Constraint Templates**

**Template 25: Basic Time Window**

*Creates basic time window constraints bounding task start times between earliest and latest allowed times, ensuring temporal feasibility.*

```python
def basic_time_window_template(model, task, earliest_start, latest_start):
    """Template for basic time window: task must start within time window"""
    model.Add(task.start >= earliest_start)
    model.Add(task.start <= latest_start)
    return task
```

**Template 26: Flexible Time Window**

*Implements flexible time window constraints with configurable flexibility margins, allowing some tolerance in temporal requirements.*

```python
def flexible_time_window_template(model, task, earliest_start, latest_start, flexibility):
    """Template for flexible time window with flexibility"""
    # Allow some flexibility in time window
    model.Add(task.start >= earliest_start - flexibility)
    model.Add(task.start <= latest_start + flexibility)
    return task
```

**Template 27: Time Window with Penalty**

*Creates time window constraints with penalty variables for violations, enabling soft constraints and optimization of temporal violations.*

```python
def time_window_penalty_template(model, task, earliest_start, latest_start, penalty):
    """Template for time window with penalty for violations"""
    # Create penalty variables
    early_penalty = model.NewBoolVar('early_penalty')
    late_penalty = model.NewBoolVar('late_penalty')
    
    # Early violation
    model.Add(task.start < earliest_start).OnlyEnforceIf(early_penalty)
    model.Add(task.start >= earliest_start).OnlyEnforceIf(early_penalty.Not())
    
    # Late violation
    model.Add(task.start > latest_start).OnlyEnforceIf(late_penalty)
    model.Add(task.start <= latest_start).OnlyEnforceIf(late_penalty.Not())
    
    # Penalty objective
    model.Add(penalty == early_penalty + late_penalty)
    
    return (task, penalty)
```

## Resource Constraint Templates

### **Capacity Constraint Templates**

**Template 28: Basic Capacity**

*Implements basic resource capacity constraints using cumulative constraints to ensure resource usage never exceeds available capacity.*

```python
def basic_capacity_template(model, tasks, resource, capacity):
    """Template for basic resource capacity constraint"""
    # Create task intervals
    intervals = []
    for task in tasks:
        interval = model.NewIntervalVar(
            task.start, task.duration, task.start + task.duration, f'interval_{task}'
        )
        intervals.append(interval)
    
    # Apply cumulative constraint
    model.AddCumulative(intervals, [task.resource_need for task in tasks], capacity)
    
    return intervals
```

**Template 29: Multi-Resource Capacity**

*Creates capacity constraints for multiple resources simultaneously, ensuring each resource type respects its individual capacity limits.*

```python
def multi_resource_capacity_template(model, tasks, resources, capacities):
    """Template for multi-resource capacity constraints"""
    for resource in resources:
        # Create task intervals for this resource
        intervals = []
        demands = []
        
        for task in tasks:
            if resource in task.resource_requirements:
                interval = model.NewIntervalVar(
                    task.start, task.duration, task.start + task.duration, f'interval_{task}_{resource}'
                )
                intervals.append(interval)
                demands.append(task.resource_requirements[resource])
        
        # Apply cumulative constraint for this resource
        if intervals:
            model.AddCumulative(intervals, demands, capacities[resource])
    
    return intervals
```

**Template 30: Dynamic Capacity**

*Implements dynamic capacity constraints where resource capacity varies over time, enabling time-dependent resource management.*

```python
def dynamic_capacity_template(model, tasks, resource, capacity_function):
    """Template for dynamic resource capacity"""
    # Create capacity variables for each time slot
    capacity_vars = {}
    for time in range(time_horizon):
        capacity_vars[time] = model.NewIntVar(0, capacity_function.max_capacity, f'capacity_{time}')
        model.Add(capacity_vars[time] == capacity_function(time))
    
    # Apply capacity constraints
    for task in tasks:
        for time in range(task.start, task.start + task.duration):
            if time < time_horizon:
                model.Add(task.resource_need <= capacity_vars[time])
    
    return capacity_vars
```

### **Resource Assignment Templates**

**Template 31: Resource Assignment**

*Creates resource assignment constraints ensuring each task is assigned to exactly one compatible resource from available options.*

```python
def resource_assignment_template(model, tasks, resources):
    """Template for resource assignment"""
    assignments = {}
    
    # Create assignment variables
    for task in tasks:
        for resource in resources:
            if resource.can_handle(task):
                assignments[(task, resource)] = model.NewBoolVar(f'assign_{task}_{resource}')
    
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

**Template 32: Resource Sharing**

*Implements resource sharing constraints with configurable rules for exclusive or required resource sharing between tasks.*

```python
def resource_sharing_template(model, tasks, resources, sharing_rules):
    """Template for resource sharing with rules"""
    assignments = {}
    
    # Create assignment variables
    for task in tasks:
        for resource in resources:
            assignments[(task, resource)] = model.NewBoolVar(f'assign_{task}_{resource}')
    
    # Apply sharing rules
    for rule in sharing_rules:
        if rule.type == 'exclusive':
            # Tasks cannot share resource
            for task1, task2 in rule.task_pairs:
                model.Add(assignments[(task1, rule.resource)] + assignments[(task2, rule.resource)] <= 1)
        elif rule.type == 'required':
            # Tasks must share resource
            for task1, task2 in rule.task_pairs:
                model.Add(assignments[(task1, rule.resource)] == assignments[(task2, rule.resource)])
    
    return assignments
```

## Sequence Constraint Templates

### **Sequence Pattern Templates**

**Template 33: Consecutive Sequence**

*Creates consecutive sequence constraints ensuring sequences of consecutive values respect minimum and maximum length requirements.*

```python
def consecutive_sequence_template(model, sequence_vars, min_length, max_length):
    """Template for consecutive sequence constraints"""
    n = len(sequence_vars)
    
    # No sequence longer than max_length
    for i in range(n - max_length):
        model.Add(sum(sequence_vars[i:i+max_length+1]) <= max_length)
    
    # If sequence starts, it must be at least min_length
    for i in range(n - min_length + 1):
        start_sequence = model.NewBoolVar(f'start_{i}')
        
        # Define sequence start condition
        if i == 0:
            model.Add(start_sequence == sequence_vars[i])
        else:
            model.Add(start_sequence == sequence_vars[i] * sequence_vars[i-1].Not())
        
        # If sequence starts, enforce minimum length
        model.Add(sum(sequence_vars[i:i+min_length]) >= min_length).OnlyEnforceIf(start_sequence)
    
    return sequence_vars
```

**Template 34: Forbidden Patterns**

*Implements forbidden subsequence pattern constraints ensuring specific patterns never appear in the sequence, commonly used in scheduling and planning.*

```python
def forbidden_patterns_template(model, sequence_vars, forbidden_patterns):
    """Template for forbidden subsequence patterns"""
    n = len(sequence_vars)
    
    for pattern in forbidden_patterns:
        pattern_length = len(pattern)
        
        for i in range(n - pattern_length + 1):
            # Create variables for pattern match
            pattern_match = []
            for j, pattern_value in enumerate(pattern):
                if pattern_value == 1:
                    pattern_match.append(sequence_vars[i + j])
                else:
                    pattern_match.append(sequence_vars[i + j].Not())
            
            # Forbid this pattern occurrence
            model.AddBoolOr([var.Not() for var in pattern_match])
    
    return sequence_vars
```

**Template 35: Required Patterns**

*Creates required subsequence pattern constraints ensuring specific patterns must appear at least once in the sequence.*

```python
def required_patterns_template(model, sequence_vars, required_patterns):
    """Template for required subsequence patterns"""
    n = len(sequence_vars)
    
    for pattern in required_patterns:
        pattern_length = len(pattern)
        
        # At least one occurrence of pattern must exist
        pattern_occurrences = []
        for i in range(n - pattern_length + 1):
            pattern_match = []
            for j, pattern_value in enumerate(pattern):
                if pattern_value == 1:
                    pattern_match.append(sequence_vars[i + j])
                else:
                    pattern_match.append(sequence_vars[i + j].Not())
            
            pattern_occurrence = model.NewBoolVar(f'pattern_{i}')
            model.AddBoolAnd(pattern_match).OnlyEnforceIf(pattern_occurrence)
            pattern_occurrences.append(pattern_occurrence)
        
        # At least one occurrence required
        model.Add(sum(pattern_occurrences) >= 1)
    
    return sequence_vars
```

### **Sequence Optimization Templates**

**Template 36: Sequence Cost**

*Implements sequence cost optimization by calculating position-specific costs and summing them for total sequence cost minimization.*

```python
def sequence_cost_template(model, sequence_vars, cost_function):
    """Template for sequence cost optimization"""
    total_cost = model.NewIntVar(0, cost_function.max_cost, 'total_cost')
    
    # Calculate cost for each position
    position_costs = []
    for i, var in enumerate(sequence_vars):
        position_cost = model.NewIntVar(0, cost_function.max_cost, f'cost_{i}')
        model.Add(position_cost == cost_function(var, i))
        position_costs.append(position_cost)
    
    # Total cost is sum of position costs
    model.Add(total_cost == sum(position_costs))
    
    return total_cost
```

**Template 37: Sequence Balance**

*Creates sequence balance optimization by minimizing deviation from target balance values across sequence positions.*

```python
def sequence_balance_template(model, sequence_vars, balance_target):
    """Template for sequence balance optimization"""
    # Calculate balance for each position
    position_balances = []
    for i, var in enumerate(sequence_vars):
        position_balance = model.NewIntVar(-balance_target, balance_target, f'balance_{i}')
        model.Add(position_balance == var - balance_target)
        position_balances.append(position_balance)
    
    # Total balance deviation
    total_deviation = model.NewIntVar(0, balance_target * len(sequence_vars), 'total_deviation')
    model.Add(total_deviation == sum(abs(balance) for balance in position_balances))
    
    return total_deviation
```

## Template Usage Guidelines

### **Template Selection Process**

1. **Identify Constraint Type**: What type of constraint is needed?
2. **Match to Template**: Which template best fits the requirement?
3. **Adapt Template**: Customize template for specific needs
4. **Validate Implementation**: Test template on small instances
5. **Optimize for Scale**: Adjust template for performance requirements

### **Template Combination Strategies**

- **Layered Templates**: Apply templates at different abstraction levels
- **Composed Templates**: Combine multiple templates for complex relationships
- **Hierarchical Templates**: Use templates at different decision levels
- **Temporal Templates**: Apply templates across time dimensions

### **Performance Considerations**

- **Template Complexity**: Simpler templates often perform better
- **Constraint Propagation**: Some templates enable better propagation
- **Search Compatibility**: Templates should align with search strategies
- **Scaling Behavior**: Consider how templates perform as problems grow

---

**Mastering these constraint templates provides the foundation for building complex constraint programming models efficiently and effectively!**
