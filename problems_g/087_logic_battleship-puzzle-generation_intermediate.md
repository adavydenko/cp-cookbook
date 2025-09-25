# Battleship Puzzle Generation with Fleet, Counts, and Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-087
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate Battleship puzzles with given fleet, row/column counts, and unique solution
- **Related Topics**: Reified Constraints, Adjacency (No Touching), GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [battleship, puzzle-generation, uniqueness, fleet]

---

## 1. Problem Framing

Battleship puzzles require placing a given fleet (1×4 battleship, 2×3 cruisers, etc.) into a grid so that ships do not touch (even diagonally) and the number of occupied cells per row/column matches given counts. Some cells may be pre‑filled as water or ship segments. A quality generator must select row/column counts and optional clues so that the puzzle is uniquely solvable at the desired difficulty and uses standard deductions (fleet remaining, adjacency, count bounds) rather than brute force.

### Scenario: 10×10 classic fleet, mid difficulty

Use classic fleet: 1×4 (1), 1×3 (2), 1×2 (3), 1×1 (4) totaling 20 ship cells. Generate row/column counts and a small set of water/ship clues to force uniqueness while keeping difficulty mid‑range.

### Given Information:

**Data/Parameters Section**
- Grid H×W (e.g., 10×10)
- Fleet F of ship lengths with multiplicities
- Binary vars ship[r,c]∈{0,1}; orientation/head tracking for multi‑cell ships
- Row/column counts R[r], C[c]
- Optional preset clues: water[r,c]=1 or ship[r,c]=1

### Constraints:

**Constraint Categories**
1. Fleet Placement: place exactly the specified number of ships of each length; segments contiguous in straight lines
2. No Touching: no two ship cells (even diagonally) adjacent
3. Row/Column Counts: Σ_c ship[r,c] = R[r]; Σ_r ship[r,c] = C[c]
4. Consistency with clues: respect preset water/ship cells

### Task/Objective:

Generate R, C and optional clues so the puzzle has a single solution and target difficulty while minimizing number of given clues.

## 2. Problem design

### Domain
Binary grid with non‑overlap and adjacency prohibitions; run‑length constraints per ship; global counts per row/column.

### Variable space
- ship[r,c], head[r,c], orientation[r,c] for ship heads; segment membership
- use_len[ℓ,k] for k‑th ship of length ℓ; difficulty score d

### Constraints
- For each ship of length ℓ, enforce a run of ℓ cells horizontally or vertically starting at a head
- No touching: for all (r,c) with ship=1, all 8 neighbors must be 0 (except same ship along orientation)
- Row/column sums equal R,C; total ship cells equals Σ ℓ·count(ℓ)
- Uniqueness: solution exclusion on second solve

### Objective(s)
Lexicographic: (1) uniqueness; (2) minimize number of clues; (3) difficulty d close to target; (4) balanced row/column counts.

### Relaxation opptions
Allow near‑unique puzzles (two solutions) with penalty, then add one extra clue; allow small deviations in fleet if themed.

## 3. Extra

### Learning Connections
- Reified run and adjacency constraints
- Global counting for row/column totals
- Uniqueness testing via exclusion cuts

### Industry Relevance
- Automated daily puzzle generation
- Difficulty calibration for publishing
- Low authoring overhead

### Extensions and Variations
- Irregular (non‑rectangular) grids
- Fog‑of‑war variants with partial counts
- Themed fleets (submarines only, etc.)

**Advanced Challenges:**
1. Minimal clues (each given necessary)
2. Symmetric row/column counts with uniqueness
3. Multi‑solution curation with aesthetic ranking

**Related Problems:**
- Nonogram with adjacency rules
- Binary puzzle with run constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 8×8 grid, reduced fleet
- Intermediate: 10×10 classic fleet
- Advanced: 12×12 with irregular blocks

**Implementation Hints:**
- Generate a valid solution grid first; compute R,C; then iteratively hide clues and test uniqueness, adding minimal water/ship hints.
- Encode no‑touch with neighbor constraints; use head/orientation variables to reduce symmetry and illegal branches.
- Approximate difficulty by counting rule‑based deductions (fleet remaining, singletons, forced water) before search.
