# Radio Frequency Assignment with Interference Limits (Basic)

## Question Metadata
- **Problem Category**: Graph Coloring
- **Question Number**: GRP-014
- **Difficulty Level**: Basic
- **Learning Objective**: Model frequency assignment as graph coloring with distance constraints
- **Related Topics**: Graph Coloring, Table, atLeast/atMost, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [wireless, frequency, coloring]

---

## 1. Problem Framing

A small wireless network needs to assign channels to 20 access points to minimize interference.

### Scenario: Channel assignment on a conflict graph

### Given Information:

**[Data/Parameters Section]**
- Graph G=(V,E), |V|=20
- Channels C={1..6}; adjacency requires channel distance ≥ Δ
- Preferred channel sets pref[v]

### Constraints:

**[Constraint Categories]**
1. **Coloring**: Adjacent vertices have channels differing by ≥ Δ
2. **atMost/atLeast**: Distribution of channels across the network
3. **Table**: Forbidden pairs for specific legacy devices

### Task/Objective:

Minimize interference penalties and deviation from preferred channels; output channel per AP.

## 2. Problem design

### Domain
Discrete label assignment on a graph.

### Variable space
- x[v] ∈ C

### Constraints
- |x[u]-x[v]| ≥ Δ for (u,v)∈E
- atMost/atLeast per channel counts

### Objective(s)
Minimize Σ deviation penalties + α·soft violations at weak links.

### Relaxation opptions
Allow limited violations on low-traffic links with penalties.

## 3. Extra

### Learning Connections
- **Graph Coloring** core
- **Soft Constraints** for preferences
- **Table** for exceptions

### Industry Relevance
- **Performance**: Reduce interference
- **Scalability**: Extend to larger WLANs
- **Compatibility**: Handle legacy devices

### Extensions and Variations
- Add directional interference weights
- Multi-radio APs
- Dynamic spectrum access

**Advanced Challenges:**
1. Lagrangian channel balancing
2. Mobility and handoff constraints
3. DFS/RSS-based penalties

**Related Problems:**
- Exam timetabling
- Sudoku coloring view

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc coloring model
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Reified soft violations

**Difficulty Scaling:**
- **Beginner**: 12 APs, 4 channels
- **Intermediate**: 20 APs, 6 channels
- **Advanced**: 50 APs, 8 channels
