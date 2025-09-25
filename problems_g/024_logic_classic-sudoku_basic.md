# Classic 9×9 Sudoku as CP (Basic)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-024
- **Difficulty Level**: Basic
- **Learning Objective**: Model Sudoku with AllDifferent and optional variants
- **Related Topics**: AllDifferent, Table, Reified, Symmetry Breaking
- **Estimated Time**: 35 minutes
- **Taga**: [sudoku, logic, alldifferent]

---

## 1. Problem Framing

Formulate a standard 9×9 Sudoku as a CP model. Fill digits 1–9 so each row, column, and 3×3 box contains all digits exactly once.

### Scenario: Feasibility with optional diagonals and cages

### Given Information:

**[Data/Parameters Section]**
- Grid positions (r,c), r,c∈{1..9}
- Given clues G = set of tuples (r,c,val)
- Optional diagonal constraint: main and anti-diagonals AllDifferent
- Optional killer cages K with sums

### Constraints:

**[Constraint Categories]**
1. **AllDifferent**: Rows, columns, 3×3 boxes (and optionally diagonals)
2. **Table**: Given clues fixed
3. **Reified**: Optional cage sums and inequality constraints

### Task/Objective:

Find a feasible assignment; secondary objective minimize number of conflicts if relaxed.

## 2. Problem design

### Domain
Digits 1..9 per cell.

### Variable space
- x[r,c] ∈ {1..9}

### Constraints
- AllDifferent on each row/column/box
- x[r,c] = val for (r,c,val) ∈ G
- Optional diagonals/cages as selected

### Objective(s)
Feasibility only; or minimize slack variables on violated cages.

### Relaxation opptions
Allow soft AllDifferent by counting duplicates with penalties.

## 3. Extra

### Learning Connections
- **AllDifferent** core global
- **Reified** optional constraints
- **Symmetry Breaking** via canonical form of first row/col

### Industry Relevance
- **Education**: Intro to CP modeling
- **Benchmarking**: Propagator comparison
- **Extensions**: Variants under same framework

### Extensions and Variations
- Diagonal Sudoku
- Killer Sudoku cages
- Thermometer or inequality Sudoku

**Advanced Challenges:**
1. Unique solution enforcement
2. Minimal-clue generation task
3. Multi-grid Samurai Sudoku

**Related Problems:**
- Latin squares
- Kakuro

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc AllDifferent
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Soft via penalty vars

**Difficulty Scaling:**
- **Beginner**: 25–30 clues
- **Intermediate**: 22–24 clues
- **Advanced**: 17–21 clues
