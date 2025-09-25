# Register Allocation via Graph Coloring with Spilling (Intermediate)

## Question Metadata
- **Problem Category**: Graph Coloring & CSP
- **Question Number**: GRP-096
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate temporaries to limited registers using interference graphs and spill decisions
- **Related Topics**: Graph Coloring, Precedence/Liveness, atMost/atLeast, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [compiler, registers, graph-coloring, spilling]

---

## 1. Problem Framing

Compilers map program temporaries to a limited set of CPU registers. Two temporaries that are live at the same program point interfere and cannot share a register. If registers are insufficient, some temporaries must be spilled to memory (costly). The task is to color the interference graph with K colors (registers), optionally inserting spill decisions, to minimize spill cost and move costs (preference for coalescing copy-related nodes).

### Scenario: Basic block with live ranges and copy coalescing

Given a basic block’s liveness information: live ranges for temporaries, interference edges, and move pairs (t1←t2). There are K registers. Coalescing move-related temporaries onto the same register (if non-interfering) reduces moves. Some temporaries are precolored (fixed registers). Spilling incurs load/store cost per use.

### Given Information:

**Data/Parameters Section**
- Interference graph G=(V,E) over temporaries V
- K registers (colors); precolored set P⊆V with fixed color col[v]
- Move pairs M⊆V×V; spill cost c_spill[v] per temporary
- Preference weights w_move for coalescing successful pairs

### Constraints:

**Constraint Categories**
1. Coloring: for each edge (u,v)∈E, color[u] ≠ color[v] unless one is spilled
2. Precolored: for v∈P, color[v] = col[v]
3. Spill Decision: spill[v]∈{0,1}; if spill[v]=1 then v has no color; otherwise must be assigned a register in {1..K}
4. Coalescing Preference (soft): if (u,v)∈M and no interference, prefer color[u]=color[v]

### Task/Objective:

Minimize Σ_v c_spill[v]·spill[v] + α·Σ_{(u,v)∈M} 1[color[u]≠color[v]] subject to valid coloring.

## 2. Problem design

### Domain
Vertex coloring with optional removal (spill) and equality preferences for move-related pairs.

### Variable space
- color[v] ∈ {1..K} ∪ {⊥} indicating spill (⊥)
- spill[v] ∈ {0,1}

### Constraints
- If spill[v]=0 then color[v]∈{1..K}; else color[v]=⊥
- For each (u,v)∈E: not(spill[u]) ∧ not(spill[v]) ⇒ color[u]≠color[v]
- Precolored nodes fixed; forbid color assignment that conflicts with precolored neighbors unless they spill

### Objective(s)
Minimize total spill cost + move non-coalescing penalties.

### Relaxation opptions
Allow exceeding K by soft penalties (virtual registers) for diagnostics; allow partial coalescing under interference by inserting constrained copies (penalize).

## 3. Extra

### Learning Connections
- Graph coloring with soft equality constraints
- Trade-offs between spilling and coloring conflicts
- Precoloring and constraints propagation

### Industry Relevance
- Compiler backend optimization
- Performance vs code size trade-offs
- General coloring with node removal (budgeted coloring)

### Extensions and Variations
- Chordal approximations or coloring order heuristics
- Live-range splitting with partial spills
- Multi-bank registers (color classes)

**Advanced Challenges:**
1. Add SSA-based interference simplifications
2. Model rematerialization to reduce spill cost
3. Multi-objective: spill cost, move cost, and register pressure balance

**Related Problems:**
- Frequency assignment (coloring with distances)
- Timetabling (coloring conflicts across time)

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: small graph, K fixed, no precoloring
- Intermediate: precolored nodes and move pairs
- Advanced: large graphs with live-range splits

**Implementation Hints:**
- Use binary variables x[v,k] for color assignment; spill[v]=1 ⇒ Σ_k x[v,k]=0; otherwise Σ_k x[v,k]=1.
- Encode interference as x[u,k] + x[v,k] ≤ 1 for all k when both unspilled.
- Model coalescing penalty as Σ_k |x[u,k]−x[v,k]| ≥ 1; or simpler 1 − Σ_k x[u,k]x[v,k] via linearization.
