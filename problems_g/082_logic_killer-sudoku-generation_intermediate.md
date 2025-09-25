# Killer Sudoku Cage Generation with Uniqueness and Difficulty (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-082
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate Killer Sudoku cages and sums ensuring a unique solution and target difficulty
- **Related Topics**: AllDifferent, Cage Sum (Table), Reified Constraints, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [sudoku, killer, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Killer Sudoku combines standard Sudoku with cages: disjoint cell groups with a given sum and no repeated digits. A good generator must pick cage partitions and sums so that the resulting puzzle has exactly one solution and aligns with a target difficulty (e.g., solvable with cage arithmetic and standard Sudoku logic, limited guesswork). The goal is to construct cages and (optionally) a few given digits that yield a uniquely solvable, well‑balanced puzzle.

### Scenario: 9×9 Killer with mid-level difficulty

We want a 9×9 Killer with minimal or no givens. Cages should vary in size (2–5 cells) and sum values; diagonal symmetry of cages is preferred. The puzzle should be solvable using cage arithmetic (min/max sums, complements), interaction with row/column/box AllDifferent, and basic pencil marks—no deep backtracking.

### Given Information:

**Data/Parameters Section**
- Grid cells V; digits 1..9
- Standard Sudoku: AllDifferent per row, column, 3×3 box
- Cage partition P = {C_1,…,C_m} disjoint covering of V; sum target s_i per cage C_i; no repeated digits within a cage
- Difficulty model diff(P,s) estimating logic depth

### Constraints:

**Constraint Categories**
1. Sudoku: AllDifferent across rows, columns, boxes
2. Cages: Σ_{v∈C_i} x_v = s_i and digits in C_i all distinct
3. Uniqueness: there is exactly one grid x satisfying (1) and (2)
4. Aesthetics (soft): symmetric cage layout; limited number of cage sizes; no 1‑cell cages unless needed

### Task/Objective:

Find cage partition P and sums s that maximize uniqueness margin and aesthetics while keeping diff near target and minimizing number of cages.

## 2. Problem design

### Domain
Latin square with box constraints plus cage sum constraints; meta‑decision on cage partition and targets.

### Variable space
- x[r,c]∈{1..9}
- Binary cage membership vars (or treat P as decision variables in generator);
- s_i integers; difficulty score d

### Constraints
- AllDifferent on rows/cols/boxes
- For each cage i: sum and distinctness
- Uniqueness via solution‑exclusion test (re‑solve with “not this grid” cut)
- Symmetry via mapping cages under diagonal/axial transforms

### Objective(s)
Lexicographic: (1) uniqueness; (2) |d − d_target| small; (3) minimize number of cages; (4) maximize symmetry.

### Relaxation opptions
Allow near‑unique puzzles with tie‑break penalties; allow one 1‑cell cage to fix uniqueness; soften symmetry if needed.

## 3. Extra

### Learning Connections
- AllDifferent + arithmetic cages
- Uniqueness verification by exclusion cuts
- Difficulty heuristics from cage arithmetic

### Industry Relevance
- Automatic Killer Sudoku content with calibrated challenge
- Aesthetic cage patterns for publication
- Batch generation pipelines with filters

### Extensions and Variations
- Killer Samurai (overlapping grids)
- Killer with diagonal constraints
- “Little Killer” outside clues along diagonals

**Advanced Challenges:**
1. Mixed cage sets with hidden sums (compute‑to‑reveal)
2. Human‑solver simulation for difficulty scoring
3. Minimality (every cage necessary)

**Related Problems:**
- Thermo/Arrow Sudoku generation
- Kakuro clue construction

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: few cages, many givens, easy sums
- Intermediate: no givens, mixed cage sizes
- Advanced: symmetric layout, minimal cages, tight uniqueness

**Implementation Hints:**
- Generate a valid Sudoku solution grid first, then partition cells into cages and derive sums; verify uniqueness after dropping the solution.
- Enforce cage distinctness with AllDifferent on cage variables; precompute cage sum tables for faster propagation.
- Iteratively adjust cages/sums guided by difficulty heuristics (e.g., min/max sums forcing digits) until target range is met.
