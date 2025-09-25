# Domino Tiling of Checkerboard with Two Missing Corners (Basic)

## Question Metadata
- **Problem Category**: Graph/Matching
- **Question Number**: GRP-116
- **Difficulty Level**: Basic
- **Learning Objective**: Formulate grid domino tiling as a perfect matching; detect infeasibility via parity
- **Related Topics**: Bipartite Matching, atMost/atLeast, NoOverlap, Proof of Infeasibility
- **Estimated Time**: 45 minutes
- **Taga**: [domino, matching, bipartite, puzzle]

---

## 1. Problem Framing

Consider an 8×8 checkerboard where two opposite corner squares are removed. Can the remaining 62 squares be tiled by 31 dominos (each covering two orthogonally adjacent squares)? Model this as a matching problem and determine feasibility. This classic puzzle illustrates how modeling can expose structural impossibility.

### Scenario: Opposite corners removed

Let board squares be nodes; potential domino placements are edges between orthogonally adjacent nodes. Opposite corner removal yields unequal counts of black vs white squares under checkerboard coloring.

### Given Information:

**Data/Parameters Section**
- Grid V={(r,c)|r,c∈{1..8}} minus corners (1,1) and (8,8)
- Edge set E between orthogonally adjacent squares
- Match decision m[e]∈{0,1}

### Constraints:

**Constraint Categories**
1. Matching: for each square v, Σ_{e incident to v} m[e] ≤ 1
2. Cover: Σ_{e} m[e] = |V|/2 (if feasible)
3. Board structure: edges only where both endpoints exist

### Task/Objective:

Determine feasibility. If infeasible, provide a modeling‑based explanation (e.g., parity imbalance) and explore which single corner removal would make tiling possible.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Bipartite matching on a grid graph; parity (coloring) arguments connect to necessary conditions for perfect matching.

### Variable space
- m[e] ∈ {0,1} for e∈E
- u[v] ∈ {0,1} uncovered indicators (optional)

### Constraints
- Degree ≤1 at each v; Σ m[e] = 31 sought
- If using uncovered variables: Σ_{e incident v} m[e] + u[v] = 1 and minimize Σ u[v]

### Objective(s)
Feasibility; alternative objective: minimize uncovered squares to quantify deficit.

### Relaxation opptions
- Allow a single 2×1 tromino (size‑2+1) with large penalty to test near‑tilings
- Add or move one removed corner to study sensitivity

## 3. Extra

### Learning Connections
This problem integrates:
- **Matching**: domino tiling as perfect matching
- **Parity reasoning**: necessary conditions for feasibility
- **Sensitivity**: structural changes to restore feasibility

### Industry Relevance
Tiling/covering maps to layout and resource pairing problems.
- **Manufacturing**: pairwise placement
- **Crew pairing**: adjacency feasibility
- **Facility layout**: footprint coverability

### Extensions and Variations
- Remove adjacent corners instead and test feasibility
- Non‑rectangular regions or holes inside the board
- Weighted dominos to prefer certain orientations

**Advanced Challenges:**
1. Prove infeasibility by counting black/white squares after removals
2. Generalize to m×n boards and characterize removable pairs
3. Enumerate all perfect tilings for the full 8×8

**Related Problems:**
- Pentomino tiling
- Set cover with pairwise tiles
- Graph perfect matching existence

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 6×6 with no removal
- Intermediate: 8×8 with one corner removed
- Advanced: 8×8 with holes and weighted preferences

**Implementation Hints:**
- Color the board bipartitely; count black and white squares to check necessary conditions quickly.
- Build E by adjacency; degree constraints enforce disjointness; cover objective checks exact tiling.
- Use uncovered‑square variables to obtain a quantitative infeasibility certificate (min uncovered > 0).

---


