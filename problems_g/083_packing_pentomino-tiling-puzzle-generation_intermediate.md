# Pentomino Tiling Puzzle Generation with Uniqueness (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-083
- **Difficulty Level**: Intermediate
- **Learning Objective**: Generate board shapes and constraints for pentomino tilings with a unique solution
- **Related Topics**: NoOverlap 2D, Exact Cover, Symmetry Breaking, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [pentomino, tiling, puzzle-generation, uniqueness]

---

## 1. Problem Framing

Pentomino puzzles ask solvers to fill a region with the 12 pentomino pieces without overlap or gaps. Good puzzles feature interesting board shapes (with holes or notches) and—ideally—unique solutions. The generation challenge is to design a board (subset of a rectangular grid) and optionally restrict piece usage or orientations to obtain exactly one tiling. The objective is to produce a solvable, aesthetically pleasing board with uniqueness while minimizing brute-force dependency.

### Scenario: 10×6 board with holes

We aim to generate a 10×6 board mask (60 cells) with a few holes totalling 0–12 cells removed such that exactly 12 pentominoes tile the remaining 60−h cells. Optionally require using all 12 distinct pieces exactly once. Prefer symmetric masks and avoid trivial parity traps.

### Given Information:

**Data/Parameters Section**
- Base grid size W×H; mask M⊆{1..H}×{1..W}
- Pentomino set P with all rotations/reflections; each piece p has shape cells S_p
- Option to force each p used exactly once; or allow multi-use of a subset
- Aesthetic preferences: symmetry, holes placement

### Constraints:

**Constraint Categories**
1. NoOverlap 2D / Exact Cover: union of placed shapes equals mask; shapes do not overlap or exit mask
2. Piece Usage: either each pentomino used exactly once, or as specified
3. Symmetry Breaking (soft): prefer placements that do not allow global symmetries to create duplicate solutions
4. Connectivity (optional): board components connected to reduce search

### Task/Objective:

Find a mask M and piece usage constraints that yield exactly one tiling; maximize symmetry/aesthetics, minimize solver backtracking.

## 2. Problem design

### Domain
Grid packing of polyominoes with exact cover; mask generation as a meta-optimization.

### Variable space
- Binary place[p, t, r, c] for placing piece p in transform t at anchor (r,c)
- Coverage cov[r,c] for each cell in mask
- Mask decision variables m[r,c]∈{0,1} during generation (or fixed if given)

### Constraints
- Coverage: for all cells, cov[r,c] = m[r,c]; cov derived from placements
- Non-overlap: Σ_{p,t,(i,j)∈S_p shifted to (r,c)} place ≤ 1 per cell
- Piece count: Σ_{t,r,c} place[p,t,r,c] = use[p] (often 1)
- If generating M: area(M) equals total cells covered by chosen pieces

### Objective(s)
Lexicographic: (1) uniqueness of tiling; (2) maximize symmetry score of M; (3) minimize number of holes; (4) minimize branching (e.g., avoid many identical transforms).

### Relaxation opptions
Allow near-unique puzzles (two solutions) with penalty, then refine; allow limited repeated pieces for alternative variants.

## 3. Extra

### Learning Connections
- Exact cover modeled via 0/1 packing
- Symmetry-breaking to reduce solution multiplicity
- Meta-search for mask design

### Industry Relevance
- Procedural generation for puzzle apps
- Difficulty tuning through mask design
- Educational combinatorics and geometry

### Extensions and Variations
- Triomino/tetromino variants
- Irregular boards with cutouts (letters/shapes)
- Time-limited tiling challenges

**Advanced Challenges:**
1. Prove minimality: removing any hole yields multiple solutions
2. Weighted aesthetics (symmetry, central holes)
3. Multi-stage puzzles (unlock holes when a sub-tiling found)

**Related Problems:**
- Exact cover (Algorithm X)
- Polyomino packing

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: Fixed 6×10 mask, all 12 pieces once
- Intermediate: Generated masks with symmetry
- Advanced: Irregular masks with uniqueness certification

**Implementation Hints:**
- Enumerate all transforms of each pentomino and precompute cell offsets; use a coverage matrix for exact cover modeling.
- To enforce uniqueness, solve once; add an exclusion cut forbidding the found assignment; re-solve—if infeasible, uniqueness holds.
- Bias mask generation toward symmetric patterns and balanced parity to reduce symmetric solutions.
