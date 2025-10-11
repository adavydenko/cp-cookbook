# Common Patterns in Constraint Programming

This section documents proven patterns and templates that appear repeatedly in constraint programming problems. Understanding these patterns helps you recognize problem structures and apply appropriate modeling techniques.

## 📚 Pattern Categories

### **1. Variable Patterns**
- [Variable Design Patterns](variable-patterns.md) - How to choose and structure variables
- [Domain Modeling](domain-modeling.md) - Effective domain representation strategies
- [Auxiliary Variables](auxiliary-variables.md) - When and how to add helper variables

### **2. Constraint Patterns**
- [Basic Constraint Templates](basic-constraint-templates.md) - Common constraint formulations
- [Global Constraint Usage](global-constraint-usage.md) - When to use specific global constraints
- [Constraint Combinations](constraint-combinations.md) - Effective constraint composition

### **3. Search Patterns**
- [Variable Ordering Strategies](variable-ordering.md) - Choosing which variables to assign first
- [Value Selection Heuristics](value-selection.md) - Choosing which values to try
- [Restart and Learning](restart-learning.md) - Advanced search techniques

### **4. Optimization Patterns**
- [Objective Function Design](objective-design.md) - Crafting effective objective functions
- [Multi-Objective Handling](multi-objective-patterns.md) - Balancing competing goals
- [Approximation Strategies](approximation-patterns.md) - Trading optimality for speed

## 🎯 Pattern Recognition Guide

### **Problem Type Patterns**

| Problem Type | Key Characteristics | Common Patterns |
|-------------|-------------------|-----------------|
| **Scheduling** | Tasks, resources, time | Cumulative, NoOverlap, Precedence |
| **Assignment** | Entities, relationships, matching | AllDifferent, Circuit, Table |
| **Configuration** | Components, compatibility, rules | Table, Logic combinations, Reification |
| **Routing** | Nodes, paths, optimization | Circuit, Element, Cost minimization |
| **Packing** | Items, containers, constraints | Cumulative, Bin packing, Knapsack |
| **Planning** | Actions, states, goals | Precedence, State transitions, Temporal |

### **Constraint Pattern Library**

#### **Selection Patterns**

*These patterns handle selection problems where you need to choose specific items from available options. The first pattern ensures exactly k items are selected from n options, the second limits selections to at most one per group, and the third implements mutually exclusive selections across different groups.*

```python
# Pattern: Choose exactly k items from n options
def choose_k_from_n(model, items, k):
    """Select exactly k items from list of boolean variables"""
    model.Add(sum(items) == k)
    return items

# Pattern: At most one selection per group
def at_most_one_per_group(model, groups):
    """Ensure at most one item selected per group"""
    for group in groups:
        model.Add(sum(group) <= 1)

# Pattern: Mutually exclusive selections
def mutually_exclusive(model, option_groups):
    """Ensure selections are mutually exclusive across groups"""
    all_selections = []
    for group in option_groups:
        group_selection = model.NewBoolVar(f'group_{id(group)}_selected')
        model.AddImplication(group_selection, sum(group) >= 1)
        all_selections.append(group_selection)
    
    model.Add(sum(all_selections) <= 1)
```

#### **Sequence Patterns**

*These patterns manage sequential constraints in ordered data. The first pattern enforces minimum and maximum consecutive sequence lengths, while the second prevents specific forbidden subsequences from appearing in the sequence.*

```python
# Pattern: Consecutive sequence constraints
def consecutive_sequence(model, sequence_vars, min_length, max_length):
    """Enforce min/max consecutive sequence lengths"""
    n = len(sequence_vars)
    
    # No sequence longer than max_length
    for i in range(n - max_length):
        model.Add(sum(sequence_vars[i:i+max_length+1]) <= max_length)
    
    # If sequence starts, it must be at least min_length
    for i in range(n - min_length + 1):
        # If position i starts a sequence
        start_sequence = model.NewBoolVar(f'start_{i}')
        
        # Define sequence start condition
        if i == 0:
            model.Add(start_sequence == sequence_vars[i])
        else:
            # Starts if current is 1 and previous is 0
            model.AddBoolAnd([sequence_vars[i], sequence_vars[i-1].Not()]).OnlyEnforceIf(start_sequence)
        
        # If sequence starts, enforce minimum length
        model.AddImplication(start_sequence, 
                           sum(sequence_vars[i:i+min_length]) >= min_length)

# Pattern: Forbidden subsequences
def forbidden_patterns(model, sequence_vars, forbidden_patterns):
    """Prevent specific subsequences from occurring"""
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
```

#### **Resource Patterns**

*These patterns handle resource allocation and management problems. The first pattern models resources with sequence-dependent setup times between tasks, while the second implements a shared resource pool where tasks can be assigned to any compatible resource from the pool.*

```python
# Pattern: Resource capacity constraints with setup times
def resource_with_setup(model, tasks, resource_capacity, setup_times):
    """Model resource with sequence-dependent setup times"""
    
    # Task assignment and ordering
    task_vars = {}
    for task in tasks:
        task_vars[task.id] = {
            'start': model.NewIntVar(0, 1000, f'start_{task.id}'),
            'assigned': model.NewBoolVar(f'assigned_{task.id}'),
            'position': model.NewIntVar(0, len(tasks)-1, f'pos_{task.id}')
        }
    
    # Resource capacity (without setup times first)
    assigned_tasks = [task_vars[t.id]['assigned'] for t in tasks]
    task_intervals = []
    
    for task in tasks:
        interval = model.NewOptionalIntervalVar(
            task_vars[task.id]['start'],
            task.duration,
            task_vars[task.id]['start'] + task.duration,
            task_vars[task.id]['assigned'],
            f'interval_{task.id}'
        )
        task_intervals.append(interval)
    
    model.AddCumulative(task_intervals, [task.resource_need for task in tasks], resource_capacity)
    
    # Setup time constraints
    for i, task1 in enumerate(tasks):
        for j, task2 in enumerate(tasks):
            if i != j:
                # If task1 immediately precedes task2
                precedes = model.NewBoolVar(f'precedes_{task1.id}_{task2.id}')
                
                # Precedence conditions
                model.Add(task_vars[task2.id]['position'] == task_vars[task1.id]['position'] + 1).OnlyEnforceIf(precedes)
                model.AddImplication(precedes, task_vars[task1.id]['assigned'])
                model.AddImplication(precedes, task_vars[task2.id]['assigned'])
                
                # Setup time constraint
                setup_time = setup_times.get((task1.id, task2.id), 0)
                model.Add(task_vars[task2.id]['start'] >= 
                         task_vars[task1.id]['start'] + task1.duration + setup_time).OnlyEnforceIf(precedes)

# Pattern: Shared resource pool
def shared_resource_pool(model, tasks, resources, requirements):
    """Model tasks sharing from a pool of resources"""
    
    # Assignment variables: task -> resource
    assignments = {}
    for task in tasks:
        for resource in resources:
            if resource.can_handle(task):
                assignments[(task.id, resource.id)] = model.NewBoolVar(
                    f'assign_{task.id}_to_{resource.id}'
                )
    
    # Each task assigned to exactly one compatible resource
    for task in tasks:
        compatible_assignments = [
            assignments[(task.id, resource.id)]
            for resource in resources
            if (task.id, resource.id) in assignments
        ]
        model.Add(sum(compatible_assignments) == 1)
    
    # Resource capacity constraints
    for resource in resources:
        resource_tasks = [
            assignments[(task.id, resource.id)]
            for task in tasks
            if (task.id, resource.id) in assignments
        ]
        
        # Capacity constraint
        total_demand = sum(
            requirements[task.id] * assignments[(task.id, resource.id)]
            for task in tasks
            if (task.id, resource.id) in assignments
        )
        model.Add(total_demand <= resource.capacity)
```

#### **Logic Patterns**

*These patterns implement complex logical relationships in constraint models. The first pattern handles if-then-else logic with conditional constraint activation, the second creates implication chains, and the third manages complex logical combinations using intermediate variables.*

```python
# Pattern: If-then-else logic
def if_then_else_constraint(model, condition, then_constraint, else_constraint):
    """Model if-then-else logic in constraints"""
    condition_var = model.NewBoolVar('condition')
    
    # Link condition to boolean expression
    model.Add(condition).OnlyEnforceIf(condition_var)
    model.Add(condition.Not()).OnlyEnforceIf(condition_var.Not())
    
    # Enforce then/else constraints
    model.Add(then_constraint).OnlyEnforceIf(condition_var)
    model.Add(else_constraint).OnlyEnforceIf(condition_var.Not())

# Pattern: Implication chains
def implication_chain(model, conditions, consequences):
    """Model A implies B implies C ... chains"""
    for i in range(len(conditions) - 1):
        model.AddImplication(conditions[i], conditions[i + 1])
    
    # Link conditions to consequences
    for condition, consequence in zip(conditions, consequences):
        model.AddImplication(condition, consequence)

# Pattern: Complex logical combinations
def logical_combination(model, variables, logic_expr):
    """Handle complex logical expressions"""
    # Example: (A OR B) AND (C OR D) AND NOT E
    
    # Create intermediate variables for subexpressions
    a_or_b = model.NewBoolVar('a_or_b')
    c_or_d = model.NewBoolVar('c_or_d')
    
    model.AddBoolOr([variables['A'], variables['B']]).OnlyEnforceIf(a_or_b)
    model.AddBoolOr([variables['C'], variables['D']]).OnlyEnforceIf(c_or_d)
    
    # Final combination
    model.AddBoolAnd([a_or_b, c_or_d, variables['E'].Not()])
```

## 🔧 Pattern Implementation Guide

### **Pattern Selection Process**
1. **Identify Problem Structure**: What type of relationships exist?
2. **Match to Pattern Categories**: Which patterns apply?
3. **Adapt Pattern Template**: Customize for specific requirements
4. **Validate Implementation**: Test on small instances
5. **Optimize for Scale**: Adjust for performance requirements

### **Pattern Combination Strategies**
- **Layered Patterns**: Apply patterns at different abstraction levels
- **Composed Patterns**: Combine multiple patterns for complex relationships
- **Hierarchical Patterns**: Use patterns at different decision levels
- **Temporal Patterns**: Apply patterns across time dimensions

### **Performance Considerations**
- **Pattern Complexity**: Simpler patterns often perform better
- **Constraint Propagation**: Some patterns enable better propagation
- **Search Compatibility**: Patterns should align with search strategies
- **Scaling Behavior**: Consider how patterns perform as problems grow

## 🎓 Learning Approach

### **Pattern Mastery Path**
1. **Study Individual Patterns**: Understand each pattern in isolation
2. **Practice Recognition**: Identify patterns in existing problems
3. **Apply Systematically**: Use patterns to solve new problems
4. **Adapt and Extend**: Modify patterns for specific needs
5. **Create New Patterns**: Develop patterns for recurring situations

### **Common Pattern Mistakes**
- **Over-Patterning**: Using complex patterns when simple ones suffice
- **Pattern Mismatch**: Applying patterns that don't fit the problem structure
- **Rigid Application**: Not adapting patterns to specific requirements
- **Performance Ignorance**: Ignoring computational implications of pattern choices

---

**Mastering these patterns will dramatically improve your constraint programming efficiency and solution quality - they represent the accumulated wisdom of the CP community!**
