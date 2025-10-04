# Dynamic Constraint Programming: Handling Time-Evolving Problems

Dynamic constraint programming addresses problems where the variable space, constraints, or objectives change over time. This is essential for real-world applications where conditions evolve and decisions must adapt.

## 🎯 Core Concepts

### **What Makes a Problem Dynamic?**

1. **Variable Evolution**: Variables appear, disappear, or change domains
2. **Constraint Changes**: Constraints are added, removed, or modified
3. **Objective Shifts**: Goals change based on circumstances
4. **Parameter Updates**: Problem data evolves over time

### **Examples of Dynamic Problems**
- **Supply Chain Management**: Demand changes, suppliers go offline
- **Resource Scheduling**: New tasks arrive, resources become unavailable  
- **Network Optimization**: Topology changes, traffic patterns shift
- **Financial Portfolio**: Market conditions change, new assets available

## 🔧 Dynamic CP Techniques

### 1. Incremental Constraint Solving

**Concept**: Reuse previous solutions when making small changes.

This incremental solver maintains model state and reuses previous solutions when making small changes, significantly improving performance for dynamic problems by avoiding full re-solving.

```python
class IncrementalSolver:
    def __init__(self):
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.variables = {}
        self.constraints = {}
        self.current_solution = None
    
    def add_variable(self, name, domain_min, domain_max):
        """Add new variable to existing model"""
        if name not in self.variables:
            self.variables[name] = self.model.NewIntVar(
                domain_min, domain_max, name)
            
    def add_constraint(self, constraint_id, constraint_expr):
        """Add new constraint, tracking for potential removal"""
        if constraint_id not in self.constraints:
            self.constraints[constraint_id] = self.model.Add(constraint_expr)
    
    def remove_constraint(self, constraint_id):
        """Remove constraint (solver-dependent implementation)"""
        # Note: Not all solvers support constraint removal
        # May require model rebuilding
        if constraint_id in self.constraints:
            del self.constraints[constraint_id]
            self._rebuild_model()
    
    def update_and_solve(self):
        """Solve updated model, potentially using previous solution"""
        # Warm start with previous solution if available
        if self.current_solution:
            self._apply_warm_start()
        
        status = self.solver.Solve(self.model)
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            self._store_solution()
        return status
```

### 2. Rolling Horizon Optimization

**Concept**: Solve overlapping time windows, implementing only immediate decisions.

This rolling horizon approach solves optimization problems in overlapping time windows, implementing only immediate decisions while maintaining flexibility for future changes. This balances solution quality with computational efficiency.

```python
class RollingHorizonScheduler:
    def __init__(self, horizon_length, overlap_length):
        self.horizon_length = horizon_length
        self.overlap_length = overlap_length
        self.current_time = 0
        self.scheduled_tasks = {}
        
    def solve_horizon(self, tasks, resources, start_time):
        """Solve scheduling problem for current horizon"""
        model = cp_model.CpModel()
        
        # Variables for tasks within horizon
        task_vars = {}
        for task in tasks:
            if start_time <= task.earliest_start <= start_time + self.horizon_length:
                task_vars[task.id] = {
                    'start': model.NewIntVar(
                        max(task.earliest_start, start_time),
                        start_time + self.horizon_length - task.duration,
                        f'start_{task.id}'
                    ),
                    'assigned': model.NewBoolVar(f'assigned_{task.id}')
                }
        
        # Resource constraints
        for resource in resources:
            intervals = []
            for task_id, vars in task_vars.items():
                task = tasks[task_id]
                if resource in task.required_resources:
                    interval = model.NewOptionalIntervalVar(
                        vars['start'],
                        task.duration,
                        vars['start'] + task.duration,
                        vars['assigned'],
                        f'interval_{task_id}_{resource}'
                    )
                    intervals.append(interval)
            
            model.AddNoOverlap(intervals)
        
        # Objective: maximize scheduled tasks in current horizon
        immediate_window = start_time + self.overlap_length
        immediate_tasks = [
            task_vars[task_id]['assigned'] 
            for task_id, vars in task_vars.items()
            if vars['start'].Proto().domain[0] < immediate_window
        ]
        model.Maximize(sum(immediate_tasks))
        
        # Solve and extract solution
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        # Implement only immediate decisions
        implemented_decisions = {}
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            for task_id, vars in task_vars.items():
                if solver.Value(vars['assigned']) and \
                   solver.Value(vars['start']) < immediate_window:
                    implemented_decisions[task_id] = solver.Value(vars['start'])
        
        return implemented_decisions
    
    def run_dynamic_schedule(self, tasks, resources, simulation_length):
        """Run rolling horizon optimization over time"""
        time = 0
        all_decisions = {}
        
        while time < simulation_length:
            # Get pending tasks
            pending_tasks = [t for t in tasks 
                           if t.id not in all_decisions and 
                           t.earliest_start <= time + self.horizon_length]
            
            # Solve current horizon
            decisions = self.solve_horizon(pending_tasks, resources, time)
            all_decisions.update(decisions)
            
            # Advance time
            time += self.overlap_length
            
        return all_decisions
```

### 3. Constraint Relaxation and Tightening

**Concept**: Dynamically adjust constraint strictness based on problem evolution.

This adaptive constraint manager allows constraints to be violated with penalties, automatically adjusting penalty weights based on violation patterns to maintain solution quality while accommodating changing problem conditions.

```python
class AdaptiveConstraintManager:
    def __init__(self):
        self.soft_constraints = {}
        self.penalty_weights = {}
        self.violation_history = {}
        
    def add_soft_constraint(self, constraint_id, constraint, initial_weight):
        """Add constraint that can be violated with penalty"""
        self.soft_constraints[constraint_id] = constraint
        self.penalty_weights[constraint_id] = initial_weight
        self.violation_history[constraint_id] = []
    
    def update_weights(self, violation_feedback):
        """Adjust penalty weights based on violation patterns"""
        for constraint_id, violations in violation_feedback.items():
            self.violation_history[constraint_id].append(violations)
            
            # Increase weight if frequently violated
            if len(self.violation_history[constraint_id]) >= 5:
                recent_violations = sum(self.violation_history[constraint_id][-5:])
                if recent_violations >= 3:  # Violated in 3 of last 5 periods
                    self.penalty_weights[constraint_id] *= 1.2
                elif recent_violations == 0:  # No recent violations
                    self.penalty_weights[constraint_id] *= 0.95
    
    def build_model_with_soft_constraints(self, base_model, variables):
        """Build model incorporating current soft constraint weights"""
        model = cp_model.CpModel()
        
        # Copy base variables and constraints
        # ... (base model setup)
        
        # Add soft constraints with current weights
        violation_costs = []
        for constraint_id, constraint in self.soft_constraints.items():
            # Create violation variable
            violation = model.NewIntVar(0, 1000, f'violation_{constraint_id}')
            
            # Link violation to constraint satisfaction
            # (implementation depends on constraint type)
            model.Add(constraint).OnlyEnforceIf(violation == 0)
            
            # Add to objective
            violation_costs.append(
                self.penalty_weights[constraint_id] * violation
            )
        
        # Minimize base objective + violation penalties
        total_cost = base_objective + sum(violation_costs)
        model.Minimize(total_cost)
        
        return model
```

### 4. Event-Driven Constraint Updates

**Concept**: Respond to external events by modifying the constraint model.

This event-driven optimizer processes external events (demand changes, resource failures, new tasks) by dynamically updating the constraint model and triggering re-optimization when significant changes occur.

```python
class EventDrivenOptimizer:
    def __init__(self):
        self.event_queue = []
        self.model_state = {}
        self.active_constraints = set()
        
    def register_event_handler(self, event_type, handler_function):
        """Register function to handle specific event types"""
        self.event_handlers[event_type] = handler_function
    
    def process_event(self, event):
        """Process incoming event and update model"""
        if event.type == 'DEMAND_CHANGE':
            self._handle_demand_change(event)
        elif event.type == 'RESOURCE_UNAVAILABLE':
            self._handle_resource_failure(event)
        elif event.type == 'NEW_TASK_ARRIVAL':
            self._handle_new_task(event)
        elif event.type == 'CONSTRAINT_EXPIRATION':
            self._handle_constraint_expiration(event)
    
    def _handle_demand_change(self, event):
        """Update demand constraints based on new information"""
        product_id = event.data['product_id']
        new_demand = event.data['new_demand']
        
        # Update demand constraint
        constraint_id = f'demand_{product_id}'
        if constraint_id in self.active_constraints:
            # Remove old constraint
            self._remove_constraint(constraint_id)
        
        # Add new demand constraint
        self._add_constraint(constraint_id, 
                           f'production[{product_id}] >= {new_demand}')
    
    def _handle_resource_failure(self, event):
        """Handle resource becoming unavailable"""
        resource_id = event.data['resource_id']
        failure_duration = event.data['duration']
        
        # Add temporary constraint blocking resource use
        constraint_id = f'resource_failure_{resource_id}_{event.timestamp}'
        constraint_expr = f'resource_usage[{resource_id}] == 0'
        
        self._add_temporary_constraint(
            constraint_id, constraint_expr, failure_duration)
    
    def _handle_new_task(self, event):
        """Add new task to scheduling problem"""
        task = event.data['task']
        
        # Add variables for new task
        self._add_task_variables(task)
        
        # Add constraints for new task
        self._add_task_constraints(task)
        
        # Trigger re-optimization
        self._trigger_reoptimization()
    
    def run_event_driven_optimization(self, initial_problem, event_stream):
        """Main loop for event-driven optimization"""
        # Initialize with base problem
        current_solution = self._solve_initial_problem(initial_problem)
        
        # Process events as they arrive
        for event in event_stream:
            # Process event and update model
            self.process_event(event)
            
            # Re-solve if significant change
            if self._should_reoptimize(event):
                current_solution = self._solve_updated_problem()
                
            # Implement immediate changes
            self._implement_solution_changes(current_solution)
            
        return current_solution
```

## 🚀 Real-World Applications

### **Supply Chain Optimization**

This supply chain optimization system handles dynamic disruptions by finding alternative suppliers, updating sourcing constraints, and re-optimizing decisions when suppliers become unavailable or demand forecasts change significantly.

```python
class DynamicSupplyChain:
    def __init__(self):
        self.suppliers = {}
        self.demand_forecast = {}
        self.inventory_levels = {}
        
    def handle_supplier_disruption(self, supplier_id, disruption_period):
        """Adapt to supplier becoming unavailable"""
        # Find alternative suppliers
        alternatives = self._find_alternative_suppliers(supplier_id)
        
        # Update sourcing constraints
        for product in self.suppliers[supplier_id].products:
            # Remove disrupted supplier from sourcing options
            self._remove_sourcing_option(supplier_id, product, disruption_period)
            
            # Add capacity constraints for alternatives
            for alt_supplier in alternatives:
                self._add_alternative_sourcing(alt_supplier, product)
        
        # Re-optimize sourcing decisions
        return self._optimize_sourcing()
    
    def update_demand_forecast(self, new_forecast):
        """Update production planning based on new demand information"""
        demand_changes = {}
        for product, new_demand in new_forecast.items():
            old_demand = self.demand_forecast.get(product, 0)
            if abs(new_demand - old_demand) > 0.1 * old_demand:  # 10% change
                demand_changes[product] = new_demand
        
        # Update production constraints for significantly changed products
        for product, demand in demand_changes.items():
            self._update_production_constraint(product, demand)
        
        # Re-optimize if significant changes
        if demand_changes:
            return self._optimize_production_schedule()
```

### **Real-Time Scheduling**

This real-time scheduler adapts to task completion delays and urgent task arrivals by either inserting tasks with minimal disruption or re-optimizing the entire schedule when necessary, maintaining schedule quality under dynamic conditions.

```python
class RealTimeScheduler:
    def __init__(self, reoptimization_threshold=0.1):
        self.current_schedule = {}
        self.reoptimization_threshold = reoptimization_threshold
        
    def handle_task_completion(self, task_id, actual_completion_time):
        """Update schedule when task completes"""
        scheduled_time = self.current_schedule[task_id]['completion']
        delay = actual_completion_time - scheduled_time
        
        if abs(delay) > self.reoptimization_threshold:
            # Significant deviation - reoptimize remaining tasks
            remaining_tasks = self._get_remaining_tasks(actual_completion_time)
            self.current_schedule.update(
                self._optimize_remaining_schedule(remaining_tasks)
            )
    
    def handle_priority_task_arrival(self, urgent_task):
        """Insert high-priority task into existing schedule"""
        # Try to fit without disrupting other tasks
        insertion_point = self._find_insertion_point(urgent_task)
        
        if insertion_point:
            # Insert task with minimal disruption
            self._insert_task(urgent_task, insertion_point)
        else:
            # Reoptimize to accommodate urgent task
            all_tasks = self._get_all_pending_tasks() + [urgent_task]
            self.current_schedule = self._optimize_full_schedule(all_tasks)
```

## 📊 Performance Considerations

### **Computational Efficiency**
- **Incremental Updates**: Faster than full re-solving
- **Solution Caching**: Reuse partial solutions when possible
- **Warm Starting**: Initialize with previous solution
- **Constraint Indexing**: Fast constraint lookup and modification

### **Solution Quality Trade-offs**
- **Optimality vs Speed**: May sacrifice optimality for quick adaptation
- **Stability vs Responsiveness**: Balance between stable and reactive solutions
- **Horizon Length**: Longer horizons = better decisions but slower solving

### **Memory Management**
- **History Pruning**: Remove old, irrelevant constraints
- **Incremental Garbage Collection**: Clean up unused variables
- **Streaming Approaches**: Process data without storing everything

## 🎓 Best Practices

### **Design Guidelines**
1. **Anticipate Changes**: Design model structure for easy modification
2. **Modular Constraints**: Group related constraints for easier updates
3. **Event Abstraction**: Use event-driven architecture for clean separation
4. **Quality Monitoring**: Track solution quality degradation over time

### **Implementation Tips**
1. **Start Simple**: Begin with basic incremental approaches
2. **Profile Performance**: Identify bottlenecks in dynamic updates
3. **Test Extensively**: Validate behavior under various change patterns
4. **Monitor Stability**: Ensure solutions don't oscillate unnecessarily

### **Common Pitfalls**
- **Over-reacting**: Re-optimizing too frequently
- **Under-reacting**: Missing important changes
- **Memory Leaks**: Accumulating old constraints/variables
- **Solution Instability**: Constantly changing decisions

---

**Dynamic constraint programming enables optimization systems to adapt to changing conditions while maintaining solution quality and computational efficiency!**
