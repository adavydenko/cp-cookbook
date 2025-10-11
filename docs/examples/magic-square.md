# Magic Square: AllDifferent Constraints and Arithmetic

## Problem Description

A magic square is an n×n grid filled with distinct integers from 1 to n² such that the sum of numbers in each row, each column, and both main diagonals are equal. The common sum is called the "magic constant."

**Magic Constant Formula:**

This formula calculates the magic constant for an n×n magic square, which is the sum that each row, column, and diagonal must equal. It's derived from the fact that the sum of all numbers from 1 to n² is n²(n² + 1)/2, and this sum is distributed equally among n rows.

```
M = n(n² + 1) / 2
```

## Mathematical Formulation

### **Variables**
- `square[i][j]` ∈ {1, 2, ..., n²}: Value at position (i,j)

### **Constraints**
1. **AllDifferent**: All values must be distinct
2. **Row Sums**: Each row sums to magic constant M
3. **Column Sums**: Each column sums to magic constant M  
4. **Diagonal Sums**: Both diagonals sum to magic constant M

### **Mathematical Expression**

This mathematical formulation defines the core constraints for magic square problems. It specifies the domain constraints, AllDifferent constraint, and the sum constraints for rows, columns, and diagonals.

```
∀i,j: square[i][j] ∈ {1, 2, ..., n²}
AllDifferent(square[1][1], square[1][2], ..., square[n][n])
∀i: Σⱼ square[i][j] = M
∀j: Σᵢ square[i][j] = M
Σᵢ square[i][i] = M
Σᵢ square[i][n+1-i] = M
```

## Complete Implementation

This comprehensive implementation provides a complete magic square solver with constraint handling, solution analysis, and visualization. It demonstrates the full workflow from problem setup to solution extraction and magic square validation.

**Complete Magic Square Solver**: This comprehensive Python implementation provides a full-featured magic square solver using Google OR-Tools CP-SAT. It includes AllDifferent constraints, arithmetic sum constraints for rows/columns/diagonals, symmetry breaking techniques, solution verification, and visualization capabilities. The code demonstrates constraint programming techniques for mathematical puzzles and combinatorial problems.

```python
"""
Magic Square: Complete Implementation with Analysis
"""

from ortools.sat.python import cp_model
import numpy as np
import matplotlib.pyplot as plt
from typing import List, Optional, Tuple

class MagicSquareSolver:
    def __init__(self, n: int):
        self.n = n
        self.magic_constant = n * (n * n + 1) // 2
        self.model = cp_model.CpModel()
        self.solver = cp_model.CpSolver()
        self.square = []
        
    def create_variables(self):
        """Create decision variables for the magic square"""
        self.square = []
        for i in range(self.n):
            row = []
            for j in range(self.n):
                var = self.model.NewIntVar(1, self.n * self.n, f'square_{i}_{j}')
                row.append(var)
            self.square.append(row)
    
    def add_constraints(self):
        """Add all constraints for magic square"""
        # Flatten the square for AllDifferent constraint
        all_vars = [self.square[i][j] for i in range(self.n) for j in range(self.n)]
        
        # Constraint 1: All values must be different
        self.model.AddAllDifferent(all_vars)
        
        # Constraint 2: Row sums
        for i in range(self.n):
            row_sum = sum(self.square[i][j] for j in range(self.n))
            self.model.Add(row_sum == self.magic_constant)
        
        # Constraint 3: Column sums
        for j in range(self.n):
            col_sum = sum(self.square[i][j] for i in range(self.n))
            self.model.Add(col_sum == self.magic_constant)
        
        # Constraint 4: Main diagonal (top-left to bottom-right)
        main_diagonal = sum(self.square[i][i] for i in range(self.n))
        self.model.Add(main_diagonal == self.magic_constant)
        
        # Constraint 5: Anti-diagonal (top-right to bottom-left)
        anti_diagonal = sum(self.square[i][self.n-1-i] for i in range(self.n))
        self.model.Add(anti_diagonal == self.magic_constant)
    
    def solve_single_solution(self) -> Optional[List[List[int]]]:
        """Find one magic square solution"""
        self.create_variables()
        self.add_constraints()
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = []
            for i in range(self.n):
                row = []
                for j in range(self.n):
                    row.append(self.solver.Value(self.square[i][j]))
                solution.append(row)
            return solution
        return None
    
    def solve_all_solutions(self, max_solutions: int = 100) -> List[List[List[int]]]:
        """Find multiple magic square solutions"""
        self.create_variables()
        self.add_constraints()
        
        solutions = []
        solution_count = 0
        
        while solution_count < max_solutions:
            status = self.solver.Solve(self.model)
            
            if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
                solution = []
                for i in range(self.n):
                    row = []
                    for j in range(self.n):
                        row.append(self.solver.Value(self.square[i][j]))
                    solution.append(row)
                solutions.append(solution)
                solution_count += 1
                
                # Add constraint to exclude this solution
                self._add_solution_exclusion_constraint(solution)
            else:
                break
        
        return solutions
    
    def _add_solution_exclusion_constraint(self, solution: List[List[int]]):
        """Add constraint to exclude a specific solution"""
        # Create a constraint that at least one variable must be different
        different_vars = []
        for i in range(self.n):
            for j in range(self.n):
                different_vars.append(self.square[i][j] != solution[i][j])
        
        # At least one variable must be different
        self.model.Add(sum(different_vars) >= 1)
    
    def solve_with_symmetry_breaking(self) -> Optional[List[List[int]]]:
        """Solve with symmetry breaking constraints"""
        self.create_variables()
        self.add_constraints()
        
        # Symmetry breaking: Fix corner values
        if self.n >= 3:
            # Fix top-left corner to be 1
            self.model.Add(self.square[0][0] == 1)
            
            # Fix top-right corner to be 2 (if possible)
            if self.n >= 4:
                self.model.Add(self.square[0][self.n-1] == 2)
        
        status = self.solver.Solve(self.model)
        
        if status in [cp_model.OPTIMAL, cp_model.FEASIBLE]:
            solution = []
            for i in range(self.n):
                row = []
                for j in range(self.n):
                    row.append(self.solver.Value(self.square[i][j]))
                solution.append(row)
            return solution
        return None
    
    def verify_solution(self, solution: List[List[int]]) -> bool:
        """Verify that a solution is indeed a magic square"""
        if not solution:
            return False
        
        # Check if all numbers are distinct and in range
        all_numbers = [solution[i][j] for i in range(self.n) for j in range(self.n)]
        if len(set(all_numbers)) != self.n * self.n:
            return False
        
        if not all(1 <= num <= self.n * self.n for num in all_numbers):
            return False
        
        # Check row sums
        for i in range(self.n):
            if sum(solution[i]) != self.magic_constant:
                return False
        
        # Check column sums
        for j in range(self.n):
            if sum(solution[i][j] for i in range(self.n)) != self.magic_constant:
                return False
        
        # Check main diagonal
        if sum(solution[i][i] for i in range(self.n)) != self.magic_constant:
            return False
        
        # Check anti-diagonal
        if sum(solution[i][self.n-1-i] for i in range(self.n)) != self.magic_constant:
            return False
        
        return True
    
    def visualize_solution(self, solution: List[List[int]]):
        """Visualize the magic square"""
        if not solution:
            print("No solution to visualize")
            return
        
        fig, ax = plt.subplots(figsize=(8, 8))
        
        # Create grid
        for i in range(self.n + 1):
            ax.axhline(i - 0.5, color='black', linewidth=1)
            ax.axvline(i - 0.5, color='black', linewidth=1)
        
        # Fill in numbers
        for i in range(self.n):
            for j in range(self.n):
                ax.text(j, i, str(solution[i][j]), 
                       ha='center', va='center', fontsize=16, fontweight='bold')
        
        ax.set_xlim(-0.5, self.n - 0.5)
        ax.set_ylim(-0.5, self.n - 0.5)
        ax.set_aspect('equal')
        ax.set_title(f'{self.n}×{self.n} Magic Square (Sum = {self.magic_constant})')
        ax.set_xticks(range(self.n))
        ax.set_yticks(range(self.n))
        ax.invert_yaxis()  # Invert y-axis to match matrix indexing
        
        plt.tight_layout()
        plt.show()


class MagicSquareAnalyzer:
    """Advanced analysis tools for magic squares"""
    
    @staticmethod
    def analyze_solution_properties(solutions: List[List[List[int]]]) -> dict:
        """Analyze properties of magic square solutions"""
        if not solutions:
            return {}
        
        n = len(solutions[0])
        magic_constant = n * (n * n + 1) // 2
        
        analysis = {
            'total_solutions': len(solutions),
            'magic_constant': magic_constant,
            'size': n,
            'symmetry_analysis': MagicSquareAnalyzer._analyze_symmetries(solutions),
            'number_distribution': MagicSquareAnalyzer._analyze_number_distribution(solutions)
        }
        
        return analysis
    
    @staticmethod
    def _analyze_symmetries(solutions: List[List[List[int]]]) -> dict:
        """Analyze symmetries in magic square solutions"""
        if not solutions:
            return {}
        
        # Check for rotational symmetries
        rotation_symmetric = 0
        reflection_symmetric = 0
        
        for solution in solutions:
            if MagicSquareAnalyzer._is_rotation_symmetric(solution):
                rotation_symmetric += 1
            if MagicSquareAnalyzer._is_reflection_symmetric(solution):
                reflection_symmetric += 1
        
        return {
            'rotation_symmetric_count': rotation_symmetric,
            'reflection_symmetric_count': reflection_symmetric,
            'total_solutions': len(solutions)
        }
    
    @staticmethod
    def _is_rotation_symmetric(square: List[List[int]]) -> bool:
        """Check if square is rotationally symmetric"""
        n = len(square)
        
        # Check 90-degree rotation
        rotated_90 = [[square[n-1-j][i] for j in range(n)] for i in range(n)]
        if rotated_90 == square:
            return True
        
        # Check 180-degree rotation
        rotated_180 = [[square[n-1-i][n-1-j] for j in range(n)] for i in range(n)]
        if rotated_180 == square:
            return True
        
        # Check 270-degree rotation
        rotated_270 = [[square[j][n-1-i] for j in range(n)] for i in range(n)]
        if rotated_270 == square:
            return True
        
        return False
    
    @staticmethod
    def _is_reflection_symmetric(square: List[List[int]]) -> bool:
        """Check if square is reflection symmetric"""
        n = len(square)
        
        # Check horizontal reflection
        if square == [row[::-1] for row in square]:
            return True
        
        # Check vertical reflection
        if square == square[::-1]:
            return True
        
        return False
    
    @staticmethod
    def _analyze_number_distribution(solutions: List[List[List[int]]]) -> dict:
        """Analyze how numbers are distributed in solutions"""
        if not solutions:
            return {}
        
        n = len(solutions[0])
        total_positions = n * n
        
        # Count how often each number appears in each position
        position_counts = {}
        for i in range(n):
            for j in range(n):
                position_counts[(i, j)] = {}
                for num in range(1, n * n + 1):
                    position_counts[(i, j)][num] = 0
        
        for solution in solutions:
            for i in range(n):
                for j in range(n):
                    num = solution[i][j]
                    position_counts[(i, j)][num] += 1
        
        return {
            'position_frequencies': position_counts,
            'total_solutions': len(solutions)
        }
    
    @staticmethod
    def benchmark_solving_methods(n_values: List[int]) -> dict:
        """Benchmark different solving approaches"""
        results = {}
        
        for n in n_values:
            print(f"Benchmarking {n}×{n} magic square...")
            
            # Standard solving
            solver = MagicSquareSolver(n)
            import time
            
            start_time = time.time()
            solution = solver.solve_single_solution()
            standard_time = time.time() - start_time
            
            # Symmetry breaking
            solver_sym = MagicSquareSolver(n)
            start_time = time.time()
            sym_solution = solver_sym.solve_with_symmetry_breaking()
            symmetry_time = time.time() - start_time
            
            results[n] = {
                'standard_time': standard_time,
                'symmetry_time': symmetry_time,
                'solution_found': solution is not None,
                'solutions_match': solution == sym_solution if solution and sym_solution else False
            }
        
        return results


def demonstrate_magic_square():
    """Comprehensive demonstration of magic square solving"""
    
    print("=== Magic Square Complete Example ===")
    
    # Solve 3×3 magic square
    print("\n1. Solving 3×3 Magic Square")
    solver_3 = MagicSquareSolver(3)
    solution_3 = solver_3.solve_single_solution()
    
    if solution_3:
        print(f"Magic constant: {solver_3.magic_constant}")
        print("Solution:")
        for row in solution_3:
            print(row)
        
        # Verify solution
        if solver_3.verify_solution(solution_3):
            print("✓ Solution verified as valid magic square")
        else:
            print("✗ Solution verification failed")
        
        solver_3.visualize_solution(solution_3)
    else:
        print("No solution found")
    
    # Find multiple solutions for 4×4
    print("\n2. Finding Multiple 4×4 Magic Squares")
    solver_4 = MagicSquareSolver(4)
    solutions_4 = solver_4.solve_all_solutions(max_solutions=5)
    
    print(f"Found {len(solutions_4)} solutions for 4×4 magic square")
    for i, solution in enumerate(solutions_4):
        print(f"\nSolution {i+1}:")
        for row in solution:
            print(row)
    
    # Demonstrate symmetry breaking
    print("\n3. Symmetry Breaking Demonstration")
    for n in [3, 4, 5]:
        solver_regular = MagicSquareSolver(n)
        solver_symmetry = MagicSquareSolver(n)
        
        import time
        
        # Regular solving
        start = time.time()
        regular_solution = solver_regular.solve_single_solution()
        regular_time = time.time() - start
        
        # Symmetry breaking
        start = time.time()
        symmetry_solution = solver_symmetry.solve_with_symmetry_breaking()
        symmetry_time = time.time() - start
        
        print(f"{n}×{n}: Regular={regular_time:.4f}s, Symmetry={symmetry_time:.4f}s")
    
    # Performance analysis
    print("\n4. Performance Analysis")
    analyzer = MagicSquareAnalyzer()
    benchmark_results = analyzer.benchmark_solving_methods([3, 4, 5])
    
    for n, results in benchmark_results.items():
        print(f"{n}×{n}: Standard={results['standard_time']:.4f}s, "
              f"Symmetry={results['symmetry_time']:.4f}s")


if __name__ == "__main__":
    demonstrate_magic_square()
```

## Key Learning Points

### **1. AllDifferent Constraint**
- **Purpose**: Ensures all values are distinct
- **Implementation**: `model.AddAllDifferent(all_variables)`
- **Complexity**: O(n²) variables, efficient propagation

### **2. Arithmetic Constraints**
- **Row/Column Sums**: Linear equality constraints
- **Diagonal Sums**: Special arithmetic constraints
- **Magic Constant**: Precomputed target value

### **3. Symmetry Breaking**
- **Purpose**: Reduce search space by eliminating symmetric solutions
- **Methods**: Fix corner values, impose ordering constraints
- **Effect**: Often significantly reduces solving time

### **4. Solution Verification**
- **Importance**: Verify mathematical properties programmatically
- **Methods**: Check all constraints independently
- **Debugging**: Essential for complex constraint models

## Extensions and Variations

### **Extension 1: Magic Square with Additional Constraints**

**Magic Square with Center Constraint**: This code extends the basic magic square solver to include additional constraints, such as fixing specific values in certain positions. It demonstrates how to add custom constraints to the existing model while maintaining all the original magic square properties.

```python
def magic_square_with_center_constraint(n, center_value):
    """Magic square with fixed center value"""
    solver = MagicSquareSolver(n)
    solver.create_variables()
    solver.add_constraints()
    
    # Add center constraint
    center = n // 2
    solver.model.Add(solver.square[center][center] == center_value)
    
    return solver.solve_single_solution()
```

### **Extension 2: Magic Square with Minimum/Maximum Values**

**Magic Square with Value Bounds**: This code implements magic squares with constrained value ranges, allowing for custom number sets instead of the standard 1 to n² sequence. It demonstrates how to modify variable domains while maintaining the magic square constraints.

```python
def magic_square_with_bounds(n, min_val, max_val):
    """Magic square with constrained value ranges"""
    solver = MagicSquareSolver(n)
    solver.create_variables()
    
    # Modify variable domains
    for i in range(n):
        for j in range(n):
            solver.square[i][j] = solver.model.NewIntVar(min_val, max_val, f'square_{i}_{j}')
    
    solver.add_constraints()
    return solver.solve_single_solution()
```

### **Extension 3: Magic Square Optimization**

**Magic Square with Optimization**: This code implements magic square optimization where different positions have associated weights, and the solver finds the magic square that minimizes the total weighted sum. It demonstrates how to add objective functions to constraint satisfaction problems.

```python
def magic_square_optimization(n, weights):
    """Magic square minimizing weighted sum"""
    solver = MagicSquareSolver(n)
    solver.create_variables()
    solver.add_constraints()
    
    # Add objective function
    total_weight = sum(weights[i][j] * solver.square[i][j] 
                      for i in range(n) for j in range(n))
    solver.model.Minimize(total_weight)
    
    status = solver.solver.Solve(solver.model)
    if status == cp_model.OPTIMAL:
        solution = [[solver.solver.Value(solver.square[i][j]) 
                    for j in range(n)] for i in range(n)]
        return solution, solver.solver.ObjectiveValue()
    return None, None
```

## Common Challenges and Solutions

### **Challenge 1: Large Search Space**
- **Problem**: Magic squares have enormous search spaces
- **Solution**: Use symmetry breaking, constraint propagation
- **Example**: Fix corner values, impose ordering constraints

### **Challenge 2: Constraint Modeling**
- **Problem**: Difficulty expressing diagonal constraints
- **Solution**: Use index arithmetic, practice with small examples
- **Example**: `square[i][i]` for main diagonal, `square[i][n-1-i]` for anti-diagonal

### **Challenge 3: Performance Optimization**
- **Problem**: Slow solving for larger squares
- **Solution**: Add redundant constraints, use better variable ordering
- **Example**: Add row/column sum constraints as redundant constraints

---

**This example demonstrates the power of constraint programming for mathematical puzzles and combinatorial problems with complex arithmetic relationships.**
