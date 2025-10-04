# Restart and Learning in Constraint Programming

Advanced search techniques that improve solver performance through intelligent restart strategies and learning from search history.

## 🔄 Restart Strategies

### **1. Fixed Restart**

This implements a simple restart strategy that restarts the search after a fixed number of backtracks. It's predictable and works well for problems with consistent search patterns. The solver uses portfolio search with multiple workers for parallel exploration.

```python
def fixed_restart_solver(model, restart_frequency=1000):
    """Restart search after fixed number of backtracks"""
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 300
    solver.parameters.search_branching = cp_model.PORTFOLIO_SEARCH
    solver.parameters.num_search_workers = 4
    
    # Fixed restart every N backtracks
    solver.parameters.restart_log_size = restart_frequency
    solver.parameters.restart_strategy = cp_model.FIXED_RESTART
    
    return solver
```

### **2. Luby Restart**

Luby restart uses a proven sequence that balances exploration and exploitation. It's particularly effective for general-purpose constraint solving as it adapts to different problem structures without manual tuning.

```python
def luby_restart_solver(model, base_restart=100):
    """Luby sequence restart strategy"""
    solver = cp_model.CpSolver()
    solver.parameters.restart_strategy = cp_model.LUBY_RESTART
    solver.parameters.restart_log_size = base_restart
    
    return solver
```

### **3. Geometric Restart**

Geometric restart increases restart intervals exponentially, allowing deeper exploration as search progresses. This works well for optimization problems where early restarts help escape local optima while later restarts allow thorough exploration.

```python
def geometric_restart_solver(model, base_restart=100, multiplier=1.5):
    """Geometric progression restart strategy"""
    solver = cp_model.CpSolver()
    solver.parameters.restart_strategy = cp_model.GEOMETRIC_RESTART
    solver.parameters.restart_log_size = base_restart
    solver.parameters.restart_growth_factor = multiplier
    
    return solver
```

### **4. Adaptive Restart**

Adaptive restart learns from search progress and adjusts restart timing dynamically. It's most effective for complex problems where search behavior varies significantly, automatically finding optimal restart points.

```python
def adaptive_restart_solver(model, learning_rate=0.1):
    """Adaptive restart based on search progress"""
    solver = cp_model.CpSolver()
    solver.parameters.restart_strategy = cp_model.ADAPTIVE_RESTART
    solver.parameters.restart_learning_rate = learning_rate
    
    return solver
```

## 🧠 Learning Mechanisms

### **1. Conflict Learning**

Conflict learning analyzes failed search paths to extract useful information. When the solver encounters conflicts, it learns why they occurred and uses this knowledge to avoid similar dead-ends in future search.

```python
def conflict_learning_solver(model):
    """Enable conflict-driven learning"""
    solver = cp_model.CpSolver()
    
    # Enable learning from conflicts
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    solver.parameters.learn_restarts_after_conflicts = True
    
    # Learning parameters
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.1
    
    return solver
```

### **2. Clause Learning**

Clause learning captures complex logical relationships between constraints. It's particularly powerful for problems with intricate constraint interactions, learning new logical implications that weren't explicitly modeled.

```python
def clause_learning_solver(model):
    """Advanced clause learning for complex constraints"""
    solver = cp_model.CpSolver()
    
    # Enable clause learning
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    # Learning strategy
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.2
    
    return solver
```

### **3. Implication Learning**

Implication learning focuses on discovering logical consequences of constraint combinations. It's especially valuable for hierarchical problems where understanding constraint dependencies can dramatically improve search efficiency.

```python
def implication_learning_solver(model):
    """Learn from constraint implications"""
    solver = cp_model.CpSolver()
    
    # Enable implication learning
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    # Focus on implications
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.15
    
    return solver
```

## 🔍 Advanced Search Techniques

### **1. Portfolio Search**

Portfolio search runs multiple search strategies simultaneously, leveraging different approaches to explore the solution space. This parallel approach often finds solutions faster by combining the strengths of different search methods.

```python
def portfolio_search_solver(model, num_workers=4):
    """Use multiple search strategies in parallel"""
    solver = cp_model.CpSolver()
    
    # Enable portfolio search
    solver.parameters.search_branching = cp_model.PORTFOLIO_SEARCH
    solver.parameters.num_search_workers = num_workers
    
    # Diversify search strategies
    solver.parameters.search_branching = cp_model.PORTFOLIO_SEARCH
    solver.parameters.search_branching_portfolio = [
        cp_model.AUTOMATIC,
        cp_model.FIXED_SEARCH,
        cp_model.LINEAR_SEARCH,
        cp_model.BINARY_SEARCH
    ]
    
    return solver
```

### **2. Dynamic Search**

Dynamic search automatically adapts the search strategy based on problem characteristics and search progress. It uses optional variables and core-based optimization to intelligently guide the search process.

```python
def dynamic_search_solver(model):
    """Dynamically adapt search strategy"""
    solver = cp_model.CpSolver()
    
    # Enable dynamic search
    solver.parameters.search_branching = cp_model.AUTOMATIC
    solver.parameters.optimize_with_core = True
    
    # Dynamic parameters
    solver.parameters.use_optional_variables = True
    solver.parameters.optional_variables = True
    
    return solver
```

### **3. Hybrid Search**

Hybrid search combines multiple search approaches in a coordinated manner. By running different strategies with limited workers, it balances exploration breadth with computational resources.

```python
def hybrid_search_solver(model):
    """Combine different search approaches"""
    solver = cp_model.CpSolver()
    
    # Hybrid search configuration
    solver.parameters.search_branching = cp_model.PORTFOLIO_SEARCH
    solver.parameters.num_search_workers = 2
    
    # Combine strategies
    solver.parameters.search_branching_portfolio = [
        cp_model.AUTOMATIC,
        cp_model.FIXED_SEARCH
    ]
    
    return solver
```

## 📊 Learning Patterns

### **1. Conflict Analysis**

This pattern analyzes conflict patterns to identify problematic variable combinations. By tracking which variable assignments consistently lead to conflicts, the solver can avoid these combinations in future search.

```python
def conflict_analysis_pattern(model, variables):
    """Analyze conflicts to improve search"""
    
    # Track conflict patterns
    conflict_history = []
    
    def analyze_conflict(conflict_vars):
        """Analyze conflict to extract patterns"""
        # Identify conflicting variable combinations
        conflicting_combinations = []
        
        for var_set in conflict_vars:
            if len(var_set) > 1:
                conflicting_combinations.append(var_set)
        
        return conflicting_combinations
    
    # Use conflict analysis in search
    solver = cp_model.CpSolver()
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    return solver
```

### **2. Solution Pattern Learning**

Solution pattern learning extracts common features from successful solutions. When multiple solutions share certain variable assignments, these patterns can be used as constraints to guide future search toward promising regions.

```python
def solution_pattern_learning(model, solutions):
    """Learn from solution patterns"""
    
    # Extract common patterns from solutions
    def extract_patterns(solutions):
        patterns = {}
        
        for solution in solutions:
            # Identify variable assignments
            assignments = {}
            for var, value in solution.items():
                if var not in assignments:
                    assignments[var] = []
                assignments[var].append(value)
            
            # Find common patterns
            for var, values in assignments.items():
                if len(set(values)) == 1:  # Same value in all solutions
                    patterns[var] = values[0]
        
        return patterns
    
    # Apply learned patterns
    learned_patterns = extract_patterns(solutions)
    
    # Add constraints based on learned patterns
    for var, value in learned_patterns.items():
        model.Add(var == value)
    
    return model
```

### **3. Constraint Learning**

Constraint learning analyzes search history to identify frequently failing constraint combinations. It automatically generates new constraints to prevent these problematic combinations, effectively learning from past failures.

```python
def constraint_learning_pattern(model, search_history):
    """Learn new constraints from search history"""
    
    # Analyze search history
    def analyze_search_history(history):
        learned_constraints = []
        
        # Find frequently failing constraint combinations
        failure_patterns = {}
        
        for entry in history:
            if entry['status'] == 'failure':
                # Extract constraint combination
                constraint_combo = tuple(entry['constraints'])
                if constraint_combo not in failure_patterns:
                    failure_patterns[constraint_combo] = 0
                failure_patterns[constraint_combo] += 1
        
        # Generate learned constraints
        for combo, count in failure_patterns.items():
            if count > len(history) * 0.1:  # Frequent failure
                learned_constraints.append(combo)
        
        return learned_constraints
    
    # Apply learned constraints
    learned_constraints = analyze_search_history(search_history)
    
    for constraint_combo in learned_constraints:
        # Add constraint to prevent this combination
        model.AddBoolOr([c.Not() for c in constraint_combo])
    
    return model
```

## 🎯 Performance Optimization

### **1. Restart Timing**

Optimal restart timing adapts restart frequency based on problem size. Smaller problems benefit from frequent restarts, while larger problems need longer search periods to make meaningful progress before restarting.

```python
def optimal_restart_timing(model, problem_size):
    """Determine optimal restart timing based on problem size"""
    
    # Restart timing based on problem characteristics
    if problem_size < 100:
        restart_frequency = 100
    elif problem_size < 1000:
        restart_frequency = 500
    else:
        restart_frequency = 1000
    
    solver = cp_model.CpSolver()
    solver.parameters.restart_log_size = restart_frequency
    
    return solver
```

### **2. Learning Rate Tuning**

Learning rate tuning adjusts how aggressively the solver learns from search history based on problem type. Different problem domains require different learning intensities to balance exploration and exploitation effectively.

```python
def tune_learning_rate(model, problem_type):
    """Tune learning rate based on problem type"""
    
    # Learning rate based on problem characteristics
    learning_rates = {
        'scheduling': 0.1,
        'assignment': 0.15,
        'routing': 0.2,
        'packing': 0.12,
        'optimization': 0.08
    }
    
    learning_rate = learning_rates.get(problem_type, 0.1)
    
    solver = cp_model.CpSolver()
    solver.parameters.learn_restarts_after_conflicts_ratio = learning_rate
    
    return solver
```

### **3. Memory Management**

Memory-efficient learning balances learning benefits with memory constraints. It limits the amount of learned information stored to prevent memory overflow while maintaining useful learning capabilities.

```python
def memory_efficient_learning(model, memory_limit=1000):
    """Implement memory-efficient learning"""
    
    solver = cp_model.CpSolver()
    
    # Limit learning memory
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.1
    
    # Memory management
    solver.parameters.max_memory_in_mb = memory_limit
    solver.parameters.learn_restarts_after_conflicts = True
    
    return solver
```

## 🔧 Implementation Strategies

### **1. Gradual Learning**

Gradual learning starts with basic learning mechanisms and slowly increases learning intensity. This conservative approach prevents overwhelming the solver with too much learned information early in the search process.

```python
def gradual_learning_approach(model):
    """Implement gradual learning strategy"""
    
    solver = cp_model.CpSolver()
    
    # Start with basic learning
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    # Gradually increase learning
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.05
    
    return solver
```

### **2. Selective Learning**

Selective learning focuses learning efforts on the most important variables, avoiding computational overhead from learning about less critical variables. This targeted approach improves efficiency for large-scale problems.

```python
def selective_learning_approach(model, important_variables):
    """Learn only from important variables"""
    
    solver = cp_model.CpSolver()
    
    # Focus learning on important variables
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    # Selective learning parameters
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.1
    
    return solver
```

### **3. Hierarchical Learning**

Hierarchical learning applies different learning strategies at different levels of problem structure. This multi-level approach captures both local and global patterns in complex constraint satisfaction problems.

```python
def hierarchical_learning_approach(model, hierarchy_levels):
    """Implement hierarchical learning strategy"""
    
    solver = cp_model.CpSolver()
    
    # Multi-level learning
    solver.parameters.learn_all = True
    solver.parameters.learn_restarts = True
    
    # Hierarchical learning parameters
    solver.parameters.learn_restarts_after_conflicts = True
    solver.parameters.learn_restarts_after_conflicts_ratio = 0.1
    
    return solver
```

## 📈 Monitoring and Analysis

### **1. Learning Effectiveness**

This monitoring function tracks how effectively the learning mechanisms are working. It analyzes the ratio of conflicts learned to restarts triggered, providing metrics to evaluate and tune learning parameters.

```python
def monitor_learning_effectiveness(solver, search_history):
    """Monitor how effectively learning is working"""
    
    # Analyze learning effectiveness
    def analyze_effectiveness(history):
        metrics = {
            'conflicts_learned': 0,
            'restarts_triggered': 0,
            'learning_ratio': 0.0
        }
        
        for entry in history:
            if entry['type'] == 'conflict':
                metrics['conflicts_learned'] += 1
            elif entry['type'] == 'restart':
                metrics['restarts_triggered'] += 1
        
        if metrics['conflicts_learned'] > 0:
            metrics['learning_ratio'] = (
                metrics['restarts_triggered'] / 
                metrics['conflicts_learned']
            )
        
        return metrics
    
    return analyze_effectiveness(search_history)
```

### **2. Restart Analysis**

Restart analysis evaluates the effectiveness of restart strategies by measuring restart frequency and success rates. This helps optimize restart timing and identify when restarts are actually helping versus hindering search progress.

```python
def analyze_restart_patterns(solver, restart_history):
    """Analyze restart patterns for optimization"""
    
    # Analyze restart effectiveness
    def analyze_restarts(history):
        analysis = {
            'restart_frequency': 0,
            'restart_effectiveness': 0.0,
            'optimal_timing': 0
        }
        
        # Calculate restart frequency
        total_time = sum(entry['duration'] for entry in history)
        restart_count = len([e for e in history if e['type'] == 'restart'])
        analysis['restart_frequency'] = restart_count / total_time
        
        # Calculate effectiveness
        successful_restarts = len([
            e for e in history 
            if e['type'] == 'restart' and e['successful']
        ])
        
        if restart_count > 0:
            analysis['restart_effectiveness'] = successful_restarts / restart_count
        
        return analysis
    
    return analyze_restarts(restart_history)
```

## 🎓 Best Practices

### **1. Restart Strategy Selection**
- **Fixed Restart**: Good for predictable problems
- **Luby Restart**: Best for general-purpose solving
- **Geometric Restart**: Effective for optimization problems
- **Adaptive Restart**: Optimal for complex, variable problems

### **2. Learning Configuration**
- **Conflict Learning**: Essential for constraint-heavy problems
- **Clause Learning**: Useful for logical constraint combinations
- **Implication Learning**: Effective for hierarchical problems

### **3. Performance Tuning**
- **Start Conservative**: Begin with basic learning settings
- **Monitor Progress**: Track learning effectiveness
- **Adjust Dynamically**: Modify parameters based on performance
- **Memory Management**: Balance learning with memory usage

### **4. Common Pitfalls**
- **Over-Learning**: Too much learning can slow down search
- **Under-Learning**: Insufficient learning misses optimization opportunities
- **Memory Issues**: Learning can consume excessive memory
- **Restart Overhead**: Too frequent restarts can hurt performance

---

**Mastering restart and learning techniques is crucial for solving complex constraint programming problems efficiently - these advanced search strategies can dramatically improve solver performance!**
