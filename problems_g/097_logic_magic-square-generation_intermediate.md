# Magic Square Generation with Uniqueness and Symmetry (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-097
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate n×n magic squares with unique solution under symmetry breaking
- **Related Topics**: AllDifferent, Sum Constraints, Symmetry Breaking, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [magic-square, puzzle-generation, uniqueness, symmetry]

---

## 1. Problem Framing

A magic square is an n×n grid filled with numbers 1..n^2 such that all rows, columns, and main diagonals sum to the same magic constant M = n(n^2+1)/2. Many solutions exist for n≥4, so to create a puzzle with a unique solution, we must fix some entries (givens) and break symmetries (rotations/reflections). The task is to output a partially filled grid with the minimum number of givens that yields a unique completion, optionally enforcing extra patterns (e.g., center fixed, corner relations) and a target aesthetic (symmetry of givens).

### Scenario: 4×4 or 5×5 themed magic square

Generate a 4×4 or 5×5 square with symmetric givens such that there is exactly one completion. Optionally enforce that the center equals (n^2+1)/2 for odd n and corners follow a specified parity pattern.

### Given Information:

**Data/Parameters Section**
- Size n∈{4,5}; variables x[r,c]∈{1..n^2}
- Magic constant M = n(n^2+1)/2
- Set of given cells G with fixed values
- Symmetry group S of dihedral 8; chosen canonical representative

### Constraints:

**Constraint Categories**
1. AllDifferent: all x[r,c] are distinct in 1..n^2
2. Magic Sums: for all rows r, Σ_c x[r,c] = M; for all columns c, Σ_r x[r,c] = M; main diagonals sum to M
3. Givens: x[r,c] fixed for (r,c)∈G
4. Symmetry Breaking: enforce canonical ordering (e.g., top-left < top-right < bottom-left) to avoid equivalent solutions by rotation/reflection

### Task/Objective:

Find a smallest (or small) set of givens G that yields a unique solution while optionally maximizing aesthetic symmetry of givens.

## 2. Problem design

### Domain
Permutation with sum constraints; puzzle generation as minimal-given uniqueness optimization.

### Variable space
- x[r,c] for cell values; binary give[r,c] for whether cell is a given in the final puzzle

### Constraints
- AllDifferent and row/column/diagonal sum constraints as above
- If give[r,c]=1 then x[r,c] is output as a given; otherwise blank in puzzle
- Uniqueness: solve once; add exclusion Σ_{r,c} [x[r,c]≠x*(r,c)] ≥ 1; ensure infeasible to certify uniqueness

### Objective(s)
Lexicographic: (1) uniqueness; (2) minimize Σ give[r,c]; (3) maximize symmetry score of givens.

### Relaxation opptions
Allow near-unique (two solutions) with small penalty then add one extra given; allow soft symmetry.

## 3. Extra

### Learning Connections
- Latin/permutation constraints with sum equalities
- Symmetry breaking to reduce solution multiplicity
- Minimal clue search (set cover–like) via hitting alternate solutions

### Industry Relevance
- Classic recreational math puzzle creation
- Difficulty calibration via number and placement of givens
- Educational use in algebraic reasoning

### Extensions and Variations
- Bimagic or panmagic squares (broken diagonals)
- Semi-magic (rows/cols only)
- Constrained patterns (e.g., arithmetic progressions in rows)

**Advanced Challenges:**
1. Prove minimality of givens
2. Generate families with themed numeric patterns
3. Optimize solver propagations with redundant constraints

**Related Problems:**
- Latin squares and KenKen
- Kakuro row/column sums

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 3×3 (Lo Shu), fixed center/corners
- Intermediate: 4×4 minimal givens
- Advanced: 5×5 with symmetry and minimality

**Implementation Hints:**
- Add redundant constraints (e.g., sum of all cells equals n·M) to aid propagation.
- Use dihedral symmetry breaking to eliminate rotated/reflected duplicates before uniqueness check.
- Greedy minimize givens: start from a full solution, iteratively remove clues while preserving uniqueness.
