# 2D Palletization with Layer Patterns (Basic)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-034
- **Difficulty Level**: Basic
- **Learning Objective**: Place boxes on pallets with orientation and layer patterns
- **Related Topics**: NoOverlap 2D, atMost/atLeast, Table, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [palletization, packing, logistics]

---

## 1. Problem Framing

A warehouse must load SKUs onto pallets using brick or pinwheel layer patterns with box orientations. Aim to minimize the number of pallets and avoid overhang.

### Scenario: Simple 2D placement with pattern choices

### Given Information:

**[Data/Parameters Section]**
- Pallet size (W,H); max height converted to layers Lmax
- Boxes i with (w[i],h[i]) and allowed orientations O[i]
- Pattern types P ∈ {brick, pinwheel}; per-layer pattern consistency
- Overhang tolerance ε

### Constraints:

**[Constraint Categories]**
1. **NoOverlap 2D**: diffn on placements within pallet bounds
2. **Pattern Consistency**: Each layer selects 1 pattern; placements follow pattern rules
3. **atMost/atLeast**: Min boxes per layer for stability; limit orientation frequency

### Task/Objective:

Minimize pallets used then minimize empty space.

## 2. Problem design

### Domain
2D coordinates per box with layer index and orientation.

### Variable space
- x[i], y[i] ∈ ℤ; o[i] ∈ O[i]; layer[i] ∈ {1..Lmax}
- open[pallet] ∈ {0,1}

### Constraints
- diffn within each pallet; bounds without overhang > ε
- Pattern constraints via table of valid positions

### Objective(s)
Lexicographic: minimize pallets, then unused area.

### Relaxation opptions
Allow small overhang with penalty; allow mixed patterns per layer with cost.

## 3. Extra

### Learning Connections
- **NoOverlap 2D** basic
- **Table** for pattern positions
- **Soft** penalties for stability

### Industry Relevance
- **Speed**: Fast loading
- **Safety**: Stable stacks
- **Cost**: Fewer pallets

### Extensions and Variations
- Mixed pallet SKUs
- Pallet exchange standards
- Wrap tension constraints

**Advanced Challenges:**
1. Truck loading coupling
2. Crush strength limits
3. Slip-sheets and interlayers

**Related Problems:**
- Bin packing 2D
- Container loading

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc diffn
- **Alternative**: OR-Tools CP-SAT 2D noOverlap
- **Extensions**: Pattern tables

**Difficulty Scaling:**
- **Beginner**: 30 boxes
- **Intermediate**: 100 boxes
- **Advanced**: 300 boxes
