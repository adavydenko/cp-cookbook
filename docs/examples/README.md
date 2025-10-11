# Practical Examples: Learning Through Implementation

This section provides complete, runnable examples that demonstrate key constraint programming concepts and techniques. Each example includes problem description, mathematical formulation, implementation, and analysis.

## 📚 Example Categories

### **Basic Examples** (Foundation Level)
1. [Magic Square](magic-square.md) - AllDifferent constraints and arithmetic
2. [N-Queens](n-queens.md) - Classic CSP with multiple constraint types
3. [Graph Coloring](graph-coloring.md) - Basic graph constraints
4. [Simple Scheduling](simple-scheduling.md) - Resource allocation and time constraints

### **Intermediate Examples** (Building Blocks Level)
1. [Vehicle Routing](vehicle-routing.md) - Circuit constraints and optimization
2. [Shift Scheduling](shift-scheduling.md) - Complex scheduling with preferences
3. [Bin Packing](bin-packing.md) - Resource allocation optimization
4. [Course Timetabling](course-timetabling.md) - Multi-dimensional scheduling

### **Advanced Examples** (Real-World Level)
1. [Supply Chain Optimization](supply-chain.md) - Large-scale network optimization
2. [Workforce Planning](workforce-planning.md) - Multi-period resource allocation
3. [Portfolio Optimization](portfolio-optimization.md) - Financial optimization with constraints
4. [Smart Grid Management](smart-grid.md) - Real-time resource coordination

### **Research Examples** (Cutting-Edge Level)
1. [Quantum Circuit Optimization](quantum-circuits.md) - Quantum constraint programming
2. [Neural Architecture Search](neural-architecture.md) - AI-driven constraint solving
3. [Dynamic Supply Networks](dynamic-networks.md) - Time-evolving constraints
4. [Multi-Agent Coordination](multi-agent.md) - Distributed constraint satisfaction

## 🎯 Complete Example: N-Queens Problem

### **Problem Description**
Place N queens on an N×N chessboard such that no two queens attack each other.

### **Mathematical Formulation**
- **Variables**: queen[i] = column position of queen in row i (i = 1..N)
- **Domain**: queen[i] ∈ {1, 2, ..., N}
- **Constraints**:
  - No two queens in same column: ∀i≠j: queen[i] ≠ queen[j]
  - No two queens on same diagonal: ∀i≠j: |queen[i] - queen[j]| ≠ |i - j|

### **Complete Implementation**

This comprehensive N-Queens solver demonstrates constraint programming techniques including variable creation, constraint modeling, symmetry breaking, and solution analysis. It provides multiple solving strategies and includes visualization capabilities for educational purposes.

```python
"""
N-Queens Problem: Complete Implementation with Multiple Solution Approaches
"""

from ortools.sat.python import cp_model
import matplotlib.pyplot as plt
import numpy as np

class NQueensCompleteSolver:
    def __init__(self, n):
        self.n = n
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.queens = []
        self.solutions = []
        
    def create_variables(self):
        """Create decision variables for queen positions"""
        self.queens = [
            self.model.NewIntVar(0, self.n - 1, f'queen_{i}')
            for i in range(self.n)
        ]
        
    def add_constraints(self):
        """Add all constraints for N-Queens problem"""
        # Constraint 1: All queens in different columns
        self.model.AddAllDifferent(self.queens)
        
        # Constraint 2: No two queens on same diagonal
        for i in range(self.n):
            for j in range(i + 1, self.n):
                # Positive diagonal: queen[i] - i ≠ queen[j] - j
                self.model.Add(self.queens[i] - i != self.queens[j] - j)
                
                # Negative diagonal: queen[i] + i ≠ queen[j] + j
                self.model.Add(self.queens[i] + i != self.queens[j] + j)
    
    def solve_single_solution(self):
        """Find one solution to N-Queens"""
        self.create_variables()
        self.add_constraints()
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL or status == cp_model.FEASIBLE:
            solution = [self.solver.Value(self.queens[i]) for i in range(self.n)]
            return solution
        else:
            return None
    
    def solve_all_solutions(self):
        """Find all solutions to N-Queens"""
        self.create_variables()
        self.add_constraints()
        
        # Create solution collector
        solution_printer = NQueensSolutionPrinter(self.queens)
        
        # Find all solutions
        self.solver.SearchForAllSolutions(self.model, solution_printer)
        
        return solution_printer.solutions
    
    def solve_with_symmetry_breaking(self):
        """Solve with symmetry breaking constraints"""
        self.create_variables()
        self.add_constraints()
        
        # Symmetry breaking: fix first queen position
        if self.n > 1:
            self.model.Add(self.queens[0] < self.n // 2)
        
        # Additional symmetry breaking: order first two queens
        if self.n > 2:
            self.model.Add(self.queens[0] < self.queens[1])
        
        status = self.solver.Solve(self.model)
        
        if status == cp_model.OPTIMAL or status == cp_model.FEASIBLE:
            return [self.solver.Value(self.queens[i]) for i in range(self.n)]
        else:
            return None
    
    def analyze_solution_space(self):
        """Analyze the solution space structure"""
        all_solutions = self.solve_all_solutions()
        
        analysis = {
            'total_solutions': len(all_solutions),
            'unique_patterns': self._count_unique_patterns(all_solutions),
            'symmetry_factor': len(all_solutions) // max(1, self._count_fundamental_solutions(all_solutions))
        }
        
        return analysis
    
    def _count_unique_patterns(self, solutions):
        """Count solutions that are truly unique (considering symmetries)"""
        unique_patterns = set()
        for solution in solutions:
            # Normalize solution by applying all symmetries and taking lexicographically smallest
            normalized = self._normalize_solution(solution)
            unique_patterns.add(tuple(normalized))
        return len(unique_patterns)
    
    def _normalize_solution(self, solution):
        """Apply all 8 symmetries and return lexicographically smallest"""
        transformations = []
        
        # Original
        transformations.append(solution)
        
        # Rotate 90°, 180°, 270°
        for rotation in [1, 2, 3]:
            transformations.append(self._rotate_solution(solution, rotation))
        
        # Reflect horizontally, vertically, and both diagonals
        transformations.append(self._reflect_horizontal(solution))
        transformations.append(self._reflect_vertical(solution))
        transformations.append(self._reflect_diagonal1(solution))
        transformations.append(self._reflect_diagonal2(solution))
        
        # Return lexicographically smallest
        return min(transformations)
    
    def visualize_solution(self, solution):
        """Visualize N-Queens solution"""
        if not solution:
            print("No solution to visualize")
            return
        
        board = np.zeros((self.n, self.n))
        for row, col in enumerate(solution):
            board[row][col] = 1
        
        plt.figure(figsize=(8, 8))
        plt.imshow(board, cmap='RdYlBu', interpolation='nearest')
        
        # Add queen symbols
        for row, col in enumerate(solution):
            plt.text(col, row, '♛', fontsize=30, ha='center', va='center', color='red')
        
        plt.title(f'{self.n}-Queens Solution')
        plt.xticks(range(self.n))
        plt.yticks(range(self.n))
        plt.grid(True)
        plt.show()


class NQueensSolutionPrinter(cp_model.CpSolverSolutionCallback):
    """Callback to collect all solutions"""
    
    def __init__(self, variables):
        cp_model.CpSolverSolutionCallback.__init__(self)
        self.variables = variables
        self.solutions = []
    
    def on_solution_callback(self):
        solution = [self.Value(var) for var in self.variables]
        self.solutions.append(solution)


class AdvancedNQueensAnalyzer:
    """Advanced analysis tools for N-Queens problem"""
    
    @staticmethod
    def benchmark_solving_methods(n_values):
        """Benchmark different solving approaches"""
        results = {}
        
        for n in n_values:
            print(f"Benchmarking N={n}...")
            solver = NQueensCompleteSolver(n)
            
            # Benchmark single solution
            import time
            start_time = time.time()
            solution = solver.solve_single_solution()
            single_time = time.time() - start_time
            
            # Benchmark with symmetry breaking
            solver_sym = NQueensCompleteSolver(n)
            start_time = time.time()
            sym_solution = solver_sym.solve_with_symmetry_breaking()
            symmetry_time = time.time() - start_time
            
            results[n] = {
                'single_solution_time': single_time,
                'symmetry_breaking_time': symmetry_time,
                'solution_found': solution is not None,
                'solutions_match': solution == sym_solution if solution and sym_solution else False
            }
        
        return results
    
    @staticmethod
    def complexity_analysis(max_n=12):
        """Analyze computational complexity"""
        complexity_data = {}
        
        for n in range(4, max_n + 1):
            solver = NQueensCompleteSolver(n)
            
            import time
            start_time = time.time()
            
            # Count total solutions
            all_solutions = solver.solve_all_solutions()
            
            solving_time = time.time() - start_time
            
            complexity_data[n] = {
                'problem_size': n,
                'total_solutions': len(all_solutions),
                'solving_time': solving_time,
                'solutions_per_second': len(all_solutions) / max(solving_time, 0.001)
            }
            
            print(f"N={n}: {len(all_solutions)} solutions in {solving_time:.3f}s")
        
        return complexity_data


# Example usage and demonstration
def demonstrate_nqueens():
    """Comprehensive demonstration of N-Queens solving"""
    
    print("=== N-Queens Complete Example ===")
    
    # Solve 8-Queens with visualization
    print("\n1. Solving 8-Queens Problem")
    solver = NQueensCompleteSolver(8)
    solution = solver.solve_single_solution()
    
    if solution:
        print(f"Solution found: {solution}")
        solver.visualize_solution(solution)
    else:
        print("No solution found")
    
    # Find all solutions for smaller N
    print("\n2. Finding All Solutions for N=6")
    solver_6 = NQueensCompleteSolver(6)
    all_solutions = solver_6.solve_all_solutions()
    print(f"Total solutions for 6-Queens: {len(all_solutions)}")
    
    # Demonstrate symmetry breaking
    print("\n3. Symmetry Breaking Demonstration")
    for n in [6, 8, 10]:
        solver_regular = NQueensCompleteSolver(n)
        solver_symmetry = NQueensCompleteSolver(n)
        
        import time
        
        # Regular solving
        start = time.time()
        regular_solution = solver_regular.solve_single_solution()
        regular_time = time.time() - start
        
        # Symmetry breaking
        start = time.time()
        symmetry_solution = solver_symmetry.solve_with_symmetry_breaking()
        symmetry_time = time.time() - start
        
        print(f"N={n}: Regular={regular_time:.4f}s, Symmetry={symmetry_time:.4f}s")
    
    # Performance analysis
    print("\n4. Performance Analysis")
    analyzer = AdvancedNQueensAnalyzer()
    benchmark_results = analyzer.benchmark_solving_methods([6, 8, 10])
    
    for n, results in benchmark_results.items():
        print(f"N={n}: Single={results['single_solution_time']:.4f}s, "
              f"Symmetry={results['symmetry_breaking_time']:.4f}s")

if __name__ == "__main__":
    demonstrate_nqueens()
```

### **Key Learning Points**

1. **Constraint Modeling**: How to translate problem requirements into mathematical constraints
2. **Variable Design**: Choosing appropriate variable representations
3. **Constraint Types**: Using AllDifferent and arithmetic constraints effectively
4. **Symmetry Breaking**: Reducing search space through symmetry elimination
5. **Solution Analysis**: Understanding solution space structure
6. **Performance Optimization**: Comparing different solving approaches

### **Extensions and Variations**

This code demonstrates advanced N-Queens variations including forbidden squares, weighted optimization, and extended constraint modeling. These extensions show how to adapt the basic problem to handle additional requirements and optimization objectives.

```python
# Extension 1: N-Queens with forbidden squares
def nqueens_with_forbidden_squares(n, forbidden_positions):
    """N-Queens with some squares forbidden"""
    model = cp_model.CpModel()
    queens = [model.NewIntVar(0, n-1, f'queen_{i}') for i in range(n)]
    
    # Standard N-Queens constraints
    model.AddAllDifferent(queens)
    for i in range(n):
        for j in range(i + 1, n):
            model.Add(queens[i] - i != queens[j] - j)
            model.Add(queens[i] + i != queens[j] + j)
    
    # Forbidden square constraints
    for row, forbidden_cols in forbidden_positions.items():
        for col in forbidden_cols:
            model.Add(queens[row] != col)
    
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    
    if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
        return [solver.Value(queens[i]) for i in range(n)]
    return None

# Extension 2: Weighted N-Queens (minimize total weight)
def weighted_nqueens(n, weights):
    """N-Queens minimizing total weight of occupied squares"""
    model = cp_model.CpModel()
    queens = [model.NewIntVar(0, n-1, f'queen_{i}') for i in range(n)]
    
    # Standard constraints
    model.AddAllDifferent(queens)
    for i in range(n):
        for j in range(i + 1, n):
            model.Add(queens[i] - i != queens[j] - j)
            model.Add(queens[i] + i != queens[j] + j)
    
    # Objective: minimize total weight
    total_weight = sum(weights[i][queens[i]] for i in range(n))
    model.Minimize(total_weight)
    
    solver = cp_model.CpSolver()
    status = solver.Solve(model)
    
    if status == cp_model.OPTIMAL:
        solution = [solver.Value(queens[i]) for i in range(n)]
        total_cost = solver.ObjectiveValue()
        return solution, total_cost
    return None, None
```

## 🎓 Learning Methodology

### **Progressive Learning Path**
1. **Read Problem Description**: Understand requirements clearly
2. **Analyze Mathematical Formulation**: Connect English to math
3. **Study Implementation**: Line-by-line code understanding
4. **Run Examples**: Execute code and observe behavior
5. **Modify and Experiment**: Change parameters and constraints
6. **Implement Variations**: Extend to related problems

### **Common Learning Challenges**

**Challenge 1: Constraint Translation**
- **Problem**: Difficulty translating English requirements to mathematical constraints
- **Solution**: Practice with simple examples, use systematic translation methods

**Challenge 2: Variable Design**
- **Problem**: Choosing inefficient variable representations
- **Solution**: Study multiple representations for same problem, understand trade-offs

**Challenge 3: Performance Understanding**
- **Problem**: Not understanding why some formulations are faster
- **Solution**: Learn constraint propagation theory, benchmark different approaches

### **Implementation Best Practices**

1. **Start Simple**: Begin with basic version before adding complexity
2. **Validate Incrementally**: Test each constraint addition
3. **Document Assumptions**: Clear problem statement and modeling choices
4. **Compare Approaches**: Implement multiple formulations and compare
5. **Measure Performance**: Always benchmark solving time and solution quality

---

**These examples provide hands-on learning experiences that bridge theory and practice - master them to build strong constraint programming skills!**
