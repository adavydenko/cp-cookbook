# Basic Concepts: Foundation of Constraint Programming

This guide covers the fundamental concepts every constraint programming student must understand before tackling complex problems.

## 🎯 Core Concepts

### 1. Variables

Variables represent the unknowns in your problem that the solver needs to determine values for.

#### **Types of Variables**

**Integer Variables**
```python
# OR-Tools example
age = model.NewIntVar(0, 120, 'age')
num_workers = model.NewIntVar(1, 100, 'workers')
```
- Used for counting, indexing, quantities
- Domain: finite set of integers
- Examples: number of items, time slots, resource amounts

**Boolean Variables**
```python
# OR-Tools example
is_selected = model.NewBoolVar('selected')
task_assigned = model.NewBoolVar('task_1_assigned')
```
- Used for yes/no decisions
- Domain: {0, 1} or {True, False}
- Examples: selection decisions, on/off states

**Set Variables** (solver-dependent)
```python
# Conceptual example
selected_items = SetVariable(universe={1,2,3,4,5})
```
- Used for subset selection
- Domain: subsets of a universe set
- Examples: selecting team members, choosing features

#### **Variable Domains**

The domain defines what values a variable can take:
```python
# Explicit domain
day_of_week = model.NewIntVarFromDomain(
    cp_model.Domain.FromValues([1,2,3,4,5,6,7]), 'day')

# Range domain  
temperature = model.NewIntVar(-20, 50, 'temp')

# Large sparse domain
prime_numbers = model.NewIntVarFromDomain(
    cp_model.Domain.FromValues([2,3,5,7,11,13,17,19]), 'prime')
```

### 2. Constraints

Constraints define the relationships between variables that must be satisfied.

#### **Basic Constraint Types**

**Equality Constraints**
```python
# Variables must be equal
model.Add(x == y)
model.Add(total == sum_of_parts)
```

**Inequality Constraints**
```python
# Ordering relationships
model.Add(start_time < end_time)
model.Add(capacity >= demand)
model.Add(budget <= available_funds)
```

**Arithmetic Constraints**
```python
# Linear combinations
model.Add(2*x + 3*y <= 100)
model.Add(x + y + z == total)
model.Add(profit == revenue - costs)
```

**Logical Constraints**
```python
# Implications and logical relationships
model.AddImplication(task_1_done, task_2_can_start)
model.AddBoolOr([option_a, option_b, option_c])  # At least one true
model.AddBoolAnd([req_1, req_2, req_3])         # All must be true
```

#### **Global Constraints**

**AllDifferent**: All variables must have different values
```python
# Example: N-Queens problem
queens = [model.NewIntVar(0, n-1, f'queen_{i}') for i in range(n)]
model.AddAllDifferent(queens)
```

**Sum/Count Constraints**
```python
# Total constraint
model.Add(sum(assignment_vars) == total_assignments)

# Counting constraint  
model.Add(cp_model.LinearExpr.Sum([
    assignment[i] for i in range(n)]) <= capacity)
```

### 3. Problem Structure

#### **Constraint Satisfaction Problem (CSP)**
Find any solution that satisfies all constraints.

```python
# Example: Sudoku solver
def solve_sudoku():
    model = cp_model.CpModel()
    
    # Variables: 9x9 grid
    grid = {}
    for i in range(9):
        for j in range(9):
            grid[(i,j)] = model.NewIntVar(1, 9, f'cell_{i}_{j}')
    
    # Constraints: rows, columns, boxes all different
    for i in range(9):
        model.AddAllDifferent([grid[(i,j)] for j in range(9)])  # Rows
        model.AddAllDifferent([grid[(j,i)] for j in range(9)])  # Columns
    
    # Box constraints (3x3 subgrids)
    for box_row in range(3):
        for box_col in range(3):
            box_vars = []
            for i in range(3):
                for j in range(3):
                    box_vars.append(grid[(box_row*3+i, box_col*3+j)])
            model.AddAllDifferent(box_vars)
    
    # Solve
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    return status, grid, solver
```

#### **Manual Implementation: Why We Need CP Frameworks**

To appreciate the power of constraint programming frameworks, let's see what the same Sudoku solver looks like implemented "from scratch" without any CP tools:

```python
# Manual Sudoku solver - implementing everything ourselves!
class ManualSudokuSolver:
    def __init__(self):
        self.grid = [[0 for _ in range(9)] for _ in range(9)]
        self.calls = 0  # Track recursive calls
        
    def is_valid_placement(self, grid, row, col, num):
        """Check if placing num at (row, col) violates any constraints"""
        
        # Check row constraint: no duplicate in row
        for j in range(9):
            if grid[row][j] == num:
                return False
        
        # Check column constraint: no duplicate in column  
        for i in range(9):
            if grid[i][col] == num:
                return False
        
        # Check 3x3 box constraint: no duplicate in box
        box_row = (row // 3) * 3
        box_col = (col // 3) * 3
        for i in range(box_row, box_row + 3):
            for j in range(box_col, box_col + 3):
                if grid[i][j] == num:
                    return False
        
        return True
    
    def find_empty_cell(self, grid):
        """Find next empty cell (naive approach - no variable ordering heuristics)"""
        for i in range(9):
            for j in range(9):
                if grid[i][j] == 0:
                    return i, j
        return None, None
    
    def solve_backtrack(self, grid):
        """Manual backtracking search - implementing our own search strategy"""
        self.calls += 1
        
        # Find empty cell
        row, col = self.find_empty_cell(grid)
        if row is None:
            return True  # All cells filled - solution found!
        
        # Try each value 1-9 (no value ordering heuristics)
        for num in range(1, 10):
            # Manual constraint checking
            if self.is_valid_placement(grid, row, col, num):
                # Make assignment
                grid[row][col] = num
                
                # Recursively solve rest
                if self.solve_backtrack(grid):
                    return True
                
                # Backtrack - undo assignment
                grid[row][col] = 0
        
        return False  # No solution found from this state
    
    def solve(self, initial_grid):
        """Solve Sudoku manually - lots of work!"""
        # Copy initial grid
        for i in range(9):
            for j in range(9):
                self.grid[i][j] = initial_grid[i][j]
        
        print("Solving manually with basic backtracking...")
        success = self.solve_backtrack(self.grid)
        print(f"Manual solver made {self.calls} recursive calls")
        
        return success, self.grid

# Compare the two approaches
def compare_sudoku_solvers():
    # Sample Sudoku puzzle (0 = empty)
    puzzle = [
        [5, 3, 0, 0, 7, 0, 0, 0, 0],
        [6, 0, 0, 1, 9, 5, 0, 0, 0],
        [0, 9, 8, 0, 0, 0, 0, 6, 0],
        [8, 0, 0, 0, 6, 0, 0, 0, 3],
        [4, 0, 0, 8, 0, 3, 0, 0, 1],
        [7, 0, 0, 0, 2, 0, 0, 0, 6],
        [0, 6, 0, 0, 0, 0, 2, 8, 0],
        [0, 0, 0, 4, 1, 9, 0, 0, 5],
        [0, 0, 0, 0, 8, 0, 0, 7, 9]
    ]
    
    print("=== MANUAL IMPLEMENTATION ===")
    manual_solver = ManualSudokuSolver()
    import time
    start = time.time()
    manual_success, manual_grid = manual_solver.solve(puzzle)
    manual_time = time.time() - start
    print(f"Manual approach: {manual_success}, Time: {manual_time:.4f}s")
    
    print("\n=== CP FRAMEWORK (OR-Tools) ===")
    start = time.time()
    # [Previous OR-Tools implementation would go here]
    framework_time = time.time() - start
    print(f"CP Framework: Much cleaner code, built-in optimizations!")
    print(f"Framework benefits:")
    print(f"  - Automatic constraint propagation")
    print(f"  - Sophisticated variable/value ordering")
    print(f"  - Optimized data structures")
    print(f"  - Clean, readable code")
    print(f"  - Easy to modify and extend")

# Key insights from manual implementation:
"""
Manual Implementation Challenges:
1. **Explicit Constraint Checking**: Must manually check all constraint violations
2. **Basic Search Strategy**: Simple backtracking without sophisticated heuristics  
3. **No Constraint Propagation**: No automatic domain reduction
4. **Code Complexity**: Lots of bookkeeping and error-prone logic
5. **Hard to Extend**: Adding new constraints requires rewriting logic
6. **Performance**: No optimizations like constraint propagation

CP Framework Benefits:
1. **Automatic Constraint Handling**: Framework handles constraint checking
2. **Advanced Search**: Built-in variable ordering, value selection heuristics
3. **Constraint Propagation**: Automatic domain reduction speeds up search
4. **Clean Code**: Focus on problem modeling, not implementation details
5. **Easy Extensions**: Add new constraints with simple method calls
6. **Optimized Performance**: Years of algorithmic improvements built-in
"""
```

**Key Takeaway**: The manual implementation shows why constraint programming frameworks exist! They handle all the complex search logic, constraint checking, and optimizations automatically, letting you focus on modeling your problem clearly.

#### **Constraint Optimization Problem (COP)**
Find the best solution according to an objective function.

```python
# Example: Minimize cost assignment
def solve_assignment():
    model = cp_model.CpModel()
    
    # Variables: assignment matrix
    assignment = {}
    for worker in range(num_workers):
        for task in range(num_tasks):
            assignment[(worker,task)] = model.NewBoolVar(f'assign_{worker}_{task}')
    
    # Constraints: each task assigned to exactly one worker
    for task in range(num_tasks):
        model.Add(sum(assignment[(worker,task)] 
                     for worker in range(num_workers)) == 1)
    
    # Constraints: each worker gets at most one task
    for worker in range(num_workers):
        model.Add(sum(assignment[(worker,task)] 
                     for task in range(num_tasks)) <= 1)
    
    # Objective: minimize total cost
    total_cost = sum(cost[worker][task] * assignment[(worker,task)]
                    for worker in range(num_workers)
                    for task in range(num_tasks))
    model.Minimize(total_cost)
    
    # Solve
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    return status, assignment, solver
```

### 4. Solution Process

#### **Search and Propagation**

**Constraint Propagation**
- Reduces variable domains by enforcing constraints
- Removes impossible values automatically
- Continues until no more reductions possible

**Search (Backtracking)**
- Choose variable and value
- If constraint violation, backtrack
- If all variables assigned, solution found

```python
# Example of search behavior
"""
Step 1: Propagation reduces domains
  x ∈ {1,2,3}, y ∈ {1,2,3}, x ≠ y
  → No immediate reduction

Step 2: Choose x = 1
  → Propagation: y ∈ {2,3}

Step 3: Choose y = 2  
  → Solution found: x=1, y=2

Alternative: Choose y = 3
  → Solution found: x=1, y=3
"""
```

#### **Solution Quality**

**Feasible Solution**: Satisfies all constraints
```python
# Check if solution is feasible
def validate_solution(assignment, constraints):
    for constraint in constraints:
        if not constraint.is_satisfied(assignment):
            return False
    return True
```

**Optimal Solution**: Best feasible solution for optimization problems
```python
# In OR-Tools, solver finds optimal solution automatically
solver = cp_model.CpSolver()
status = solver.Solve(model)

if status == cp_model.OPTIMAL:
    print(f"Optimal cost: {solver.ObjectiveValue()}")
elif status == cp_model.FEASIBLE:
    print(f"Feasible cost: {solver.ObjectiveValue()}")
```

## 🔧 Practical Modeling Tips

### **Variable Design**
1. **Choose appropriate domains**: Smaller domains = faster solving
2. **Use Boolean variables for decisions**: Clear yes/no choices
3. **Consider auxiliary variables**: Sometimes helpful for complex constraints

### **Constraint Design**
1. **State all requirements explicitly**: Don't assume solver "knows"
2. **Use global constraints when possible**: More efficient than decomposition
3. **Add redundant constraints carefully**: Can help or hurt performance

### **Common Patterns**

**Selection Pattern**
```python
# Select k items from n options
items = [model.NewBoolVar(f'item_{i}') for i in range(n)]
model.Add(sum(items) == k)
```

**If-Then Pattern**
```python
# If condition then consequence
model.AddImplication(condition_var, consequence_var)
# OR using reification
model.Add(consequence_var >= condition_var)
```

**Either-Or Pattern**
```python
# Exactly one of several options
options = [model.NewBoolVar(f'option_{i}') for i in range(n)]
model.Add(sum(options) == 1)
```

## 🎓 Practice Problems

### **Problem 1: Meeting Scheduling**
Schedule 3 meetings in 4 time slots, no conflicts.

```python
def schedule_meetings():
    model = cp_model.CpModel()
    
    # Variables: time slot for each meeting
    meetings = [model.NewIntVar(1, 4, f'meeting_{i}') for i in range(3)]
    
    # Constraint: all meetings at different times
    model.AddAllDifferent(meetings)
    
    # Solve
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        for i, meeting in enumerate(meetings):
            print(f"Meeting {i+1}: Time slot {solver.Value(meeting)}")
```

### **Problem 2: Budget Allocation**
Allocate budget across 3 projects, minimize waste.

```python
def allocate_budget():
    model = cp_model.CpModel()
    budget = 1000
    min_amounts = [100, 150, 200]
    max_amounts = [300, 400, 500]
    
    # Variables: amount allocated to each project
    allocation = [model.NewIntVar(min_amounts[i], max_amounts[i], f'project_{i}') 
                  for i in range(3)]
    
    # Constraint: don't exceed budget
    model.Add(sum(allocation) <= budget)
    
    # Objective: maximize total allocation (minimize waste)
    model.Maximize(sum(allocation))
    
    # Solve
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    
    if status == cp_model.OPTIMAL:
        total_allocated = sum(solver.Value(allocation[i]) for i in range(3))
        waste = budget - total_allocated
        print(f"Total allocated: {total_allocated}, Waste: {waste}")
```

## 🚀 Next Steps

Once you master these basics:
1. **Study constraint types** in detail
2. **Learn modeling patterns** for common problems
3. **Practice with search strategies** and optimization
4. **Tackle real-world problems** from the collection

Remember: **Start simple, validate understanding, then add complexity!**
