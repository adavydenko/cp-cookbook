# KenKen 4×4 with Cage Arithmetic (Basic)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-117
- **Difficulty Level**: Basic
- **Learning Objective**: Encode 4×4 KenKen with row/col AllDifferent and cage arithmetic via Table
- **Related Topics**: AllDifferent, Table/Element, Reified Constraints, Soft Constraints
- **Estimated Time**: 50 minutes
- **Taga**: [kenken, arithmetic, puzzle, logic]

---

## 1. Problem Framing

KenKen is a Latin‑square‑like puzzle where each row and column contains numbers 1..4 (for a 4×4 grid), and cages (outlined groups of cells) have arithmetic targets with specified operators. The goal is to fill the grid so that all row/column uniqueness and cage constraints hold. This problem asks you to formulate a small instance suitable for classroom demonstration and solver warm‑ups.

### Scenario: 4×4 grid with six cages

Grid cells x[r,c] for r,c∈{1..4}. Cages:
- C1={(1,1),(1,2)} with target 3 and op '+'
- C2={(1,3),(2,3)} with target 2 and op '−' (orderless absolute difference)
- C3={(1,4)} with target 3 and op '=' (single cell)
- C4={(2,1),(3,1)} with target 6 and op '×'
- C5={(2,2),(2,4),(3,2)} with target 6 and op '+'
- C6={(3,3),(3,4),(4,3),(4,4)} with target 12 and op '×'
Row/column values must be 1..4 without repetition.

### Given Information:

**Data/Parameters Section**
- Domain D={1,2,3,4}
- Cages with targets and operators
- Table of valid tuples per cage (precomputed according to op and target, orderless for − and ÷)

### Constraints:

**Constraint Categories**
1. Row AllDifferent: for each r, AllDifferent(x[r,1..4])
2. Column AllDifferent: for each c, AllDifferent(x[1..4,c])
3. Cage arithmetic: for each cage K with op and target T, apply a Table of allowed tuples over x[K]
4. Domains: x[r,c]∈D

### Task/Objective:

Find a feasible filled grid; optionally prefer lexicographically smallest solution to break symmetry.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Latin square with additional Table constraints per cage; subtraction/division cages are orderless (use sorted tuples or enforce via auxiliary sorting).

### Variable space
- x[r,c] ∈ {1..4}

### Constraints
- Row/column AllDifferent; Table membership for cages
- For − and ÷ cages, either sort variables within the Table relation or include both permutations.

### Objective(s)
Feasibility; optional lexicographic minimization of the flattened grid.

### Relaxation opptions
- Allow a single row/column duplication with penalty to diagnose tightness
- Relax a cage operator to a range (e.g., sum within ±1) for noisy variants

## 3. Extra

### Learning Connections
This problem integrates:
- **AllDifferent**: row/column uniqueness
- **Table/Element**: arithmetic cages as relation membership
- **Symmetry breaking**: lexicographic order or fixed corner

### Industry Relevance
Combinatorial design with arithmetic constraints appears in test generation and configuration problems.
- **Configuration**: numeric compatibility constraints
- **Testing**: constructing datasets with sum/difference properties
- **Education**: small puzzles illustrating modeling

### Extensions and Variations
- Move to 6×6 with digits 1..6 and more complex cages
- Introduce inequality cages (<, >) between neighbors
- Puzzle generation: enforce uniqueness by iteratively pruning candidates

**Advanced Challenges:**
1. Generate a unique instance by selecting cages and targets via search
2. Add diagonal AllDifferent to form KenKen‑Sudoku hybrids
3. Minimize number of cages while keeping uniqueness

**Related Problems:**
- Kakuro and Killer Sudoku
- Latin squares and KenKen variants
- Arithmetic cryptograms

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: only 2‑cell cages with + or ×
- Intermediate: include − and ÷ cages (orderless)
- Advanced: uniqueness‑guaranteeing generation

**Implementation Hints:**
- Precompute allowed tuples for each cage using a simple generator; store in Tables.
- For − and ÷, either (a) sort variables in the Table or (b) include both permutations.
- Use simple symmetry breaking (e.g., x[1,1]≤x[1,4]) to reduce equivalent solutions.

---


