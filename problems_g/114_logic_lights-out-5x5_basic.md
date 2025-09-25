# Lights Out 5×5 with Parity Modeling (Basic)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-114
- **Difficulty Level**: Basic
- **Learning Objective**: Encode Lights Out as a 0/1 system with neighborhood toggles and parity constraints
- **Related Topics**: Reified Parity, Linear Mod 2, Element, Soft Constraints
- **Estimated Time**: 45 minutes
- **Taga**: [lights-out, parity, puzzle, grid]

---

## 1. Problem Framing

Lights Out is a grid puzzle where toggling a cell flips its state and that of its orthogonal neighbors. Given an initial on/off pattern, the goal is to find a set of presses (at most once per cell) that turn all lights off. This problem asks you to model the 5×5 version as a system of parity constraints and solve or prove infeasibility for a given start pattern.

### Scenario: Small instance with a classic start pattern

Grid indices (r,c) with r,c∈{1..5}. Initial on‑cells S include the central plus sign: {(3,3),(2,3),(4,3),(3,2),(3,4)}. Pressing (r,c) flips itself and N,S,E,W neighbors if present. Find press decisions p[r,c]∈{0,1} to make all cells off.

### Given Information:

**Data/Parameters Section**
- Grid size 5×5
- Initial state s[r,c]∈{0,1}: 1 means on
- Neighborhood N(r,c) = {(r,c),(r−1,c),(r+1,c),(r,c−1),(r,c+1)} inside bounds

### Constraints:

**Constraint Categories**
1. Parity per cell: final[r,c] = s[r,c] ⊕ (Σ_{(i,j)∈N(r,c)} p[i,j] mod 2) = 0
2. Press once per cell: p[r,c]∈{0,1}
3. Optional: minimize number of presses for elegance

### Task/Objective:

Find a press pattern p that solves the puzzle, optionally with minimum presses.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Binary variables with linear equations over GF(2) or equivalent parity constraints; objective is linear over integers (press count).

### Variable space
- p[r,c] ∈ {0,1}
- final[r,c] ∈ {0,1} (may be omitted if modeling parity directly)

### Constraints
- For each cell, enforce parity: s[r,c] + Σ_{N(r,c)} p ≡ 0 (mod 2)
- If solver lacks mod‑2, use pairwise reifications or encode with XOR primitives

### Objective(s)
Feasible solution; optional min Σ p[r,c].

### Relaxation opptions
- Allow one cell to remain lit (soft) with penalty to see near‑solutions
- Penalize presses near edges to bias shapes

## 3. Extra

### Learning Connections
This problem integrates:
- **Parity/XOR**: modeling modular constraints
- **Neighborhood effects**: local coupling across the grid
- **Optimization**: minimal‑press solution as an objective

### Industry Relevance
Switching and toggling systems map to error‑correcting codes and circuit testing.
- **Coding theory**: parity checks
- **Digital logic**: XOR networks
- **Operations**: local intervention planning

### Extensions and Variations
- Larger grids; wraparound torus neighborhood
- Weighted presses; non‑uniform neighborhoods
- Puzzle generation: design start states with unique minima

**Advanced Challenges:**
1. Prove uniqueness by showing linear system has 1 solution
2. Add diagonals and compare solvability structure
3. Compute nullspace dimension and enumerate equivalent press sets

**Related Problems:**
- Nonogram and pixel puzzles (grid logic)
- Set cover formulations of toggling
- Circuit SAT with XOR clauses

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 3×3 grid
- Intermediate: 5×5 with min‑press objective
- Advanced: 7×7 with weighted presses and toroidal wrap

**Implementation Hints:**
- Build N(r,c) once and reuse; parity can be linearized with auxiliary sums and XOR.
- To minimize presses, use a simple linear objective; symmetry can be broken by fixing first‑row decisions.
- Gaussian elimination over GF(2) provides insight; keep CP formulation consistent with XOR semantics.

---


