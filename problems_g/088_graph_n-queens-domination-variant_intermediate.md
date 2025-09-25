# N‑Queens Domination Variant Generation with Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Graph/Placement
- **Question Number**: GRP-088
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate N‑Queens‑style puzzles where queens must dominate the board under variant constraints with a unique solution
- **Related Topics**: NoOverlap (attacks), Graph Dominating Set, Symmetry Breaking, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [n-queens, domination, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Classic N‑Queens places N queens on an N×N board so none attack each other. In this variant, you must place K queens (K≤N) so that every empty cell is attacked by at least one queen (domination) while satisfying additional placement rules (e.g., restricted rows/columns, blocked cells). The generation challenge is to design blocked patterns and row/column restrictions that lead to exactly one dominating placement with a target difficulty (non‑trivial but solvable by logic).

### Scenario: 8×8 board with blockers and row quotas

We want an 8×8 board with several blocked cells and a requirement to place exactly K=8 queens such that no two queens attack each other and all non‑blocked empty cells are attacked by at least one queen. Additionally, some rows/columns specify at most one queen, some exactly one; a few are optional. The puzzle must have a unique solution and avoid trivial symmetries.

### Given Information:

**Data/Parameters Section**
- Board size N×N (e.g., 8×8); blocked cells B⊂V
- Integer K: number of queens to place
- Row/column quotas rq[i]∈{0,1,≤1,free}, cq[j] similarly
- Attack lines along rows, columns, diagonals

### Constraints:

**Constraint Categories**
1. Non‑attacking: at most one queen on each row, column, and each main/anti‑diagonal
2. Domination: every cell not in B and not containing a queen is attacked by ≥1 placed queen
3. Quotas: enforce rq/cq (e.g., exact one in specified rows/cols, ≤1 otherwise)
4. Blockers: no queen on blocked cells; attacks pass through blockers? (choose: no—blockers block occupancy but not line of sight; or yes—specify variant)

### Task/Objective:

Generate B and rq/cq so that exactly one placement of K queens satisfies all constraints; prefer symmetric blocker art but break solution symmetries.

## 2. Problem design

### Domain
Binary placement on grid with attack constraints and coverage (domination) constraints; generator chooses block pattern and quotas.

### Variable space
- q[i,j]∈{0,1} queen at cell (i,j)
- attacked[i,j]∈{0,1} for empty, non‑blocked cells

### Constraints
- Non‑attacking: row/col sums ≤1; diagonal sums ≤1
- Exactly K queens: Σ q = K
- Domination: for each free cell c, attacked[c] = 1 if any queen lies on same row/col/diag (excluding c); enforce attacked[c]=1 unless c in B or q[c]=1
- Quotas: rows/cols with rq/cq=1 must have Σ q in that line =1; with ≤1 enforce upper bound; with 0 enforce no queens

### Objective(s)
Lexicographic: (1) uniqueness of solution; (2) minimize number of blockers; (3) maximize aesthetic symmetry; (4) avoid many equivalent symmetric solutions via fixed anchors.

### Relaxation opptions
Allow near‑uniqueness with penalty then add one extra quota; allow K±1 variants for themed puzzles.

## 3. Extra

### Learning Connections
- Attack line modeling and diagonal indexing
- Dominating set as coverage constraint
- Symmetry breaking by anchoring a queen in a canonical corner/row

### Industry Relevance
- Recreational math puzzles with fresh twists
- Difficulty tuning by quotas/blockers
- Automated level packs for apps

### Extensions and Variations
- Rooks or bishops domination variants
- Attack blocked by obstacles (rook‑like with walls)
- Weighted domination (cover counts per cell)

**Advanced Challenges:**
1. Minimal blocker sets for uniqueness
2. Multi‑solution curation with symmetry scoring
3. Mixed piece sets (queens + rooks)

**Related Problems:**
- Non‑attacking queens
- Set cover and dominating set on grids

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 6×6, K=6, few blockers
- Intermediate: 8×8, K=8, row/col quotas
- Advanced: 10×10, K=10, mixed quotas and themed blockers

**Implementation Hints:**
- Encode diagonals via (i−j) and (i+j) keys for fast NoOverlap across lines.
- For uniqueness, solve once; add exclusion cut Σ |q−q*| ≥ 1; re‑solve to confirm infeasibility.
- Start from symmetric blocker art; then add/adjust quotas to break symmetric alternative solutions.
