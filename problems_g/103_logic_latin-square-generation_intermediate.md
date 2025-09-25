# Latin Square Generation with Symmetry and Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-103
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate an n×n Latin square puzzle with minimal givens and unique completion
- **Related Topics**: AllDifferent, Symmetry Breaking, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [latin-square, puzzle-generation, uniqueness, symmetry]

---

## 1. Problem Framing

A Latin square of order n uses symbols 1..n so that each symbol appears exactly once in every row and column. Many Latin squares exist for n≥4, thus to make a puzzle with a unique solution we must provide a minimal set of givens and break symmetries (row/column/label permutations). The task is to output a partially filled Latin square with a unique completion, optionally enforcing theme patterns and symmetric givens.

### Scenario: 7×7 Latin with symmetric givens

Generate a 7×7 Latin square with rotationally symmetric givens. Ensure uniqueness while keeping the number of givens small. Optionally enforce that the main diagonal is a permutation with no fixed points.

### Given Information:

**Data/Parameters Section**
- Size n (e.g., 7); variables x[r,c]∈{1..n}
- Given cells G with fixed values
- Optional diagonal constraints and symmetry preferences

### Constraints:

**Constraint Categories**
1. AllDifferent per row: for each r, {x[r,c]} is a permutation of 1..n
2. AllDifferent per column: for each c, {x[r,c]} is a permutation of 1..n
3. Givens: x[r,c] fixed for (r,c)∈G
4. Symmetry Breaking: fix the first row to 1..n and the first column to a canonical order; optionally enforce diagonal constraint

### Task/Objective:

Find a smallest (or small) set of givens G yielding a unique completion; prefer symmetric given placement.

## 2. Problem design

### Domain
Row/column permutation constraints; uniqueness through solution exclusion; generation seeks minimal givens.

### Variable space
- x[r,c] for cell assignments; give[r,c] binary whether output reveals the cell

### Constraints
- Latin constraints (rows/cols AllDifferent)
- If give[r,c]=1 then x[r,c] becomes a given; enforce symmetry on give if desired
- Uniqueness check by refuting alternate solutions with exclusion cut

### Objective(s)
Lexicographic: (1) uniqueness; (2) minimize Σ give[r,c]; (3) maximize symmetry score of givens; (4) optional diagonal property.

### Relaxation opptions
Allow near-unique (two completions) with penalty then add one or two givens to force uniqueness.

## 3. Extra

### Learning Connections
- Permutation constraints and symmetry reduction
- Minimal clue search akin to hitting alternate completions
- Diagonal Latin squares (Sudoku relation)

### Industry Relevance
- Educational combinatorics puzzles
- Foundation for Sudoku and variants
- Automated puzzle pack generation

### Extensions and Variations
- Latin squares with forbidden symbols (holes)
- Orthogonal Latin squares pairs
- Diagonal and Latin transversal constraints

**Advanced Challenges:**
1. Prove minimal number of givens for uniqueness (computational)
2. Generate orthogonal Latin pair puzzles
3. Weighted symbols with soft preferences

**Related Problems:**
- Sudoku without boxes
- Magic Latin squares

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: n=5 with many givens
- Intermediate: n=7 with symmetric few givens
- Advanced: n=9 with diagonal constraint and minimal givens

**Implementation Hints:**
- Break row/column/label symmetries: fix first row to 1..n and x[1,1]=1.
- Start from a full Latin solution; remove givens greedily while checking uniqueness with exclusion cuts.
- Add redundant constraints (e.g., symbol counts per row/column) to aid propagation.
