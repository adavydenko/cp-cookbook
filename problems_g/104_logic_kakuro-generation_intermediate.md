# Kakuro Puzzle Generation with Sum Cages and Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-104
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate a Kakuro grid with cage sums and a unique digit fill at target difficulty
- **Related Topics**: AllDifferent, Cage Sum (Table), Regular, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [kakuro, puzzle-generation, uniqueness, sums]

---

## 1. Problem Framing

Kakuro is a cross‑sum puzzle: fill digits 1–9 into white cells so that each across/down run sums to the clue and digits do not repeat within a run. A strong generator must choose a symmetric block pattern and clue sums that admit exactly one solution and match a difficulty target (solvable with cage tables and interactions rather than brute force). The goal is to produce a Kakuro grid with minimal clues and a unique fill.

### Scenario: 12×12 Kakuro with diagonal symmetry

Create a 12×12 grid with 180° symmetry of blocks/clues. Aim for ~40–55 cages with a variety of lengths (2–5). Ensure uniqueness and mid difficulty.

### Given Information:

**Data/Parameters Section**
- Grid cells: black '#' or white
- Runs (across/down) defined by consecutive white cells; each run r has clue sum S[r]
- Digits x[c]∈{1..9} for each white cell; no repeats in a run
- Difficulty model diff(grid, S) based on forced combinations and propagation depth

### Constraints:

**Constraint Categories**
1. Cage Sums: for each run r, Σ_{c∈r} x[c] = S[r]
2. Run AllDifferent: digits within each run are all distinct
3. Symmetry (soft): block/clue symmetry preferred
4. Uniqueness: exactly one assignment of digits satisfies all clues

### Task/Objective:

Choose block pattern and sums S to maximize uniqueness margin and aesthetic symmetry while keeping difficulty near target and minimizing ambiguous cages.

## 2. Problem design

### Domain
Digit assignment with run‑sum and distinctness constraints; meta‑decisions for block pattern and clue selection.

### Variable space
- block[r,c]∈{0,1}; if white, digit x[r,c]∈{1..9}
- Run definitions; clue sums S[r]
- Difficulty score d

### Constraints
- Sum and AllDifferent per run
- If symmetric: block and clue symmetry (soft)
- Uniqueness via exclusion: solve once; add clause forbidding found solution; re‑solve to ensure infeasible

### Objective(s)
Lexicographic: (1) uniqueness; (2) |d − d_target|; (3) symmetry score; (4) cage count/variety regularization.

### Relaxation opptions
Allow near‑unique with penalty then add/adjust a clue sum; allow soft symmetry break when needed.

## 3. Extra

### Learning Connections
- Table of valid digit combinations per (length,sum)
- Interaction between across/down runs (cross‑propagation)
- Uniqueness checks by solution exclusion

### Industry Relevance
- Automated Kakuro content with adjustable difficulty
- Efficient pipeline for puzzle apps
- Symmetric, publication‑quality grids

### Extensions and Variations
- Diagonal Kakuro runs
- Mixed 0–9 digits with adjusted rules
- Themed sum patterns

**Advanced Challenges:**
1. Minimal‑clue grids (every clue necessary)
2. Learned difficulty from human solver logs
3. Generator that avoids rare/obscure run combos

**Related Problems:**
- Killer Sudoku cages
- Crossword fill with sum constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 8×8 with many 2‑ and 3‑cell cages
- Intermediate: 12×12 with symmetry and varied cages
- Advanced: 16×16 with minimal clues and strict uniqueness

**Implementation Hints:**
- Precompute combination tables for (run length, sum) with no repeats; use them as domain filters.
- Start from a full solution grid; derive S; then hide digit values and keep only S; remove/merge cages while checking uniqueness.
- Use symmetry when choosing block pattern; run uniqueness via solver with exclusion cuts.
