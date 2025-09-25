# Closed Knight’s Tour on 8×8 with Obstacles (Hard)

## Question Metadata
- **Problem Category**: Graph/Path
- **Question Number**: GRP-120
- **Difficulty Level**: Hard
- **Learning Objective**: Model a Hamiltonian cycle under knight moves with optional blocked cells
- **Related Topics**: Circuit/Path, NoOverlap, Symmetry Breaking, Soft Constraints
- **Estimated Time**: 100 minutes
- **Taga**: [knights-tour, hamiltonian, chess, puzzle]

---

## 1. Problem Framing

The knight’s tour asks for a sequence of knight moves that visits every square exactly once. A closed tour returns to the starting square, forming a Hamiltonian cycle on the knight‑move graph. This problem sets a tour on an 8×8 board with a small set of blocked squares, making existence non‑trivial. You must determine whether a closed tour exists and produce it if so.

### Scenario: 8×8 with blocked cells

Let blocked squares B⊂{1..8}×{1..8} (e.g., B={(4,4),(5,5)}). Build the knight‑move graph over V={(i,j)∉B}. Seek a Hamiltonian cycle visiting all nodes in V exactly once and returning to start.

### Given Information:

**Data/Parameters Section**
- Board V with size up to 64−|B|
- Edges E between knight‑move pairs
- Binary decision x[u,v] for directed edges (u→v)

### Constraints:

**Constraint Categories**
1. Degree: for each node u, Σ_v x[u,v] = 1 and Σ_v x[v,u] = 1
2. Subtour elimination: prevent cycles that do not include all nodes (use Circuit global or MTZ‑style constraints)
3. Blocked nodes: no edges to/from B

### Task/Objective:

Find a closed tour if possible; otherwise conclude infeasibility. Optionally minimize lexicographic order of the tour to break symmetry.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Hamiltonian cycle in a sparse graph defined by knight moves; use Circuit constraint or TSP‑style subtour elimination with order variables.

### Variable space
- x[u,v] ∈ {0,1} for directed edges; or successor s[u]∈V model
- u_order[u] for MTZ subtour elimination (1..|V|)

### Constraints
- Degree 1 in and out for each u; if using successor model, AllDifferent over successors and Circuit ensures single cycle
- Subtour elimination: MTZ or Circuit appropriate to solver
- Respect blocked set B

### Objective(s)
Feasibility; optional aesthetic objective (e.g., smooth path penalties not required)

### Relaxation opptions
- Allow an open tour (path) as a fallback (remove return‑to‑start)
- Reduce board size to 6×6 to test feasibility quickly

## 3. Extra

### Learning Connections
This problem integrates:
- **Circuit/Path**: Hamiltonian cycle modeling
- **Graph construction**: move‑graph creation under constraints
- **Symmetry breaking**: fix starting node, orientation

### Industry Relevance
Hamiltonian cycles under constraints encode inspection tours, drone surveillance, and sequencing with adjacency rules.
- **Inspection routing**: revisit start for depot tours
- **Robotics**: motion on restricted lattices
- **Testing**: path cover sequences

### Extensions and Variations
- Add colored cells that must be visited at specified steps
- Require visiting a subset twice (recharge nodes) using Cumulative
- Time windows on visits to emulate scheduling constraints

**Advanced Challenges:**
1. Use Circuit with successor variables for compactness; compare to MTZ
2. Prove infeasibility for certain blocked patterns
3. Generate blocked sets that preserve at least one closed tour

**Related Problems:**
- TSP Hamiltonian cycles
- N‑Queens and placement puzzles
- Graph path cover problems

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: open tour on 5×5 without blocks
- Intermediate: closed tour on 6×6
- Advanced: closed tour on 8×8 with blocked cells

**Implementation Hints:**
- Build the move graph once; use successor s[u] with Circuit to eliminate subtours naturally.
- Fix the starting node and break rotational symmetry by constraining s[start] to a canonical choice.
- If performance is tight, add degree‑2 pruning and parity checks to reduce branching.

---


