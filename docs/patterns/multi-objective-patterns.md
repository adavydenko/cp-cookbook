# Multi-Objective Patterns in Constraint Programming

Strategies for handling multiple competing objectives in constraint programming problems, balancing trade-offs and finding Pareto-optimal solutions.

## 🎯 Multi-Objective Approaches

### **1. Weighted Sum Method**

This approach combines multiple objectives into a single objective function by applying weights to each objective. The weights reflect the relative importance of each objective, allowing the solver to find solutions that balance competing goals according to the specified priorities.

```python
def weighted_sum_objective(model, objectives, weights):
    """Combine multiple objectives using weighted sum"""
    
    # Create weighted objective
    weighted_obj = 0
    for obj, weight in zip(objectives, weights):
        weighted_obj += weight * obj
    
    # Set as single objective
    model.Maximize(weighted_obj)
    
    return model
```

### **2. Lexicographic Optimization**

This method optimizes objectives in strict priority order, treating each objective as more important than all subsequent ones. The first objective is optimized to its maximum, then the second objective is optimized while maintaining the first objective's value, and so on.

```python
def lexicographic_optimization(model, objectives, priorities):
    """Optimize objectives in priority order"""
    
    # Sort objectives by priority
    sorted_objectives = sorted(zip(objectives, priorities), key=lambda x: x[1])
    
    # Optimize each objective in sequence
    for i, (obj, priority) in enumerate(sorted_objectives):
        if i == 0:
            # First objective - maximize directly
            model.Maximize(obj)
        else:
            # Subsequent objectives - add as constraints
            model.Add(obj >= previous_best_value)
            model.Maximize(obj)
        
        previous_best_value = obj
    
    return model
```

### **3. Epsilon-Constraint Method**

This technique converts secondary objectives into constraints with epsilon bounds, allowing one primary objective to be optimized while ensuring other objectives meet minimum threshold values. It's useful when one objective is clearly more important than others.

```python
def epsilon_constraint_method(model, primary_obj, secondary_objs, epsilon_values):
    """Convert secondary objectives to constraints with epsilon bounds"""
    
    # Set primary objective
    model.Maximize(primary_obj)
    
    # Add secondary objectives as constraints
    for obj, epsilon in zip(secondary_objs, epsilon_values):
        model.Add(obj >= epsilon)
    
    return model
```

## 📊 Pareto Optimization

### **1. Pareto Front Generation**

This algorithm generates multiple Pareto-optimal solutions by iteratively solving the model and adding constraints to exclude previously found solutions. Each new solution must improve at least one objective compared to all previous solutions.

```python
def generate_pareto_front(model, objectives, max_solutions=100):
    """Generate Pareto-optimal solutions"""
    
    pareto_solutions = []
    solver = cp_model.CpSolver()
    
    # Generate multiple solutions
    for i in range(max_solutions):
        # Add constraints to exclude previous solutions
        for prev_sol in pareto_solutions:
            # Add constraint: at least one objective must be better
            better_constraints = []
            for j, obj in enumerate(objectives):
                better_constraints.append(obj > prev_sol[j])
            model.AddBoolOr(better_constraints)
        
        # Solve current model
        status = solver.Solve(model)
        if status == cp_model.OPTIMAL:
            solution = [solver.Value(obj) for obj in objectives]
            pareto_solutions.append(solution)
        else:
            break
    
    return pareto_solutions
```

### **2. Pareto Dominance**

This function determines if one solution dominates another by checking if it is at least as good in all objectives and strictly better in at least one. Dominated solutions are not Pareto-optimal and can be eliminated from consideration.

```python
def is_pareto_dominant(sol1, sol2, maximize=True):
    """Check if solution 1 dominates solution 2"""
    
    if maximize:
        # For maximization: sol1 dominates if all objectives >= and at least one >
        return all(sol1[i] >= sol2[i] for i in range(len(sol1))) and \
               any(sol1[i] > sol2[i] for i in range(len(sol1)))
    else:
        # For minimization: sol1 dominates if all objectives <= and at least one <
        return all(sol1[i] <= sol2[i] for i in range(len(sol1))) and \
               any(sol1[i] < sol2[i] for i in range(len(sol1)))
```

### **3. Pareto Filtering**

This algorithm filters a set of solutions to keep only Pareto-optimal ones by removing any solution that is dominated by another solution in the set. The result is a clean set of non-dominated solutions representing the Pareto front.

```python
def filter_pareto_optimal(solutions, maximize=True):
    """Filter solutions to keep only Pareto-optimal ones"""
    
    pareto_optimal = []
    
    for sol in solutions:
        is_dominated = False
        
        # Check if current solution is dominated
        for other_sol in solutions:
            if other_sol != sol and is_pareto_dominant(other_sol, sol, maximize):
                is_dominated = True
                break
        
        if not is_dominated:
            pareto_optimal.append(sol)
    
    return pareto_optimal
```

## 🔄 Dynamic Multi-Objective

### **1. Adaptive Weight Adjustment**

This dynamic approach adjusts objective weights during the search process based on performance history. Weights are increased for poorly performing objectives and decreased for well-performing ones, allowing the search to adapt to the problem structure.

```python
def adaptive_weight_adjustment(model, objectives, initial_weights, learning_rate=0.1):
    """Dynamically adjust weights based on search progress"""
    
    current_weights = initial_weights.copy()
    
    def update_weights(progress_history):
        """Update weights based on search progress"""
        for i, obj in enumerate(objectives):
            # Adjust weight based on objective performance
            if progress_history[i] < 0.5:  # Poor performance
                current_weights[i] *= (1 + learning_rate)
            elif progress_history[i] > 0.8:  # Good performance
                current_weights[i] *= (1 - learning_rate)
        
        # Normalize weights
        total_weight = sum(current_weights)
        current_weights = [w / total_weight for w in current_weights]
        
        return current_weights
    
    return update_weights
```

### **2. Objective Switching**

This technique alternates between different objectives during the search process at regular intervals. By switching focus between objectives, the search can explore different regions of the solution space and avoid getting stuck in local optima.

```python
def objective_switching(model, objectives, switch_interval=1000):
    """Switch between objectives during search"""
    
    current_objective_index = 0
    
    def switch_objective(backtrack_count):
        """Switch objective based on search progress"""
        if backtrack_count % switch_interval == 0:
            current_objective_index = (current_objective_index + 1) % len(objectives)
            model.Maximize(objectives[current_objective_index])
        
        return current_objective_index
    
    return switch_objective
```

### **3. Hierarchical Objectives**

This approach organizes objectives into priority levels, treating critical objectives as hard constraints, important objectives as soft constraints, and nice-to-have objectives as optimization targets. This creates a structured approach to handling multiple competing goals.

```python
def hierarchical_objectives(model, objective_levels):
    """Handle objectives at different hierarchy levels"""
    
    # Level 1: Critical objectives (hard constraints)
    for obj in objective_levels[0]:
        model.Add(obj >= obj.min_acceptable_value)
    
    # Level 2: Important objectives (soft constraints)
    for obj in objective_levels[1]:
        model.Add(obj >= obj.target_value)
    
    # Level 3: Nice-to-have objectives (optimization)
    if objective_levels[2]:
        model.Maximize(objective_levels[2][0])
    
    return model
```

## 🎨 Objective Combination Patterns

### **1. Linear Combination**

This simple pattern creates a weighted linear combination of multiple objectives into a single objective function. It's the most straightforward approach but requires careful weight selection to ensure balanced optimization across all objectives.

```python
def linear_combination_pattern(model, objectives, weights):
    """Linear combination of objectives"""
    
    # Create linear combination
    combined_obj = sum(w * obj for obj, w in zip(objectives, weights))
    model.Maximize(combined_obj)
    
    return model
```

### **2. Non-Linear Combination**

This pattern uses non-linear methods to combine objectives, such as product (geometric mean), min (worst-case optimization), or max (best-case optimization). These approaches can capture different optimization philosophies and objective relationships.

```python
def non_linear_combination_pattern(model, objectives, combination_type='product'):
    """Non-linear combination of objectives"""
    
    if combination_type == 'product':
        # Product of objectives (geometric mean)
        combined_obj = 1
        for obj in objectives:
            combined_obj *= obj
        model.Maximize(combined_obj)
    
    elif combination_type == 'min':
        # Minimize the worst objective
        worst_obj = model.NewIntVar(0, 1000, 'worst_obj')
        for obj in objectives:
            model.Add(worst_obj >= obj)
        model.Minimize(worst_obj)
    
    elif combination_type == 'max':
        # Maximize the best objective
        best_obj = model.NewIntVar(0, 1000, 'best_obj')
        for obj in objectives:
            model.Add(best_obj <= obj)
        model.Maximize(best_obj)
    
    return model
```

### **3. Conditional Objectives**

This pattern applies objectives conditionally based on certain conditions being met. It allows for context-dependent optimization where different objectives become active depending on the current state or solution characteristics.

```python
def conditional_objectives_pattern(model, objectives, conditions):
    """Apply objectives conditionally"""
    
    for obj, condition in zip(objectives, conditions):
        # Create conditional objective
        conditional_obj = model.NewIntVar(0, 1000, f'conditional_obj_{obj}')
        
        # Apply objective only if condition is true
        model.Add(conditional_obj == obj).OnlyEnforceIf(condition)
        model.Add(conditional_obj == 0).OnlyEnforceIf(condition.Not())
        
        # Add to model
        model.Add(conditional_obj >= 0)
    
    return model
```

## 🔧 Constraint Handling

### **1. Soft Constraints**

This pattern converts hard constraints into soft constraints by introducing penalty variables. When a constraint is violated, a penalty is incurred, but the solution remains feasible. The total penalty is minimized to encourage constraint satisfaction.

```python
def soft_constraints_pattern(model, constraints, penalties):
    """Convert hard constraints to soft constraints with penalties"""
    
    # Create penalty variables
    penalty_vars = []
    for constraint, penalty in zip(constraints, penalties):
        penalty_var = model.NewIntVar(0, penalty, f'penalty_{constraint}')
        penalty_vars.append(penalty_var)
        
        # Add soft constraint
        model.Add(constraint).OnlyEnforceIf(penalty_var == 0)
        model.Add(constraint.Not()).OnlyEnforceIf(penalty_var > 0)
    
    # Minimize total penalty
    model.Minimize(sum(penalty_vars))
    
    return model
```

### **2. Priority Constraints**

This approach handles constraints with different priority levels by applying different penalty structures. Critical constraints remain hard, important constraints have high penalties, and optional constraints have low penalties, creating a hierarchical constraint system.

```python
def priority_constraints_pattern(model, constraints, priorities):
    """Handle constraints with different priorities"""
    
    # Sort constraints by priority
    sorted_constraints = sorted(zip(constraints, priorities), key=lambda x: x[1])
    
    # Add constraints in priority order
    for constraint, priority in sorted_constraints:
        if priority == 'critical':
            # Hard constraint
            model.Add(constraint)
        elif priority == 'important':
            # Soft constraint with high penalty
            penalty_var = model.NewIntVar(0, 100, f'penalty_{constraint}')
            model.Add(constraint).OnlyEnforceIf(penalty_var == 0)
            model.Add(constraint.Not()).OnlyEnforceIf(penalty_var > 0)
        elif priority == 'optional':
            # Soft constraint with low penalty
            penalty_var = model.NewIntVar(0, 10, f'penalty_{constraint}')
            model.Add(constraint).OnlyEnforceIf(penalty_var == 0)
            model.Add(constraint.Not()).OnlyEnforceIf(penalty_var > 0)
    
    return model
```

### **3. Dynamic Constraint Adjustment**

This technique dynamically adjusts constraint tightness based on search progress. Constraints are tightened when search is struggling and relaxed when search is progressing well, allowing the model to adapt to the current search state.

```python
def dynamic_constraint_adjustment(model, constraints, adjustment_rules):
    """Dynamically adjust constraints based on search progress"""
    
    def adjust_constraints(search_progress):
        """Adjust constraints based on search progress"""
        for constraint, rules in zip(constraints, adjustment_rules):
            if search_progress < rules['tighten_threshold']:
                # Tighten constraint
                model.Add(constraint)
            elif search_progress > rules['relax_threshold']:
                # Relax constraint
                model.Add(constraint.Not())
    
    return adjust_constraints
```

## 📈 Performance Optimization

### **1. Objective Scaling**

This function scales objectives to similar numerical ranges to prevent one objective from dominating others due to scale differences. Proper scaling ensures that all objectives contribute meaningfully to the combined objective function.

```python
def scale_objectives(objectives, target_ranges):
    """Scale objectives to similar ranges"""
    
    scaled_objectives = []
    for obj, target_range in zip(objectives, target_ranges):
        # Scale to target range
        scaled_obj = (obj - obj.min_value) / (obj.max_value - obj.min_value) * target_range
        scaled_objectives.append(scaled_obj)
    
    return scaled_objectives
```

### **2. Objective Normalization**

This function normalizes objectives using statistical methods like min-max scaling or z-score normalization. Normalization ensures fair comparison between objectives with different scales and distributions, improving the quality of multi-objective optimization.

```python
def normalize_objectives(objectives, normalization_method='min_max'):
    """Normalize objectives for fair comparison"""
    
    if normalization_method == 'min_max':
        # Min-max normalization
        normalized = []
        for obj in objectives:
            normalized_obj = (obj - obj.min_value) / (obj.max_value - obj.min_value)
            normalized.append(normalized_obj)
    
    elif normalization_method == 'z_score':
        # Z-score normalization
        normalized = []
        for obj in objectives:
            mean_val = obj.mean_value
            std_val = obj.std_value
            normalized_obj = (obj - mean_val) / std_val
            normalized.append(normalized_obj)
    
    return normalized
```

### **3. Objective Clustering**

This algorithm groups similar objectives together to reduce the complexity of multi-objective optimization. By clustering related objectives, the problem becomes more manageable while preserving the essential trade-offs between different objective groups.

```python
def cluster_objectives(objectives, num_clusters=3):
    """Cluster similar objectives together"""
    
    # Group objectives by similarity
    clusters = []
    for obj in objectives:
        # Find most similar cluster
        best_cluster = None
        best_similarity = 0
        
        for cluster in clusters:
            similarity = calculate_similarity(obj, cluster['representative'])
            if similarity > best_similarity:
                best_similarity = similarity
                best_cluster = cluster
        
        if best_similarity > 0.7:  # Similarity threshold
            best_cluster['objectives'].append(obj)
        else:
            # Create new cluster
            clusters.append({
                'representative': obj,
                'objectives': [obj]
            })
    
    return clusters
```

## 🎓 Best Practices

### **1. Objective Selection**
- **Identify Core Objectives**: Focus on 2-4 most important objectives
- **Avoid Redundancy**: Remove highly correlated objectives
- **Consider Trade-offs**: Understand objective relationships
- **Validate Importance**: Ensure all objectives are necessary

### **2. Weight Determination**
- **Expert Knowledge**: Use domain expertise for initial weights
- **Sensitivity Analysis**: Test different weight combinations
- **Interactive Methods**: Allow user adjustment of weights
- **Learning Approaches**: Adapt weights based on feedback

### **3. Solution Quality**
- **Pareto Analysis**: Generate and analyze Pareto front
- **Solution Diversity**: Ensure diverse solution set
- **Quality Metrics**: Use appropriate quality measures
- **User Preferences**: Incorporate user preferences

### **4. Common Pitfalls**
- **Too Many Objectives**: Avoid overwhelming number of objectives
- **Poor Weight Selection**: Inappropriate weights can mislead
- **Ignoring Trade-offs**: Not understanding objective relationships
- **Inadequate Analysis**: Insufficient Pareto front analysis

---

**Mastering multi-objective patterns is essential for real-world constraint programming problems where multiple goals must be balanced - these techniques enable finding solutions that satisfy complex, competing requirements!**
