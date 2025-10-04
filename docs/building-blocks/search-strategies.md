# Search Strategies in Constraint Programming

Search strategies determine how constraint programming solvers explore the solution space. These strategies include variable ordering (which variables to assign first) and value selection (which values to try first), significantly impacting solving performance.

## 🔍 Variable Ordering Strategies

### **1. Static Ordering**
Static ordering strategies assign variables in a predetermined order, often based on problem structure or variable characteristics. This approach is simple and predictable, making it suitable for well-structured problems.

```python
def static_variable_ordering(model, variables, ordering_strategy):
    """Apply static variable ordering strategy"""
    
    if ordering_strategy == 'lexicographic':
        # Order variables lexicographically by name
        ordered_variables = sorted(variables, key=lambda x: x.name)
    elif ordering_strategy == 'domain_size':
        # Order by domain size (smallest first)
        ordered_variables = sorted(variables, key=lambda x: x.domain_size())
    elif ordering_strategy == 'constraint_count':
        # Order by number of constraints
        ordered_variables = sorted(variables, key=lambda x: x.constraint_count())
    else:
        ordered_variables = variables
    
    return ordered_variables
```

### **2. Dynamic Ordering**
Dynamic ordering strategies adjust variable selection based on current problem state and search progress. This approach adapts to problem characteristics and can significantly improve performance.

```python
def dynamic_variable_ordering(model, variables, ordering_heuristic):
    """Apply dynamic variable ordering based on current state"""
    
    # Track search state
    search_state = {
        'assigned_variables': set(),
        'remaining_variables': set(variables),
        'constraint_propagation_count': 0
    }
    
    # Select next variable dynamically
    while search_state['remaining_variables']:
        # Calculate heuristic scores for remaining variables
        scores = {}
        for var in search_state['remaining_variables']:
            scores[var] = calculate_heuristic_score(var, search_state, ordering_heuristic)
        
        # Select variable with best score
        next_variable = max(scores, key=lambda x: scores[x])
        
        # Update search state
        search_state['assigned_variables'].add(next_variable)
        search_state['remaining_variables'].remove(next_variable)
        
        yield next_variable
```

### **3. Constraint-Based Ordering**
Constraint-based ordering strategies prioritize variables that are most constrained or have the most impact on other variables. This approach can reduce search space by focusing on critical variables.

```python
def constraint_based_ordering(model, variables, constraint_analysis):
    """Order variables based on constraint analysis"""
    
    # Analyze constraint impact
    constraint_impact = {}
    for var in variables:
        impact_score = 0
        
        # Count constraints involving this variable
        for constraint in model.constraints:
            if var in constraint.variables:
                impact_score += constraint.impact_weight
        
        constraint_impact[var] = impact_score
        
        # Consider domain size impact
        domain_impact = 1.0 / var.domain_size() if var.domain_size() > 0 else 0
        constraint_impact[var] = impact_score + domain_impact
    
    # Order by constraint impact
    ordered_variables = sorted(variables, key=lambda x: constraint_impact[x], reverse=True)
    
    return ordered_variables
```

## 🎯 Value Selection Strategies

### **1. Lexicographic Ordering**
Lexicographic ordering tries values in their natural order (e.g., 0, 1, 2, ...). This approach is simple and predictable, often providing good performance for well-structured problems.

```python
def lexicographic_value_ordering(variable, domain):
    """Select values in lexicographic order"""
    
    # Sort domain values lexicographically
    ordered_values = sorted(domain)
    
    # Try values in order
    for value in ordered_values:
        if value in variable.domain:
            yield value
```

### **2. Domain Size Ordering**
Domain size ordering prioritizes values that leave other variables with smaller domains. This approach can reduce search space by focusing on values that are most constraining.

```python
def domain_size_value_ordering(variable, domain, model):
    """Select values based on domain size impact"""
    
    # Calculate domain size impact for each value
    value_impacts = {}
    for value in domain:
        if value in variable.domain:
            # Simulate assignment and measure domain size impact
            impact = calculate_domain_size_impact(variable, value, model)
            value_impacts[value] = impact
    
    # Order by domain size impact (smaller domains first)
    ordered_values = sorted(value_impacts, key=lambda x: value_impacts[x])
    
    # Try values in order
    for value in ordered_values:
        yield value
```

### **3. Constraint-Based Value Selection**
Constraint-based value selection prioritizes values that are most likely to lead to solutions. This approach uses constraint analysis to guide value selection.

```python
def constraint_based_value_selection(variable, domain, model, constraint_analysis):
    """Select values based on constraint analysis"""
    
    # Analyze constraint satisfaction for each value
    value_scores = {}
    for value in domain:
        if value in variable.domain:
            # Calculate constraint satisfaction score
            score = 0
            for constraint in model.constraints:
                if variable in constraint.variables:
                    satisfaction = constraint.calculate_satisfaction(variable, value)
                    score += satisfaction * constraint.weight
            
            value_scores[value] = score
    
    # Order by constraint satisfaction score
    ordered_values = sorted(value_scores, key=lambda x: value_scores[x], reverse=True)
    
    # Try values in order
    for value in ordered_values:
        yield value
```

## 🔄 Search Space Exploration

### **1. Depth-First Search**
Depth-first search explores the solution space by going deep into one branch before backtracking. This approach is memory-efficient and can find solutions quickly.

```python
def depth_first_search(model, variables, value_ordering):
    """Implement depth-first search strategy"""
    
    # Initialize search state
    search_state = {
        'current_assignment': {},
        'remaining_variables': list(variables),
        'backtrack_count': 0
    }
    
    # Search recursively
    def search_recursive(state):
        if not state['remaining_variables']:
            # All variables assigned - found solution
            return state['current_assignment']
        
        # Select next variable
        next_variable = state['remaining_variables'][0]
        state['remaining_variables'] = state['remaining_variables'][1:]
        
        # Try values for current variable
        for value in value_ordering(next_variable, next_variable.domain):
            # Check if assignment is valid
            if is_valid_assignment(next_variable, value, state['current_assignment'], model):
                # Make assignment
                state['current_assignment'][next_variable] = value
                
                # Recursive search
                result = search_recursive(state)
                if result:
                    return result
                
                # Backtrack
                del state['current_assignment'][next_variable]
                state['backtrack_count'] += 1
        
        # Restore variable for backtracking
        state['remaining_variables'] = [next_variable] + state['remaining_variables']
        return None
    
    return search_recursive(search_state)
```

### **2. Breadth-First Search**
Breadth-first search explores the solution space level by level, considering all possible assignments at each level. This approach can find optimal solutions but may require significant memory.

```python
def breadth_first_search(model, variables, value_ordering):
    """Implement breadth-first search strategy"""
    
    # Initialize search queue
    search_queue = [{'assignment': {}, 'remaining_variables': list(variables)}]
    
    while search_queue:
        current_state = search_queue.pop(0)
        
        if not current_state['remaining_variables']:
            # All variables assigned - found solution
            return current_state['assignment']
        
        # Select next variable
        next_variable = current_state['remaining_variables'][0]
        remaining_variables = current_state['remaining_variables'][1:]
        
        # Try values for current variable
        for value in value_ordering(next_variable, next_variable.domain):
            # Check if assignment is valid
            if is_valid_assignment(next_variable, value, current_state['assignment'], model):
                # Create new state
                new_assignment = current_state['assignment'].copy()
                new_assignment[next_variable] = value
                
                new_state = {
                    'assignment': new_assignment,
                    'remaining_variables': remaining_variables
                }
                
                search_queue.append(new_state)
    
    return None  # No solution found
```

### **3. Best-First Search**
Best-first search explores the solution space by prioritizing the most promising branches. This approach can find solutions efficiently by focusing on the most likely paths.

```python
def best_first_search(model, variables, value_ordering, heuristic):
    """Implement best-first search strategy"""
    
    # Initialize search priority queue
    import heapq
    search_queue = []
    heapq.heappush(search_queue, (0, {'assignment': {}, 'remaining_variables': list(variables)}))
    
    while search_queue:
        priority, current_state = heapq.heappop(search_queue)
        
        if not current_state['remaining_variables']:
            # All variables assigned - found solution
            return current_state['assignment']
        
        # Select next variable
        next_variable = current_state['remaining_variables'][0]
        remaining_variables = current_state['remaining_variables'][1:]
        
        # Try values for current variable
        for value in value_ordering(next_variable, next_variable.domain):
            # Check if assignment is valid
            if is_valid_assignment(next_variable, value, current_state['assignment'], model):
                # Create new state
                new_assignment = current_state['assignment'].copy()
                new_assignment[next_variable] = value
                
                # Calculate heuristic score
                score = heuristic(new_assignment, remaining_variables, model)
                
                new_state = {
                    'assignment': new_assignment,
                    'remaining_variables': remaining_variables
                }
                
                heapq.heappush(search_queue, (score, new_state))
    
    return None  # No solution found
```

## 📊 Search Performance Optimization

### **1. Constraint Propagation**
Constraint propagation reduces search space by eliminating values that cannot lead to solutions. This approach improves performance by focusing search on feasible regions.

```python
def constraint_propagation_optimization(model, variables, propagation_strategy):
    """Optimize search using constraint propagation"""
    
    # Apply propagation strategy
    if propagation_strategy == 'arc_consistency':
        # Apply arc consistency
        model.apply_arc_consistency()
    elif propagation_strategy == 'path_consistency':
        # Apply path consistency
        model.apply_path_consistency()
    elif propagation_strategy == 'global_consistency':
        # Apply global consistency
        model.apply_global_consistency()
    
    # Update variable domains
    for var in variables:
        var.update_domain_from_propagation()
    
    return model
```

### **2. Search Space Pruning**
Search space pruning eliminates branches that cannot lead to solutions. This approach reduces search time by avoiding futile exploration.

```python
def search_space_pruning(model, variables, pruning_strategy):
    """Prune search space using advanced techniques"""
    
    # Apply pruning strategy
    if pruning_strategy == 'symmetry_breaking':
        # Break symmetries to reduce search space
        model.add_symmetry_breaking_constraints()
    elif pruning_strategy == 'redundant_constraints':
        # Add redundant constraints for better propagation
        model.add_redundant_constraints()
    elif pruning_strategy == 'implied_constraints':
        # Add implied constraints
        model.add_implied_constraints()
    
    return model
```

### **3. Search Restart**
Search restart strategies restart search when progress stagnates. This approach can escape local optima and improve overall performance.

```python
def search_restart_strategy(model, variables, restart_config):
    """Implement search restart strategy"""
    
    # Initialize restart parameters
    restart_count = 0
    max_restarts = restart_config['max_restarts']
    restart_interval = restart_config['restart_interval']
    
    # Search with restarts
    while restart_count < max_restarts:
        # Search for specified interval
        result = search_with_timeout(model, variables, restart_interval)
        
        if result:
            return result
        
        # Restart search
        restart_count += 1
        model.restart_search()
    
    return None  # No solution found
```

## 🎓 Best Practices

### **1. Strategy Selection**
- **Static Ordering**: Best for well-structured problems with clear variable hierarchy
- **Dynamic Ordering**: Effective for complex problems with varying characteristics
- **Constraint-Based**: Optimal for problems with strong constraint structure

### **2. Performance Considerations**
- **Variable Ordering**: Choose variables that most constrain the problem
- **Value Selection**: Prioritize values that lead to feasible solutions
- **Search Strategy**: Balance between exploration and exploitation

### **3. Common Pitfalls**
- **Poor Variable Ordering**: Choosing variables that don't constrain the problem
- **Inefficient Value Selection**: Trying values that are unlikely to lead to solutions
- **Inadequate Propagation**: Not using constraint propagation effectively
- **Excessive Backtracking**: Not pruning search space effectively

---

**Search strategies are crucial for efficient constraint programming - they determine how solvers explore the solution space and can significantly impact solving performance!**
