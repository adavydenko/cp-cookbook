# Nonogram (Picross) Puzzle Generation with Uniqueness and Difficulty (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-081
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate a nonogram grid and clues ensuring unique solvability and target difficulty
- **Related Topics**: Reified Constraints, Sequence/Stretch, GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [nonogram, picross, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Nonograms (Picross) are black/white grid puzzles where each row and column clue lists run lengths of consecutive black cells. A valid solution grid must satisfy all row/column run constraints. In generation, the challenge is to construct a clue set that admits exactly one solution and achieves a target difficulty (e.g., solvable by basic logic without backtracking, or requiring specific techniques). The goal is to generate a K×K grid and corresponding clues that are uniquely solvable and meet a difficulty score, while maximizing aesthetic features (symmetry) or minimizing clue density.

### Scenario: 15×15 themed nonogram with symmetric art

We want a 15×15 puzzle with rotationally symmetric art. The puzzle should be uniquely solvable by standard techniques (single-cell deductions, run bounding, overlaps) with minimal backtracking. We also prefer sparse clues (short lists) and balanced black/white ratio.

### Given Information:

**Data/Parameters Section**
- Grid size K (e.g., 15)
- Binary variables cell[r,c]∈{0,1} for black (1)/white (0)
- Row clues R[r] = sequence of run lengths; column clues C[c] likewise (to be generated)
- Difficulty model diff(cell, R, C) yielding a numeric score; symmetry options (rotational/axial)

### Constraints:

**Constraint Categories**
1. Run Encoding (Sequence/Stretch): For each row r, the sequence of 1‑runs must match R[r]; similarly for columns with C[c]
2. Uniqueness: Exactly one solution grid fits the clues (solver re-run under the same constraints should yield a unique assignment)
3. Symmetry (optional): cell[r,c] = cell[K+1−r, K+1−c] for rotational symmetry
4. Difficulty Target (soft): diff within target interval [L,U]; penalize deviations

### Task/Objective:

Generate clues R, C (and optionally the target art) to maximize uniqueness margin and aesthetic objectives while keeping difficulty within target and minimizing clue density.

## 2. Problem design

### Domain
Binary grid with run-encoding constraints via regular/sequence; meta-variables for clues and difficulty; generation-as-optimization.

### Variable space
- cell[r,c]∈{0,1}
- For each row r: run starts and lengths encoded by regular automaton; analogous for columns
- clue_len_row[r], clue_len_col[c] for density; difficulty score d ≥ 0

### Constraints
- Regular/Sequence per row/column to match runs to clues
- Uniqueness: add a second solution copy cell'[r,c] satisfying the same clues; enforce Σ |cell − cell'| ≥ 1 to forbid; then optimize with no alternative solution found (or iteratively add cuts)
- Symmetry constraints if selected
- Difficulty estimator d within bounds (soft slack allowed)

### Objective(s)
Minimize α·Σ_r clue_len_row[r] + α·Σ_c clue_len_col[c] + β·|d − d_target| − γ·symmetry_score(cell) subject to uniqueness; or lexicographic: (1) uniqueness, (2) difficulty fit, (3) minimal clues, (4) symmetry.

### Relaxation opptions
Allow small deviations in difficulty; drop symmetry if uniqueness fails; allow near-unique puzzles with tie‑break rule (discouraged by penalty).

## 3. Extra

### Learning Connections
- Regular/sequence constraints encode run patterns compactly
- Uniqueness via solution exclusion cuts
- Soft objectives for aesthetics and clue sparsity

### Industry Relevance
- Automated content generation for logic puzzle apps
- Difficulty calibration for user engagement
- Batch generation and curation pipelines

### Extensions and Variations
- Colored nonograms (multiple run colors with separation rules)
- Themed silhouettes with fixed masks
- Minimal clue discovery (irreducible clue sets)

**Advanced Challenges:**
1. Embedding a specific image under uniqueness constraints
2. Difficulty learned from human-solver features
3. Multi-solution curation with artistic tie‑breaks

**Related Problems:**
- Kakuro/KenKen generation
- Crossword block patterning

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 10×10, symmetry off, easy difficulty
- Intermediate: 15×15, rotational symmetry, mid difficulty
- Advanced: 20×20, colored runs, tight uniqueness margins

**Implementation Hints:**
- Use a regular automaton per line to encode runs; extract clues directly from run variables.
- For uniqueness, solve once; then add an “exclusion cut” prohibiting the found solution and check infeasibility; iterate while minimizing clue density.
- Approximate difficulty by counting forced cells using propagation alone; penalize reliance on deep search.
