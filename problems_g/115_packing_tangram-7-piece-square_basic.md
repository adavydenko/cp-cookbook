# Tangram 7‑Piece Square Assembly (Basic)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PCK-115
- **Difficulty Level**: Basic
- **Learning Objective**: Pack fixed polygonal pieces to form a target silhouette without overlap
- **Related Topics**: NoOverlap, Rotation/Reflection, Element/Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [tangram, packing, puzzle, geometry]

---

## 1. Problem Framing

Tangram is a classic dissection puzzle of 7 polygons: 5 right triangles (two large, one medium, two small), one square, and one parallelogram. The goal is to arrange all pieces to exactly form a target silhouette, typically a square. This problem asks you to model the canonical square assembly with grid‑snapped coordinates and discrete orientations, avoiding overlaps and covering the target region exactly.

### Scenario: Unit‑grid tangram to square

We discretize the board to a fine grid (e.g., 0.5 unit lattice) and pre‑encode piece shapes at allowed orientations (0°,90°,180°,270°; plus mirrors for the parallelogram). Each placement is a translation of a chosen orientation. Pieces cannot overlap and must fit within the target square’s boundary.

### Given Information:

**Data/Parameters Section**
- Set of pieces P with shape masks S[p,o] as sets of grid cells per orientation o
- Board B: set of cells forming the target square silhouette
- Binary place[p,o,x,y] indicates placing orientation o of piece p with anchor at (x,y)

### Constraints:

**Constraint Categories**
1. One placement per piece: Σ_{o,x,y} place[p,o,x,y] = 1 for all p
2. NoOverlap: each board cell covered by at most one placed piece cell
3. Cover: each board cell covered by exactly one piece cell (perfect packing)
4. Bounds: placements that extend outside B are disallowed (Table/Element prefilter)

### Task/Objective:

Find a packing that perfectly covers the square. Optionally minimize the bounding box slack if targeting near‑perfect silhouettes with holes.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Binary placement decisions on a discrete lattice; set covering and disjunctive NoOverlap constraints; symmetry reduction via canonical placements.

### Variable space
- place[p,o,x,y] ∈ {0,1}
- cover[c] ∈ P∪{None} implicit by placements

### Constraints
- Exact‑one placement per piece
- For each cell c∈B: Σ_{p,o,x,y: (c∈S[p,o] shifted by (x,y))} place[p,o,x,y] = 1
- For any pair of placements that overlap, forbid jointly (precomputed conflicts)

### Objective(s)
Feasible perfect cover; optional min number of boundary contacts or aesthetic objectives.

### Relaxation opptions
- Allow one cell uncovered/overcovered with heavy penalty to explore near‑misses
- Restrict orientations to reduce search for a beginner variant

## 3. Extra

### Learning Connections
This problem integrates:
- **NoOverlap**: disjunctive non‑intersection of piece masks
- **Set cover**: exact covering of target silhouette
- **Symmetry breaking**: fix one large triangle to a canonical corner

### Industry Relevance
Polygon packing is relevant to layout, cutting, and manufacturing nesting.
- **Cutting stock**: minimize waste
- **PCB/IC layout**: placement without overlap
- **Additive manufacturing**: nesting shapes efficiently

### Extensions and Variations
- Alternate silhouettes (animals) or partial‑fill challenges
- Finer grids and continuous rotations (approximate with more orientations)
- Piece defects (missing one small triangle) to test robustness

**Advanced Challenges:**
1. Continuous rotation modeling with geometric NoOverlap
2. Multi‑silhouette solver that enumerates diverse solutions
3. Generator: select silhouettes with unique solutions

**Related Problems:**
- Pentomino tiling
- Bin packing with shapes
- Jigsaw puzzle assembly

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: coarse grid and limited orientations
- Intermediate: full orientation set with symmetry breaking
- Advanced: continuous rotations and tolerance modeling

**Implementation Hints:**
- Precompute placement masks and conflicts for speed; add allDifferent across (p) to ensure exactly one orientation is chosen.
- Break symmetry by fixing one large triangle orientation and location range.
- Use a fine enough lattice (e.g., halves) to represent all tangram edges and avoid geometry rounding issues.

---


