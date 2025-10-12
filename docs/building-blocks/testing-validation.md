# Testing and Validation: Ensuring Correct Constraint Programming Solutions

This guide provides comprehensive strategies for testing, debugging, and validating constraint programming models. Proper testing is essential for building reliable CP solutions and avoiding costly errors in production systems.

## 📋 Table of Contents

1. [Testing Strategy Overview](#testing-strategy-overview)
2. [Unit Testing CP Models](#unit-testing-cp-models)
3. [Integration Testing](#integration-testing)
4. [Solution Validation](#solution-validation)
5. [Debugging Techniques](#debugging-techniques)
6. [Test Data Generation](#test-data-generation)
7. [Regression Testing](#regression-testing)
8. [Performance Testing](#performance-testing)
9. [Worked Examples](#worked-examples)
10. [Testing Checklist](#testing-checklist)

## Testing Strategy Overview

### **Testing Pyramid for CP Models**

```
                    ┌─────────────────┐
                    │   E2E Tests     │  ← Full problem instances
                    │  (Few, Slow)    │
                    └─────────────────┘
                   ┌───────────────────┐
                   │ Integration Tests │  ← Constraint interactions
                   │  (Some, Medium)   │
                   └───────────────────┘
                  ┌─────────────────────┐
                  │   Unit Tests        │  ← Individual constraints
                  │  (Many, Fast)       │
                  └─────────────────────┘
```

### **Testing Levels**

#### **Level 1: Unit Tests (Fast, Many)**
- Test individual constraints in isolation
- Verify constraint propagation
- Check domain reductions
- Validate constraint logic

#### **Level 2: Integration Tests (Medium, Some)**
- Test constraint interactions
- Verify model consistency
- Check objective functions
- Validate complete models

#### **Level 3: End-to-End Tests (Slow, Few)**
- Test full problem instances
- Verify solution quality
- Check performance requirements
- Validate real-world scenarios

## Unit Testing CP Models

### **Constraint Unit Testing Framework**

#### **Testing Individual Constraints**

```python
import unittest
from ortools.sat.python import cp_model

class TestAllDifferentConstraint(unittest.TestCase):
    """Test AllDifferent constraint in isolation"""
    
    def test_alldifferent_propagation(self):
        """Test that AllDifferent properly reduces domains"""
        model = cp_model.CpModel()
        
        # Create variables
        x = [model.NewIntVar(0, 5, f'x{i}') for i in range(3)]
        
        # Add constraint
        model.Add(x[0] == 1)
        model.AddAllDifferent(x)
        
        # Solve
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        # Verify solution
        self.assertEqual(status, cp_model.FEASIBLE)
        self.assertEqual(solver.Value(x[0]), 1)
        self.assertNotEqual(solver.Value(x[1]), 1)
        self.assertNotEqual(solver.Value(x[2]), 1)
        self.assertNotEqual(solver.Value(x[1]), solver.Value(x[2]))
    
    def test_alldifferent_infeasible(self):
        """Test AllDifferent with infeasible instance"""
        model = cp_model.CpModel()
        
        x = [model.NewIntVar(1, 1, f'x{i}') for i in range(3)]  # All fixed to 1
        model.AddAllDifferent(x)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        # Should be infeasible
        self.assertEqual(status, cp_model.INFEASIBLE)
    
    def test_alldifferent_boundary_conditions(self):
        """Test AllDifferent with boundary conditions"""
        model = cp_model.CpModel()
        
        # Test with minimum variables
        x = [model.NewIntVar(0, 1, f'x{i}') for i in range(2)]
        model.AddAllDifferent(x)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        self.assertNotEqual(solver.Value(x[0]), solver.Value(x[1]))
```

#### **Testing Domain Constraints**

```python
class TestDomainConstraints(unittest.TestCase):
    """Test domain restrictions and bounds"""
    
    def test_variable_domain_restriction(self):
        """Test that variable domains are properly restricted"""
        model = cp_model.CpModel()
        
        # Create variable with restricted domain
        x = model.NewIntVar(5, 10, 'x')  # Domain: {5, 6, 7, 8, 9, 10}
        
        # Add constraint that should further restrict domain
        model.Add(x >= 7)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        self.assertGreaterEqual(solver.Value(x), 7)
        self.assertLessEqual(solver.Value(x), 10)
    
    def test_domain_intersection(self):
        """Test intersection of multiple domain constraints"""
        model = cp_model.CpModel()
        
        x = model.NewIntVar(0, 20, 'x')
        
        # Multiple constraints that intersect
        model.Add(x >= 5)
        model.Add(x <= 15)
        model.Add(x % 2 == 0)  # Even numbers only
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        value = solver.Value(x)
        self.assertGreaterEqual(value, 5)
        self.assertLessEqual(value, 15)
        self.assertEqual(value % 2, 0)
```

#### **Testing Arithmetic Constraints**

```python
class TestArithmeticConstraints(unittest.TestCase):
    """Test arithmetic constraint propagation"""
    
    def test_linear_constraint_propagation(self):
        """Test linear constraint propagation"""
        model = cp_model.CpModel()
        
        x = model.NewIntVar(0, 10, 'x')
        y = model.NewIntVar(0, 10, 'y')
        
        # Constraint: x + y = 10
        model.Add(x + y == 10)
        model.Add(x >= 3)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        self.assertEqual(solver.Value(x) + solver.Value(y), 10)
        self.assertGreaterEqual(solver.Value(x), 3)
        self.assertLessEqual(solver.Value(y), 7)  # y <= 7 due to x >= 3
    
    def test_nonlinear_constraint(self):
        """Test nonlinear constraint handling"""
        model = cp_model.CpModel()
        
        x = model.NewIntVar(1, 5, 'x')
        y = model.NewIntVar(1, 5, 'y')
        
        # Constraint: x * y >= 10
        model.Add(x * y >= 10)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        self.assertGreaterEqual(solver.Value(x) * solver.Value(y), 10)
```

### **Testing Global Constraints**

```python
class TestGlobalConstraints(unittest.TestCase):
    """Test global constraint behavior"""
    
    def test_cumulative_constraint(self):
        """Test Cumulative constraint with resource capacity"""
        model = cp_model.CpModel()
        
        # Create tasks with intervals and resource usage
        tasks = []
        for i in range(3):
            start = model.NewIntVar(0, 10, f'start_{i}')
            duration = model.NewIntVar(1, 3, f'duration_{i}')
            end = model.NewIntVar(0, 15, f'end_{i}')
            
            # Link start, duration, end
            model.Add(end == start + duration)
            
            interval = model.NewIntervalVar(start, duration, end, f'interval_{i}')
            tasks.append((interval, 2))  # Each task uses 2 units of resource
        
        # Resource capacity of 4
        model.AddCumulative([task[0] for task in tasks], 
                           [task[1] for task in tasks], 4)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify no resource conflicts
        starts = [solver.Value(task[0].StartExpr()) for task in tasks]
        durations = [solver.Value(task[0].SizeExpr()) for task in tasks]
        
        # Check that at no time do we exceed capacity
        for t in range(15):
            usage = sum(1 for i, (start, duration) in enumerate(zip(starts, durations))
                      if start <= t < start + duration)
            self.assertLessEqual(usage * 2, 4)  # Each task uses 2 units
    
    def test_nooverlap_constraint(self):
        """Test NoOverlap constraint for non-overlapping intervals"""
        model = cp_model.CpModel()
        
        # Create intervals that cannot overlap
        intervals = []
        for i in range(3):
            start = model.NewIntVar(0, 10, f'start_{i}')
            duration = model.NewIntVar(2, 4, f'duration_{i}')
            end = model.NewIntVar(0, 15, f'end_{i}')
            
            model.Add(end == start + duration)
            interval = model.NewIntervalVar(start, duration, end, f'interval_{i}')
            intervals.append(interval)
        
        model.AddNoOverlap(intervals)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify no overlaps
        starts = [solver.Value(interval.StartExpr()) for interval in intervals]
        durations = [solver.Value(interval.SizeExpr()) for interval in intervals]
        ends = [start + duration for start, duration in zip(starts, durations)]
        
        for i in range(len(intervals)):
            for j in range(i + 1, len(intervals)):
                # Intervals i and j should not overlap
                self.assertTrue(
                    ends[i] <= starts[j] or ends[j] <= starts[i],
                    f"Intervals {i} and {j} overlap"
                )
```

## Integration Testing

### **Testing Constraint Interactions**

```python
class TestConstraintInteractions(unittest.TestCase):
    """Test how constraints interact with each other"""
    
    def test_assignment_with_capacity(self):
        """Test assignment constraints with capacity limits"""
        model = cp_model.CpModel()
        
        # Variables: assign[i] = which project employee i works on
        employees = ['A', 'B', 'C', 'D']
        projects = [1, 2, 3]
        assign = {emp: model.NewIntVar(1, 3, f'assign_{emp}') for emp in employees}
        
        # Constraints
        # 1. Each employee assigned to exactly one project (domain)
        # 2. Each project has capacity limit of 2 employees
        for project in projects:
            project_employees = [assign[emp] for emp in employees]
            model.Add(sum(1 for emp in employees if assign[emp] == project) <= 2)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify capacity constraints
        project_counts = {1: 0, 2: 0, 3: 0}
        for emp in employees:
            project = solver.Value(assign[emp])
            project_counts[project] += 1
        
        for project in projects:
            self.assertLessEqual(project_counts[project], 2)
    
    def test_scheduling_with_precedence(self):
        """Test scheduling with precedence constraints"""
        model = cp_model.CpModel()
        
        # Variables: start time for each task
        tasks = ['A', 'B', 'C', 'D']
        start = {task: model.NewIntVar(0, 20, f'start_{task}') for task in tasks}
        duration = {'A': 3, 'B': 2, 'C': 4, 'D': 2}
        
        # Constraints
        # 1. Task A must finish before task B starts
        # 2. Task C must finish before task D starts
        # 3. No two tasks can run simultaneously (resource constraint)
        
        # Precedence constraints
        model.Add(start['B'] >= start['A'] + duration['A'])
        model.Add(start['D'] >= start['C'] + duration['C'])
        
        # Resource constraint (simplified)
        intervals = []
        for task in tasks:
            end = model.NewIntVar(0, 25, f'end_{task}')
            model.Add(end == start[task] + duration[task])
            interval = model.NewIntervalVar(start[task], duration[task], end, f'interval_{task}')
            intervals.append(interval)
        
        model.AddNoOverlap(intervals)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify precedence constraints
        self.assertGreaterEqual(solver.Value(start['B']), 
                               solver.Value(start['A']) + duration['A'])
        self.assertGreaterEqual(solver.Value(start['D']), 
                               solver.Value(start['C']) + duration['C'])
```

### **Testing Complete Models**

```python
class TestCompleteModels(unittest.TestCase):
    """Test complete CP models end-to-end"""
    
    def test_employee_scheduling_model(self):
        """Test complete employee scheduling model"""
        model = cp_model.CpModel()
        
        # Model: Assign 4 employees to 3 shifts with constraints
        employees = ['Alice', 'Bob', 'Carol', 'David']
        shifts = [1, 2, 3]
        
        # Variables
        assign = {emp: model.NewIntVar(1, 3, f'assign_{emp}') for emp in employees}
        
        # Constraints
        # 1. Each employee works exactly one shift
        # 2. Each shift has 1-2 employees
        # 3. Alice and Bob cannot work same shift
        
        # Shift capacity constraints
        for shift in shifts:
            shift_employees = [assign[emp] for emp in employees]
            model.Add(sum(1 for emp in employees if assign[emp] == shift) >= 1)
            model.Add(sum(1 for emp in employees if assign[emp] == shift) <= 2)
        
        # Alice and Bob cannot work together
        model.Add(assign['Alice'] != assign['Bob'])
        
        # Objective: minimize total cost (example)
        cost = {1: 100, 2: 150, 3: 200}
        total_cost = sum(cost[solver.Value(assign[emp])] for emp in employees)
        model.Minimize(total_cost)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify all constraints satisfied
        assignments = {emp: solver.Value(assign[emp]) for emp in employees}
        
        # Check shift capacities
        shift_counts = {1: 0, 2: 0, 3: 0}
        for emp, shift in assignments.items():
            shift_counts[shift] += 1
        
        for shift in shifts:
            self.assertGreaterEqual(shift_counts[shift], 1)
            self.assertLessEqual(shift_counts[shift], 2)
        
        # Check Alice and Bob constraint
        self.assertNotEqual(assignments['Alice'], assignments['Bob'])
```

## Solution Validation

### **Automated Solution Checking**

```python
class SolutionValidator:
    """Validate CP solutions automatically"""
    
    def __init__(self, model, solver):
        self.model = model
        self.solver = solver
    
    def validate_constraints(self, solution):
        """Validate that all constraints are satisfied"""
        violations = []
        
        # Check each constraint type
        for constraint in self.get_constraints():
            if not self.check_constraint(constraint, solution):
                violations.append(f"Constraint violated: {constraint}")
        
        return violations
    
    def validate_objective(self, solution, expected_tolerance=1e-6):
        """Validate objective function calculation"""
        calculated_value = self.calculate_objective(solution)
        solver_value = self.solver.ObjectiveValue()
        
        if abs(calculated_value - solver_value) > expected_tolerance:
            return [f"Objective mismatch: calculated={calculated_value}, solver={solver_value}"]
        
        return []
    
    def validate_domains(self, solution):
        """Validate that all variables are within their domains"""
        violations = []
        
        for var_name, value in solution.items():
            var = self.get_variable(var_name)
            if not (var.Lb() <= value <= var.Ub()):
                violations.append(f"Variable {var_name} out of domain: {value} not in [{var.Lb()}, {var.Ub()}]")
        
        return violations
    
    def comprehensive_validation(self, solution):
        """Perform comprehensive solution validation"""
        all_violations = []
        
        all_violations.extend(self.validate_constraints(solution))
        all_violations.extend(self.validate_objective(solution))
        all_violations.extend(self.validate_domains(solution))
        
        return {
            'valid': len(all_violations) == 0,
            'violations': all_violations,
            'constraint_violations': len(self.validate_constraints(solution)),
            'objective_violations': len(self.validate_objective(solution)),
            'domain_violations': len(self.validate_domains(solution))
        }
```

### **Solution Quality Validation**

```python
class SolutionQualityValidator:
    """Validate solution quality and optimality"""
    
    def validate_optimality(self, solution, lower_bound, upper_bound):
        """Check if solution is within optimality bounds"""
        objective_value = solution.get('objective_value', float('inf'))
        
        if objective_value < lower_bound:
            return [f"Solution objective {objective_value} below lower bound {lower_bound}"]
        
        if objective_value > upper_bound:
            return [f"Solution objective {objective_value} above upper bound {upper_bound}"]
        
        return []
    
    def validate_feasibility(self, solution):
        """Check if solution is feasible"""
        # Check hard constraints
        hard_constraint_violations = self.check_hard_constraints(solution)
        
        if hard_constraint_violations:
            return [f"Hard constraint violations: {hard_constraint_violations}"]
        
        return []
    
    def validate_bounds(self, solution, known_bounds):
        """Validate solution against known bounds"""
        violations = []
        
        for constraint_name, (lower, upper) in known_bounds.items():
            value = solution.get(constraint_name, 0)
            if value < lower or value > upper:
                violations.append(f"{constraint_name}: {value} not in [{lower}, {upper}]")
        
        return violations
```

## Debugging Techniques

### **Constraint Relaxation Debugging**

```python
class ConstraintDebugger:
    """Debug CP models by relaxing constraints"""
    
    def __init__(self, model):
        self.model = model
        self.original_constraints = []
    
    def relax_constraints_incrementally(self, constraints):
        """Relax constraints one by one to find problematic ones"""
        results = {}
        
        for i, constraint in enumerate(constraints):
            # Create model without constraint i
            relaxed_model = self.create_relaxed_model(constraints, exclude_index=i)
            
            solver = cp_model.CpSolver()
            status = solver.Solve(relaxed_model)
            
            results[i] = {
                'constraint': constraint,
                'status': status,
                'feasible': status == cp_model.FEASIBLE
            }
        
        return results
    
    def find_minimal_unsatisfiable_set(self, constraints):
        """Find minimal set of constraints that make problem infeasible"""
        # Start with all constraints
        current_set = list(constraints)
        
        # Try removing constraints one by one
        for i in range(len(constraints)):
            test_set = current_set[:i] + current_set[i+1:]
            
            if self.is_feasible(test_set):
                # This constraint is not in minimal unsatisfiable set
                continue
            else:
                # This constraint is needed for infeasibility
                current_set = test_set
        
        return current_set
    
    def analyze_constraint_interactions(self, constraints):
        """Analyze how constraints interact with each other"""
        interaction_matrix = {}
        
        for i, constraint1 in enumerate(constraints):
            for j, constraint2 in enumerate(constraints):
                if i >= j:
                    continue
                
                # Test constraint pair
                pair_feasible = self.is_feasible([constraint1, constraint2])
                individual_feasible = (self.is_feasible([constraint1]) and 
                                     self.is_feasible([constraint2]))
                
                interaction_matrix[(i, j)] = {
                    'pair_feasible': pair_feasible,
                    'individual_feasible': individual_feasible,
                    'interaction': 'conflicting' if not pair_feasible and individual_feasible else 'compatible'
                }
        
        return interaction_matrix
```

### **Incremental Model Building**

```python
class IncrementalModelBuilder:
    """Build and test models incrementally"""
    
    def __init__(self):
        self.model = cp_model.CpModel()
        self.constraints = []
        self.variables = {}
    
    def add_variables(self, variable_definitions):
        """Add variables and test basic feasibility"""
        for name, definition in variable_definitions.items():
            var = self.model.NewIntVar(definition['lb'], definition['ub'], name)
            self.variables[name] = var
        
        # Test basic feasibility
        solver = cp_model.CpSolver()
        status = solver.Solve(self.model)
        
        return {
            'feasible': status == cp_model.FEASIBLE,
            'status': status,
            'variables_added': len(variable_definitions)
        }
    
    def add_constraints_incrementally(self, constraint_groups):
        """Add constraints in groups and test after each group"""
        results = []
        
        for group_name, constraints in constraint_groups.items():
            # Add constraints for this group
            for constraint in constraints:
                self.model.Add(constraint)
                self.constraints.append(constraint)
            
            # Test feasibility after adding group
            solver = cp_model.CpSolver()
            status = solver.Solve(self.model)
            
            results.append({
                'group': group_name,
                'constraints_added': len(constraints),
                'feasible': status == cp_model.FEASIBLE,
                'status': status
            })
        
        return results
    
    def test_constraint_necessity(self, constraint):
        """Test if a constraint is necessary for feasibility"""
        # Test with constraint
        with_constraint = self.test_feasibility([constraint])
        
        # Test without constraint
        without_constraint = self.test_feasibility([])
        
        return {
            'constraint': constraint,
            'with_constraint': with_constraint,
            'without_constraint': without_constraint,
            'necessary': not with_constraint and without_constraint
        }
```

### **Logging and Monitoring**

```python
class CPDebugLogger:
    """Log and monitor CP solving process"""
    
    def __init__(self, model, solver):
        self.model = model
        self.solver = solver
        self.log_entries = []
    
    def log_solving_progress(self):
        """Log solving progress and statistics"""
        stats = {
            'timestamp': time.time(),
            'branches': self.solver.NumBranches(),
            'conflicts': self.solver.NumConflicts(),
            'wall_time': self.solver.WallTime(),
            'objective_value': self.solver.ObjectiveValue() if self.solver.ObjectiveValue() else None
        }
        
        self.log_entries.append(stats)
        return stats
    
    def log_domain_reductions(self, variables):
        """Log domain reductions during solving"""
        reductions = {}
        
        for var_name, var in variables.items():
            current_domain_size = var.Ub() - var.Lb() + 1
            reductions[var_name] = {
                'domain_size': current_domain_size,
                'lower_bound': var.Lb(),
                'upper_bound': var.Ub()
            }
        
        return reductions
    
    def analyze_solving_performance(self):
        """Analyze solving performance from logs"""
        if not self.log_entries:
            return None
        
        return {
            'total_branches': self.log_entries[-1]['branches'],
            'total_conflicts': self.log_entries[-1]['conflicts'],
            'total_time': self.log_entries[-1]['wall_time'],
            'branches_per_second': self.log_entries[-1]['branches'] / max(self.log_entries[-1]['wall_time'], 0.001),
            'conflicts_per_second': self.log_entries[-1]['conflicts'] / max(self.log_entries[-1]['wall_time'], 0.001)
        }
```

## Test Data Generation

### **Minimal Test Instances**

```python
class MinimalTestGenerator:
    """Generate minimal test instances for CP models"""
    
    def generate_minimal_feasible_instance(self, problem_type, size=3):
        """Generate minimal feasible instance"""
        if problem_type == 'assignment':
            return self.generate_minimal_assignment(size)
        elif problem_type == 'scheduling':
            return self.generate_minimal_scheduling(size)
        elif problem_type == 'routing':
            return self.generate_minimal_routing(size)
        else:
            raise ValueError(f"Unknown problem type: {problem_type}")
    
    def generate_minimal_assignment(self, n_employees=3):
        """Generate minimal employee assignment instance"""
        return {
            'employees': [f'emp_{i}' for i in range(n_employees)],
            'projects': [f'proj_{i}' for i in range(n_employees)],
            'capacities': {f'proj_{i}': 1 for i in range(n_employees)},
            'preferences': {(f'emp_{i}', f'proj_{j}'): 1 for i in range(n_employees) for j in range(n_employees)}
        }
    
    def generate_minimal_scheduling(self, n_tasks=3):
        """Generate minimal task scheduling instance"""
        return {
            'tasks': [f'task_{i}' for i in range(n_tasks)],
            'durations': {f'task_{i}': i + 1 for i in range(n_tasks)},
            'deadlines': {f'task_{i}': (i + 1) * 2 for i in range(n_tasks)},
            'precedences': [(f'task_{i}', f'task_{i+1}') for i in range(n_tasks-1)]
        }
    
    def generate_boundary_cases(self, problem_type):
        """Generate boundary cases for testing"""
        boundary_cases = []
        
        if problem_type == 'assignment':
            # Empty assignment
            boundary_cases.append({
                'employees': [],
                'projects': [1, 2, 3],
                'capacities': {1: 1, 2: 1, 3: 1}
            })
            
            # Single employee, multiple projects
            boundary_cases.append({
                'employees': ['emp_1'],
                'projects': [1, 2, 3],
                'capacities': {1: 1, 2: 1, 3: 1}
            })
        
        return boundary_cases
```

### **Known Solution Generation**

```python
class KnownSolutionGenerator:
    """Generate test cases with known solutions"""
    
    def generate_sudoku_test_cases(self):
        """Generate Sudoku test cases with known solutions"""
        # Easy Sudoku (few given numbers)
        easy_sudoku = {
            'given': {
                (0, 0): 1, (0, 4): 2, (0, 8): 3,
                (4, 0): 4, (4, 4): 5, (4, 8): 6,
                (8, 0): 7, (8, 4): 8, (8, 8): 9
            },
            'expected_solution': self.generate_sudoku_solution()
        }
        
        # Hard Sudoku (more given numbers)
        hard_sudoku = {
            'given': {
                (0, 0): 1, (0, 1): 2, (0, 2): 3,
                (1, 0): 4, (1, 1): 5, (1, 2): 6,
                (2, 0): 7, (2, 1): 8, (2, 2): 9
            },
            'expected_solution': self.generate_sudoku_solution()
        }
        
        return [easy_sudoku, hard_sudoku]
    
    def generate_assignment_test_cases(self):
        """Generate assignment test cases with known optimal solutions"""
        # Perfect matching case
        perfect_matching = {
            'employees': ['A', 'B', 'C'],
            'projects': [1, 2, 3],
            'preferences': {
                ('A', 1): 10, ('A', 2): 5, ('A', 3): 1,
                ('B', 1): 5, ('B', 2): 10, ('B', 3): 1,
                ('C', 1): 1, ('C', 2): 1, ('C', 3): 10
            },
            'expected_assignment': {'A': 1, 'B': 2, 'C': 3},
            'expected_value': 30
        }
        
        return [perfect_matching]
```

## Regression Testing

### **Model Version Control**

```python
class ModelVersionControl:
    """Track and test model changes over time"""
    
    def __init__(self):
        self.model_versions = {}
        self.test_results = {}
    
    def save_model_version(self, version_id, model, metadata=None):
        """Save a version of the model"""
        self.model_versions[version_id] = {
            'model': model,
            'metadata': metadata or {},
            'timestamp': time.time()
        }
    
    def run_regression_tests(self, current_version, baseline_version):
        """Run regression tests comparing two model versions"""
        current_model = self.model_versions[current_version]['model']
        baseline_model = self.model_versions[baseline_version]['model']
        
        # Test same instances on both versions
        test_instances = self.get_regression_test_instances()
        
        results = {
            'current_version': current_version,
            'baseline_version': baseline_version,
            'test_instances': len(test_instances),
            'performance_comparison': {},
            'solution_quality_comparison': {}
        }
        
        for instance_id, instance in test_instances.items():
            # Test current version
            current_result = self.test_model_on_instance(current_model, instance)
            
            # Test baseline version
            baseline_result = self.test_model_on_instance(baseline_model, instance)
            
            # Compare results
            results['performance_comparison'][instance_id] = {
                'current_time': current_result['solve_time'],
                'baseline_time': baseline_result['solve_time'],
                'time_improvement': baseline_result['solve_time'] - current_result['solve_time']
            }
            
            results['solution_quality_comparison'][instance_id] = {
                'current_value': current_result['objective_value'],
                'baseline_value': baseline_result['objective_value'],
                'quality_change': current_result['objective_value'] - baseline_result['objective_value']
            }
        
        return results
    
    def detect_performance_regression(self, regression_results, threshold=0.1):
        """Detect significant performance regressions"""
        regressions = []
        
        for instance_id, perf in regression_results['performance_comparison'].items():
            if perf['time_improvement'] < -threshold * perf['baseline_time']:
                regressions.append({
                    'instance': instance_id,
                    'type': 'performance_regression',
                    'current_time': perf['current_time'],
                    'baseline_time': perf['baseline_time'],
                    'degradation': abs(perf['time_improvement'])
                })
        
        return regressions
```

### **Solution Regression Testing**

```python
class SolutionRegressionTester:
    """Test that solutions remain valid across model changes"""
    
    def __init__(self):
        self.baseline_solutions = {}
        self.current_solutions = {}
    
    def save_baseline_solution(self, instance_id, solution):
        """Save a baseline solution for regression testing"""
        self.baseline_solutions[instance_id] = {
            'solution': solution,
            'timestamp': time.time()
        }
    
    def test_solution_compatibility(self, instance_id, new_solution):
        """Test if new solution is compatible with baseline"""
        if instance_id not in self.baseline_solutions:
            return {'compatible': True, 'reason': 'No baseline available'}
        
        baseline = self.baseline_solutions[instance_id]['solution']
        
        # Check if solutions are identical
        if new_solution == baseline:
            return {'compatible': True, 'reason': 'Identical solutions'}
        
        # Check if new solution is better
        if self.is_solution_better(new_solution, baseline):
            return {'compatible': True, 'reason': 'Improved solution'}
        
        # Check if new solution is worse but still valid
        if self.is_solution_valid(new_solution) and not self.is_solution_better(baseline, new_solution):
            return {'compatible': True, 'reason': 'Equivalent solution'}
        
        return {'compatible': False, 'reason': 'Solution degraded'}
    
    def is_solution_better(self, solution1, solution2):
        """Compare two solutions for quality"""
        # Implement solution comparison logic
        return solution1.get('objective_value', float('inf')) < solution2.get('objective_value', float('inf'))
```

## Performance Testing

### **Scalability Testing**

```python
class ScalabilityTester:
    """Test model performance across different problem sizes"""
    
    def __init__(self):
        self.performance_data = {}
    
    def test_scalability(self, model_factory, size_range):
        """Test model performance across different sizes"""
        results = {}
        
        for size in size_range:
            # Create model of given size
            model = model_factory(size)
            
            # Measure performance
            start_time = time.time()
            solver = cp_model.CpSolver()
            status = solver.Solve(model)
            solve_time = time.time() - start_time
            
            results[size] = {
                'size': size,
                'solve_time': solve_time,
                'status': status,
                'branches': solver.NumBranches(),
                'conflicts': solver.NumConflicts(),
                'memory_usage': self.get_memory_usage()
            }
        
        return results
    
    def analyze_scalability_trends(self, performance_data):
        """Analyze scalability trends from performance data"""
        sizes = sorted(performance_data.keys())
        times = [performance_data[size]['solve_time'] for size in sizes]
        
        # Calculate growth rates
        growth_rates = []
        for i in range(1, len(times)):
            growth_rate = times[i] / times[i-1] if times[i-1] > 0 else float('inf')
            growth_rates.append(growth_rate)
        
        return {
            'sizes': sizes,
            'times': times,
            'growth_rates': growth_rates,
            'average_growth_rate': sum(growth_rates) / len(growth_rates) if growth_rates else 0,
            'scalability_class': self.classify_scalability(growth_rates)
        }
    
    def classify_scalability(self, growth_rates):
        """Classify scalability based on growth rates"""
        avg_growth = sum(growth_rates) / len(growth_rates) if growth_rates else 1
        
        if avg_growth < 1.5:
            return 'excellent'
        elif avg_growth < 2.0:
            return 'good'
        elif avg_growth < 3.0:
            return 'fair'
        else:
            return 'poor'
```

## Worked Examples

### **Example 1: Testing Employee Assignment Model**

```python
class TestEmployeeAssignment(unittest.TestCase):
    """Comprehensive testing of employee assignment model"""
    
    def setUp(self):
        """Set up test fixtures"""
        self.employees = ['Alice', 'Bob', 'Carol', 'David']
        self.projects = [1, 2, 3]
        self.capacities = {1: 2, 2: 2, 3: 2}
        self.preferences = {
            ('Alice', 1): 10, ('Alice', 2): 5, ('Alice', 3): 1,
            ('Bob', 1): 5, ('Bob', 2): 10, ('Bob', 3): 1,
            ('Carol', 1): 1, ('Carol', 2): 5, ('Carol', 3): 10,
            ('David', 1): 5, ('David', 2): 1, ('David', 3): 10
        }
    
    def test_basic_feasibility(self):
        """Test that model is feasible with basic constraints"""
        model = self.create_basic_model()
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
    
    def test_capacity_constraints(self):
        """Test that capacity constraints are enforced"""
        model = self.create_model_with_capacities()
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify capacity constraints
        solution = self.extract_solution(solver)
        project_counts = {1: 0, 2: 0, 3: 0}
        
        for emp, project in solution.items():
            project_counts[project] += 1
        
        for project in self.projects:
            self.assertLessEqual(project_counts[project], self.capacities[project])
    
    def test_preference_optimization(self):
        """Test that preferences are properly optimized"""
        model = self.create_model_with_preferences()
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify solution quality
        solution = self.extract_solution(solver)
        total_preference = sum(self.preferences[(emp, project)] 
                             for emp, project in solution.items())
        
        # Should be reasonably high (exact optimality not guaranteed)
        self.assertGreater(total_preference, 20)
    
    def test_infeasible_scenario(self):
        """Test that infeasible scenarios are detected"""
        # Create infeasible scenario: too many employees for projects
        model = cp_model.CpModel()
        
        # 5 employees, 2 projects with capacity 1 each
        employees = ['A', 'B', 'C', 'D', 'E']
        projects = [1, 2]
        
        assign = {emp: model.NewIntVar(1, 2, f'assign_{emp}') for emp in employees}
        
        # Capacity constraints
        for project in projects:
            model.Add(sum(1 for emp in employees if assign[emp] == project) <= 1)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.INFEASIBLE)
    
    def create_basic_model(self):
        """Create basic model for testing"""
        model = cp_model.CpModel()
        
        assign = {emp: model.NewIntVar(1, 3, f'assign_{emp}') for emp in self.employees}
        
        # Basic constraint: each employee assigned to one project
        # (Domain constraint handles this)
        
        return model
    
    def create_model_with_capacities(self):
        """Create model with capacity constraints"""
        model = cp_model.CpModel()
        
        assign = {emp: model.NewIntVar(1, 3, f'assign_{emp}') for emp in self.employees}
        
        # Capacity constraints
        for project in self.projects:
            model.Add(sum(1 for emp in self.employees if assign[emp] == project) <= self.capacities[project])
        
        return model
    
    def create_model_with_preferences(self):
        """Create model with preference optimization"""
        model = cp_model.CpModel()
        
        assign = {emp: model.NewIntVar(1, 3, f'assign_{emp}') for emp in self.employees}
        
        # Capacity constraints
        for project in self.projects:
            model.Add(sum(1 for emp in self.employees if assign[emp] == project) <= self.capacities[project])
        
        # Objective: maximize total preference
        total_preference = sum(
            self.preferences[(emp, project)] * (assign[emp] == project)
            for emp in self.employees for project in self.projects
        )
        model.Maximize(total_preference)
        
        return model
    
    def extract_solution(self, solver):
        """Extract solution from solver"""
        solution = {}
        for emp in self.employees:
            solution[emp] = solver.Value(assign[emp])
        return solution
```

### **Example 2: Testing Scheduling Model**

```python
class TestSchedulingModel(unittest.TestCase):
    """Test scheduling model with complex constraints"""
    
    def test_precedence_constraints(self):
        """Test that precedence constraints are enforced"""
        model = cp_model.CpModel()
        
        tasks = ['A', 'B', 'C']
        start = {task: model.NewIntVar(0, 20, f'start_{task}') for task in tasks}
        duration = {'A': 3, 'B': 2, 'C': 4}
        
        # Precedence: A -> B -> C
        model.Add(start['B'] >= start['A'] + duration['A'])
        model.Add(start['C'] >= start['B'] + duration['B'])
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify precedence
        self.assertGreaterEqual(solver.Value(start['B']), 
                               solver.Value(start['A']) + duration['A'])
        self.assertGreaterEqual(solver.Value(start['C']), 
                               solver.Value(start['B']) + duration['B'])
    
    def test_resource_constraints(self):
        """Test resource capacity constraints"""
        model = cp_model.CpModel()
        
        tasks = ['A', 'B', 'C']
        start = {task: model.NewIntVar(0, 20, f'start_{task}') for task in tasks}
        duration = {'A': 3, 'B': 2, 'C': 4}
        resource_usage = {'A': 2, 'B': 1, 'C': 2}
        capacity = 3
        
        # Create intervals
        intervals = []
        for task in tasks:
            end = model.NewIntVar(0, 25, f'end_{task}')
            model.Add(end == start[task] + duration[task])
            interval = model.NewIntervalVar(start[task], duration[task], end, f'interval_{task}')
            intervals.append(interval)
        
        # Resource constraint
        model.AddCumulative(intervals, [resource_usage[task] for task in tasks], capacity)
        
        solver = cp_model.CpSolver()
        status = solver.Solve(model)
        
        self.assertEqual(status, cp_model.FEASIBLE)
        
        # Verify resource usage
        for t in range(25):
            usage = 0
            for task in tasks:
                task_start = solver.Value(start[task])
                task_end = task_start + duration[task]
                if task_start <= t < task_end:
                    usage += resource_usage[task]
            self.assertLessEqual(usage, capacity)
```

## Testing Checklist

Use this comprehensive checklist to ensure thorough testing:

### **Unit Testing Checklist**
- [ ] Test each constraint type individually
- [ ] Test constraint propagation behavior
- [ ] Test domain reduction
- [ ] Test boundary conditions
- [ ] Test infeasible scenarios
- [ ] Test constraint interactions

### **Integration Testing Checklist**
- [ ] Test complete model feasibility
- [ ] Test constraint interactions
- [ ] Test objective function
- [ ] Test solution quality
- [ ] Test performance requirements

### **Validation Checklist**
- [ ] Verify all constraints are satisfied
- [ ] Check objective function calculation
- [ ] Validate variable domains
- [ ] Test solution quality
- [ ] Verify feasibility

### **Debugging Checklist**
- [ ] Test constraint relaxation
- [ ] Find minimal unsatisfiable sets
- [ ] Analyze constraint interactions
- [ ] Test incremental model building
- [ ] Monitor solving progress

### **Regression Testing Checklist**
- [ ] Test model changes
- [ ] Compare performance
- [ ] Validate solution compatibility
- [ ] Test scalability
- [ ] Monitor quality metrics

## Summary

Comprehensive testing of CP models requires:

1. **Unit Testing:** Test individual constraints and components
2. **Integration Testing:** Test complete models and interactions
3. **Validation:** Verify solution correctness and quality
4. **Debugging:** Use systematic approaches to find problems
5. **Regression Testing:** Ensure changes don't break existing functionality

The key is to test at multiple levels, from individual constraints to complete models, and to use both automated validation and manual inspection to ensure correctness.

---

**Next Steps:** Once your model is tested and validated, use the [Scalability and Production Guide](scalability-production.md) to optimize performance and prepare for production deployment.
