# Planar Map Coloring with Region Adjacency and Soft Preferences (Intermediate)

## Question Metadata
- **Problem Category**: Graph Coloring & CSP
- **Question Number**: GRP-101
- **Difficulty Level**: Intermediate
- **Learning Objective**: Color a planar map with limited colors under adjacency, soft preferences, and balance
- **Related Topics**: Graph Coloring, GCC, atMost/atLeast, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 70 minutes
- **Taga**: [map-coloring, planar, graph-coloring, preferences]

---

## 1. Problem Framing

Given a planar map partitioned into regions (states/districts), assign one of K colors to each region so that adjacent regions have different colors. Add soft preferences: some neighboring pairs prefer distinct specific colors; some regions prefer/avoid certain colors for thematic reasons. Balance color usage approximately equally across all regions. The objective is to produce a valid coloring minimizing preference violations and imbalance.

### Scenario: State map with thematic palettes

A map has 48 regions with adjacencies. Use K=4 colors. Tourist regions prefer warm colors; industrial regions prefer cool colors; neighboring capital districts should not both use color 1. Maintain near‑equal counts per color.

### Given Information:

**Data/Parameters Section**
- Graph G=(V,E) over regions V and adjacencies E
- Colors C={1..K}; region preferences pref[v,c] (penalties) and forbidden[v,c]
- Pairwise soft constraints soft[(u,v,c1,c2)] adding penalty if u=c1 and v=c2
- Balance target |V|/K per color

### Constraints:

**Constraint Categories**
1. Adjacency: for each (u,v)∈E, color[u]≠color[v]
2. Forbidden: color[v]≠c where forbidden[v,c]=1
3. Balance (soft/GCC): counts per color near |V|/K
4. Soft Pairs: penalize specific disfavored neighboring color pairs

### Task/Objective:

Minimize total penalty from preferences, soft pairs, and imbalance subject to proper coloring.

## 2. Problem design

### Domain
Vertex coloring with global count balance and regional/pair preferences.

### Variable space
- color[v]∈C for each region v
- count[c] region count per color; dev[c]≥0 deviation from target

### Constraints
- color adjacency constraints
- Forbidden colors per region
- count[c] = Σ_v 1[color[v]=c]; |count[c] − |V|/K| ≤ dev[c]

### Objective(s)
Minimize Σ_v pref[v,color[v]] + α·Σ dev[c] + β·Σ soft‑pair penalties.

### Relaxation opptions
Allow limited adjacency violations with huge penalty for debugging; allow slight imbalance with low penalty.

## 3. Extra

### Learning Connections
- Graph coloring with global cardinality
- Soft constraints for preferences
- Symmetry breaking by fixing one region’s color

### Industry Relevance
- Cartography and thematic maps
- Frequency assignment analogies
- Partition visualization with constraints

### Extensions and Variations
- Weighted edges (border importance)
- Multi‑palette across subregions
- Precolored regions and locked themes

**Advanced Challenges:**
1. Multi‑layer maps (regions within regions)
2. Color adjacency restrictions per edge
3. Interactive recoloring with minimal changes

**Related Problems:**
- Frequency assignment
- Timetabling colorings

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 20 regions, K=4
- Intermediate: 48 regions, K=4 with preferences
- Advanced: 100 regions, balance and many soft pairs

**Implementation Hints:**
- Use binary x[v,c] with adjacency constraints x[u,c]+x[v,c]≤1 for all edges and colors.
- Encode balance via GCC; linearize pairwise soft penalties with additional binaries for specific (u,v,c1,c2).
- Break symmetry by fixing the color of a reference region.
