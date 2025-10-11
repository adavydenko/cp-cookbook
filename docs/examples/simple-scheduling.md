# Simple Scheduling: Resource Allocation and Time Constraints

## Problem Description

Simple scheduling involves assigning tasks to time slots while respecting resource constraints, precedence relationships, and capacity limitations. This is a fundamental problem in operations research with applications in project management, manufacturing, and service scheduling.

**Key Elements:**
- **Tasks**: Activities that need to be scheduled
- **Resources**: Limited capacity resources (machines, people, rooms)
- **Time Slots**: Discrete time periods for scheduling
- **Constraints**: Precedence, resource capacity, time windows

## Mathematical Formulation

### **Variables**
- `start[i]` ∈ {0, 1, ..., T}: Start time of task i
- `assign[i][j]` ∈ {0, 1}: Whether task i is assigned to resource j
- `T`: Maximum time horizon

### **Constraints**
1. **Precedence**: Task i must finish before task j starts
2. **Resource Capacity**: Each resource can handle limited tasks simultaneously
3. **Time Windows**: Tasks must start within allowed time ranges
4. **Duration**: Tasks have fixed durations

### **Mathematical Expression**

This mathematical formulation defines the core constraints for simple scheduling problems. It specifies time window constraints, precedence relationships, and resource capacity limits using formal mathematical notation.

```
∀i: start[i] ∈ [earliest[i], latest[i]]
∀i: start[i] + duration[i] ≤ T
∀(i,j) ∈ precedence: start[i] + duration[i] ≤ start[j]
∀j,t: Σᵢ (assign[i][j] ∧ start[i] ≤ t < start[i] + duration[i]) ≤ capacity[j]
```

## Complete Implementation

This comprehensive implementation provides a complete simple scheduling solver with task and resource management, constraint handling, and solution analysis. It demonstrates the full workflow from problem setup to solution extraction and visualization.

**Complete Simple Scheduling Solver**: This comprehensive Python implementation provides a full-featured scheduling solver using Google OR-Tools CP-SAT. It includes task and resource management, multiple solving objectives (makespan minimization, cost optimization, deadline handling), constraint verification, and Gantt chart visualization. The code demonstrates constraint programming techniques for resource allocation and time management.

```python
"""
Simple Scheduling: Complete Implementation with Analysis
"""

from ortools.sat.python import cp_model
import numpy as np
import matplotlib.pyplot as plt
from typing import List, Dict, Tuple, Optional
import random

class Task:
    """Represents a task in the scheduling problem"""
    def __init__(self, task_id: int, duration: int, earliest_start: int = 0, 
                 latest_start: int = None, required_resources: List[int] = None):
        self.task_id = task_id
        self.duration = duration
        self.earliest_start = earliest_start
        self.latest_start = latest_start or (earliest_start + 100)  # Default window
        self.required_resources = required_resources or []
        self.predecessors = []
        self.successors = []
    
    def add_predecessor(self, task_id: int):
        """Add a predecessor task"""
        self.predecessors.append(task_id)
    
    def add_successor(self, task_id: int):
        """Add a successor task"""
        self.successors.append(task_id)

class Resource:
    """Represents a resource in the scheduling problem"""
    def __init__(self, resource_id: int, capacity: int, cost_per_unit: float = 1.0):
        self.resource_id = resource_id
        self.capacity = capacity
        self.cost_per_unit = cost_per_unit

class SimpleSchedulingSolver:
    def __init__(self, tasks: List[Task], resources: List[Resource], time_horizon: int):
        self.tasks = {task.task_id: task for task in tasks}
        self.resources = {resource.resource_id: resource for resource in resources}
        self.time_horizon = time_horizon
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.start_times = {}
        self.assignments = {}
        
    def create_variables(self):
        """Create decision variables for scheduling"""
        # Start time variables
        self.start_times = {}
        for task_id, task in self.tasks.items():
            self.start_times[task_id] = self.model.NewIntVar(
                task.earliest_start, 
                min(task.latest_start, self.time_horizon - task.duration),
                f'start_{task_id}'
            )
        
        # Resource assignment variables
        self.assignments = {}
        for task_id, task in self.tasks.items():
            self.assignments[task_id] = {}
            for resource_id in task.required_resources:
                self.assignments[task_id][resource_id] = self.model.NewBoolVar(
                    f'assign_{task_id}_{resource_id}'
                )
    
    def add_constraints(self):
        """Add all scheduling constraints"""
        # Precedence constraints
        for task_id, task in self.tasks.items():
            for pred_id in task.predecessors:
                if pred_id in self.tasks:
                    pred_task = self.tasks[pred_id]
                    self.model.Add(
                        self.start_times[pred_id] + pred_task.duration <= self.start_times[task_id]
                    )
        
        # Resource capacity constraints
        for resource_id, resource in self.resources.items():
            # For each time slot, check capacity
            for t in range(self.time_horizon):
                active_tasks = []
                for task_id, task in self.tasks.items():
                    if resource_id in task.required_resources:
                        # Task is active at time t if it starts before t and ends after t
                        start_var = self.start_times[task_id]
                        end_time = start_var + task.duration
                        
                        # Create boolean variables for task activity
                        task_active = self.model.NewBoolVar(f'active_{task_id}_{t}')
                        self.model.Add(start_var <= t).OnlyEnforceIf(task_active)
                        self.model.Add(end_time > t).OnlyEnforceIf(task_active)
                        self.model.Add(start_var > t).OnlyEnforceIf(task_active.Not())
                        self.model.Add(end_time <= t).OnlyEnforceIf(task_active.Not())
                        
                        # If task is assigned to this resource and is active
                        if resource_id in self.assignments[task_id]:
                            resource_usage = self.model.NewBoolVar(f'usage_{task_id}_{resource_id}_{t}')
                            self.model.Add(resource_usage == 1).OnlyEnforceIf([
                                self.assignments[task_id][resource_id],
                                task_active
                            ])
                            self.model.Add(resource_usage == 0).OnlyEnforceIf([
                                self.assignments[task_id][resource_id].Not()
                            ])
                            self.model.Add(resource_usage == 0).OnlyEnforceIf([
                                task_active.Not()
                            ])
                            
                            active_tasks.append(resource_usage)
                
                # Capacity constraint
                if active_tasks:
                    self.model.Add(sum(active_tasks) <= resource.capacity)
        
        # Assignment constraints: each task must be assigned to required resources
        for task_id, task in self.tasks.items():
            for resource_id in task.required_resources:
                self.model.Add(self.assignments[task_id][resource_id] == 1)
    
    def solve_makespan_minimization(self) -> Tuple[Optional[Dict[int, int]], int]:
        """Solve for minimum makespan"""
        self.create_variables()
        self.add_constraints()
        
        # Add makespan variable
        makespan = self.model.NewIntVar(0, self.time_horizon, 'makespan')
        
        # Makespan is the maximum completion time
        for task_id, task in self.tasks.items():
            self.model.Add(makespan >= self.start_times[task_id] + task.duration)
        
        self.model.Minimize(makespan)
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL:
            solution = {}
            for task_id in self.tasks:
                solution[task_id] = self.solver.Value(self.start_times[task_id])
            return solution, self.solver.Value(makespan)
        return None, -1
    
    def solve_resource_cost_minimization(self) -> Tuple[Optional[Dict[int, int]], float]:
        """Solve for minimum resource cost"""
        self.create_variables()
        self.add_constraints()
        
        # Add cost objective
        total_cost = 0
        for task_id, task in self.tasks.items():
            for resource_id in task.required_resources:
                resource = self.resources[resource_id]
                cost = self.model.NewIntVar(0, 1000, f'cost_{task_id}_{resource_id}')
                self.model.Add(cost == resource.cost_per_unit * task.duration)
                total_cost += cost
        
        self.model.Minimize(total_cost)
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL:
            solution = {}
            for task_id in self.tasks:
                solution[task_id] = self.solver.Value(self.start_times[task_id])
            return solution, self.solver.ObjectiveValue()
        return None, -1
    
    def solve_with_deadlines(self, deadlines: Dict[int, int]) -> Optional[Dict[int, int]]:
        """Solve with deadline constraints"""
        self.create_variables()
        self.add_constraints()
        
        # Add deadline constraints
        for task_id, deadline in deadlines.items():
            if task_id in self.tasks:
                task = self.tasks[task_id]
                self.model.Add(self.start_times[task_id] + task.duration <= deadline)
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = {}
            for task_id in self.tasks:
                solution[task_id] = self.solver.Value(self.start_times[task_id])
            return solution
        return None
    
    def solve_with_priorities(self, priorities: Dict[int, int]) -> Optional[Dict[int, int]]:
        """Solve with task priorities (higher number = higher priority)"""
        self.create_variables()
        self.add_constraints()
        
        # Add priority-based objective
        total_priority = 0
        for task_id, priority in priorities.items():
            if task_id in self.tasks:
                # Earlier start times for higher priority tasks
                priority_var = self.model.NewIntVar(0, 1000, f'priority_{task_id}')
                self.model.Add(priority_var == priority * (self.time_horizon - self.start_times[task_id]))
                total_priority += priority_var
        
        self.model.Maximize(total_priority)
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL:
            solution = {}
            for task_id in self.tasks:
                solution[task_id] = self.solver.Value(self.start_times[task_id])
            return solution
        return None
    
    def verify_schedule(self, schedule: Dict[int, int]) -> bool:
        """Verify that a schedule is valid"""
        if not schedule:
            return False
        
        # Check precedence constraints
        for task_id, start_time in schedule.items():
            task = self.tasks[task_id]
            
            # Check time windows
            if start_time < task.earliest_start or start_time > task.latest_start:
                return False
            
            # Check precedence
            for pred_id in task.predecessors:
                if pred_id in schedule:
                    pred_task = self.tasks[pred_id]
                    if schedule[pred_id] + pred_task.duration > start_time:
                        return False
        
        # Check resource capacity (simplified)
        for resource_id, resource in self.resources.items():
            for t in range(self.time_horizon):
                active_count = 0
                for task_id, start_time in schedule.items():
                    task = self.tasks[task_id]
                    if (resource_id in task.required_resources and 
                        start_time <= t < start_time + task.duration):
                        active_count += 1
                
                if active_count > resource.capacity:
                    return False
        
        return True
    
    def get_schedule_statistics(self, schedule: Dict[int, int]) -> Dict:
        """Get statistics about a schedule"""
        if not schedule:
            return {}
        
        completion_times = {}
        for task_id, start_time in schedule.items():
            task = self.tasks[task_id]
            completion_times[task_id] = start_time + task.duration
        
        makespan = max(completion_times.values()) if completion_times else 0
        
        # Resource utilization
        resource_utilization = {}
        for resource_id, resource in self.resources.items():
            total_usage = 0
            for task_id, start_time in schedule.items():
                task = self.tasks[task_id]
                if resource_id in task.required_resources:
                    total_usage += task.duration
            resource_utilization[resource_id] = total_usage / (resource.capacity * self.time_horizon)
        
        return {
            'makespan': makespan,
            'completion_times': completion_times,
            'resource_utilization': resource_utilization,
            'total_tasks': len(schedule),
            'scheduled_tasks': len([t for t in schedule.values() if t >= 0])
        }
    
    def visualize_schedule(self, schedule: Dict[int, int], title: str = "Schedule"):
        """Visualize the schedule as a Gantt chart"""
        if not schedule:
            print("No schedule to visualize")
            return
        
        fig, ax = plt.subplots(figsize=(12, 8))
        
        # Create Gantt chart
        y_pos = 0
        colors = plt.cm.Set3(np.linspace(0, 1, len(self.tasks)))
        
        for task_id, start_time in schedule.items():
            task = self.tasks[task_id]
            duration = task.duration
            
            # Draw task bar
            ax.barh(y_pos, duration, left=start_time, 
                   color=colors[task_id % len(colors)], 
                   alpha=0.7, edgecolor='black')
            
            # Add task label
            ax.text(start_time + duration/2, y_pos, f'T{task_id}', 
                   ha='center', va='center', fontweight='bold')
            
            y_pos += 1
        
        ax.set_xlabel('Time')
        ax.set_ylabel('Tasks')
        ax.set_title(title)
        ax.set_yticks(range(len(self.tasks)))
        ax.set_yticklabels([f'Task {task_id}' for task_id in self.tasks.keys()])
        ax.grid(True, alpha=0.3)
        
        plt.tight_layout()
        plt.show()


class SchedulingAnalyzer:
    """Advanced analysis tools for scheduling problems"""
    
    @staticmethod
    def analyze_problem_complexity(tasks: List[Task], resources: List[Resource]) -> Dict:
        """Analyze the complexity of a scheduling problem"""
        n_tasks = len(tasks)
        n_resources = len(resources)
        
        # Count precedence relationships
        n_precedence = sum(len(task.predecessors) for task in tasks)
        
        # Calculate resource constraints
        total_resource_constraints = 0
        for resource in resources:
            total_resource_constraints += resource.capacity
        
        return {
            'n_tasks': n_tasks,
            'n_resources': n_resources,
            'n_precedence_constraints': n_precedence,
            'total_resource_capacity': total_resource_constraints,
            'problem_density': n_precedence / (n_tasks * (n_tasks - 1)) if n_tasks > 1 else 0,
            'resource_intensity': sum(len(task.required_resources) for task in tasks) / n_tasks
        }
    
    @staticmethod
    def benchmark_scheduling_algorithms(tasks: List[Task], resources: List[Resource], 
                                      time_horizon: int) -> Dict:
        """Benchmark different scheduling approaches"""
        results = {}
        
        solver = SimpleSchedulingSolver(tasks, resources, time_horizon)
        
        import time
        
        # Makespan minimization
        start_time = time.time()
        makespan_schedule, makespan = solver.solve_makespan_minimization()
        makespan_time = time.time() - start_time
        
        # Resource cost minimization
        start_time = time.time()
        cost_schedule, cost = solver.solve_resource_cost_minimization()
        cost_time = time.time() - start_time
        
        results = {
            'makespan_minimization': {
                'schedule': makespan_schedule,
                'objective_value': makespan,
                'time': makespan_time
            },
            'cost_minimization': {
                'schedule': cost_schedule,
                'objective_value': cost,
                'time': cost_time
            }
        }
        
        return results
    
    @staticmethod
    def generate_test_instances() -> Dict[str, Tuple[List[Task], List[Resource], int]]:
        """Generate various test instances for scheduling"""
        instances = {}
        
        # Simple instance
        tasks_simple = [
            Task(0, 3, 0, 10, [0]),
            Task(1, 2, 0, 10, [0]),
            Task(2, 4, 0, 10, [0])
        ]
        tasks_simple[1].add_predecessor(0)  # Task 1 after Task 0
        
        resources_simple = [Resource(0, 2)]  # 2 units capacity
        
        instances['simple'] = (tasks_simple, resources_simple, 20)
        
        # Complex instance
        tasks_complex = []
        for i in range(10):
            task = Task(i, random.randint(2, 6), 0, 30, [i % 3])
            if i > 0:
                task.add_predecessor(i - 1)
            tasks_complex.append(task)
        
        resources_complex = [Resource(i, random.randint(1, 3)) for i in range(3)]
        
        instances['complex'] = (tasks_complex, resources_complex, 50)
        
        return instances


def demonstrate_simple_scheduling():
    """Comprehensive demonstration of simple scheduling"""
    
    print("=== Simple Scheduling Complete Example ===")
    
    # Create test instance
    analyzer = SchedulingAnalyzer()
    test_instances = analyzer.generate_test_instances()
    
    # Test on simple instance
    print("\n1. Simple Scheduling Instance")
    tasks, resources, time_horizon = test_instances['simple']
    
    solver = SimpleSchedulingSolver(tasks, resources, time_horizon)
    
    # Solve for makespan
    schedule, makespan = solver.solve_makespan_minimization()
    
    if schedule:
        print(f"Schedule: {schedule}")
        print(f"Makespan: {makespan}")
        
        # Verify schedule
        if solver.verify_schedule(schedule):
            print("✓ Schedule verified as valid")
        else:
            print("✗ Schedule verification failed")
        
        # Get statistics
        stats = solver.get_schedule_statistics(schedule)
        print(f"Statistics: {stats}")
        
        # Visualize
        solver.visualize_schedule(schedule, "Simple Scheduling")
    else:
        print("No feasible schedule found")
    
    # Test on complex instance
    print("\n2. Complex Scheduling Instance")
    tasks, resources, time_horizon = test_instances['complex']
    
    solver = SimpleSchedulingSolver(tasks, resources, time_horizon)
    
    # Solve with different objectives
    makespan_schedule, makespan = solver.solve_makespan_minimization()
    cost_schedule, cost = solver.solve_resource_cost_minimization()
    
    print(f"Makespan schedule: {makespan_schedule}")
    print(f"Cost schedule: {cost_schedule}")
    
    # Test with deadlines
    print("\n3. Scheduling with Deadlines")
    deadlines = {i: 15 for i in range(5)}  # First 5 tasks have deadline 15
    deadline_schedule = solver.solve_with_deadlines(deadlines)
    
    if deadline_schedule:
        print(f"Deadline schedule: {deadline_schedule}")
    else:
        print("No feasible schedule found with deadlines")
    
    # Test with priorities
    print("\n4. Scheduling with Priorities")
    priorities = {i: i + 1 for i in range(5)}  # Higher priority for later tasks
    priority_schedule = solver.solve_with_priorities(priorities)
    
    if priority_schedule:
        print(f"Priority schedule: {priority_schedule}")
    
    # Benchmark different approaches
    print("\n5. Algorithm Benchmarking")
    benchmark_results = analyzer.benchmark_scheduling_algorithms(tasks, resources, time_horizon)
    
    for approach, results in benchmark_results.items():
        print(f"{approach}: {results['objective_value']} in {results['time']:.4f}s")


# Extension Examples

def scheduling_extensions():
    """Demonstrate extensions to simple scheduling"""
    
    print("\n=== Scheduling Extensions ===")
    
    # Create test instance
    tasks = [
        Task(0, 3, 0, 20, [0]),
        Task(1, 2, 0, 20, [0]),
        Task(2, 4, 0, 20, [1])
    ]
    tasks[1].add_predecessor(0)
    
    resources = [Resource(0, 2), Resource(1, 1)]
    
    solver = SimpleSchedulingSolver(tasks, resources, 30)
    
    # Extension 1: Multi-objective optimization
    print("\n1. Multi-Objective Optimization")
    # This would require more sophisticated modeling
    # For now, we'll solve with different objectives separately
    
    # Extension 2: Resource sharing
    print("\n2. Resource Sharing")
    # Tasks can share resources with different efficiency
    # This requires more complex constraint modeling
    
    # Extension 3: Dynamic scheduling
    print("\n3. Dynamic Scheduling")
    # Tasks arrive over time and need to be scheduled
    # This requires online algorithms and re-scheduling


if __name__ == "__main__":
    demonstrate_simple_scheduling()
    scheduling_extensions()
```

## Key Learning Points

### **1. Precedence Constraints**
- **Purpose**: Ensure tasks are executed in correct order
- **Implementation**: `start[i] + duration[i] ≤ start[j]`
- **Complexity**: O(|E|) constraints for |E| precedence relationships

### **2. Resource Capacity Constraints**
- **Purpose**: Respect resource limitations
- **Implementation**: Cumulative constraints over time
- **Challenge**: Modeling resource usage over time

### **3. Time Windows**
- **Purpose**: Restrict when tasks can start
- **Implementation**: Domain constraints on start variables
- **Flexibility**: Allows for realistic scheduling constraints

### **4. Multiple Objectives**
- **Makespan**: Minimize total completion time
- **Cost**: Minimize resource costs
- **Priorities**: Maximize priority-weighted completion

## Extensions and Variations

### **Extension 1: Multi-Resource Tasks**

This extension handles tasks that require multiple resources simultaneously, extending the basic scheduling model to support complex resource requirements where tasks need combinations of different resource types.

**Multi-Resource Scheduling Implementation**: This code extends the basic scheduling model to handle tasks requiring multiple resources simultaneously. It adds constraints to ensure each task is assigned to all its required resources and maintains resource capacity limits across all resource types.

```python
def solve_multi_resource_scheduling(self) -> Optional[Dict[int, int]]:
    """Solve scheduling with tasks requiring multiple resources"""
    self.create_variables()
    self.add_constraints()
    
    # Add multi-resource constraints
    for task_id, task in self.tasks.items():
        for resource_id in task.required_resources:
            # Task must be assigned to all required resources
            self.model.Add(self.assignments[task_id][resource_id] == 1)
    
    # Solve and return
    status = self.solver.Solve(self.model)
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return {task_id: self.solver.Value(self.start_times[task_id]) 
                for task_id in self.tasks}
    return None
```

### **Extension 2: Flexible Resource Assignment**

This extension allows tasks to be assigned to any available resource from a set of compatible resources, providing flexibility in resource allocation while maintaining capacity constraints and task requirements.

**Flexible Resource Assignment Implementation**: This code implements flexible resource assignment where tasks can be assigned to any compatible resource from a set of available options. It adds constraints to ensure each task is assigned to at least one suitable resource while maintaining resource capacity limits.

```python
def solve_flexible_assignment(self) -> Optional[Dict[int, int]]:
    """Solve with flexible resource assignment"""
    self.create_variables()
    self.add_constraints()
    
    # Add flexibility constraints
    for task_id, task in self.tasks.items():
        # Task can be assigned to any available resource
        available_resources = [r for r in self.resources.keys() 
                              if r in task.required_resources]
        if available_resources:
            self.model.Add(sum(self.assignments[task_id][r] 
                              for r in available_resources) >= 1)
    
    # Solve and return
    status = self.solver.Solve(self.model)
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return {task_id: self.solver.Value(self.start_times[task_id]) 
                for task_id in self.tasks}
    return None
```

### **Extension 3: Stochastic Scheduling**

This extension handles uncertainty in task durations and resource availability by considering multiple scenarios and finding robust solutions that work well across different possible outcomes.

**Stochastic Scheduling Implementation**: This code implements stochastic scheduling to handle uncertainty in task durations and resource availability. It considers multiple scenarios with different duration estimates and finds solutions that work across various possible outcomes, providing robust scheduling under uncertainty.

```python
def solve_stochastic_scheduling(self, scenarios: List[Dict]) -> Optional[Dict[int, int]]:
    """Solve stochastic scheduling with multiple scenarios"""
    self.create_variables()
    self.add_constraints()
    
    # Add scenario constraints
    for scenario in scenarios:
        for task_id, duration in scenario.items():
            if task_id in self.tasks:
                # Task duration varies by scenario
                self.model.Add(self.start_times[task_id] + duration <= self.time_horizon)
    
    # Solve and return
    status = self.solver.Solve(self.model)
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return {task_id: self.solver.Value(self.start_times[task_id]) 
                for task_id in self.tasks}
    return None
```

## Common Challenges and Solutions

### **Challenge 1: Resource Conflicts**
- **Problem**: Multiple tasks competing for same resources
- **Solution**: Use cumulative constraints, resource allocation variables
- **Example**: Model resource usage over time explicitly

### **Challenge 2: Large Time Horizons**
- **Problem**: Exponential growth in time variables
- **Solution**: Use time discretization, hierarchical scheduling
- **Example**: Break into smaller time windows

### **Challenge 3. Complex Precedence**
- **Problem**: Complex dependency relationships
- **Solution**: Use precedence graph, transitive closure
- **Example**: Model all implicit precedence relationships

---

**This example demonstrates the fundamental scheduling problem and shows how constraint programming can handle various scheduling constraints and objectives.**
