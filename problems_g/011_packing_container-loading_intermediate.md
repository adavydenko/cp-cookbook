# Container Loading with Stack Stability (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-011
- **Difficulty Level**: Intermediate
- **Learning Objective**: Model 3D packing with stacking constraints and center-of-mass
- **Related Topics**: NoOverlap (3D), Cumulative, Table, Reified, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [packing, logistics, container, stability]

---

## 1. Problem Framing

An exporter must pack 120 boxes of varying sizes and fragility into two 40-foot containers. Items have orientation options, stacking limits, and weight.

### Scenario: 3D loading under stability and fragility constraints

### Given Information:

**[Data/Parameters Section]**
- Items I = {1..120}; sizes (lx, ly, lz), weight w[i], orientation set O[i]
- Containers C = {c1, c2}; inner dims (L, W, H), max weight Wmax
- Stacking: fragile[i] ∈ {0,1}; max stack height per footprint
- Center of mass must lie within central 80% footprint

### Constraints:

**[Constraint Categories]**
1. **NoOverlap (3D)**: Axis-aligned placement with orientation selection
2. **Cumulative**: Weight per floor section ≤ sectional limit
3. **Stability**: Support ratio ≥ θ for each item; fragile items on top only

### Task/Objective:

Minimize number of containers used then minimize unused volume; output placements and orientations.

## 2. Problem design

### Domain
3D coordinate assignment with orientation and support variables.

### Variable space
- x[i], y[i], z[i] ∈ ℤ; o[i] ∈ O[i]
- u[i,c] ∈ {0,1}: item i in container c
- sup[i] ∈ [0,1]: support ratio (discretized)

### Constraints
- NoOverlap among items assigned to same container
- Items inside bounds and weight limits
- Support: sup[i] ≥ θ; fragile[i] ⇒ z[i] ≥ z[j] for supporting j
- Center-of-mass region constraint

### Objective(s)
Lexicographic: minimize containers, then empty space, then penalize low support.

### Relaxation opptions
Allow small overhang with penalty; allow at most 5% overweight with large penalty.

## 3. Extra

### Learning Connections
- **NoOverlap 3D**: Core geometric packing
- **Cumulative**: Weight sections
- **Reified/Table**: Orientation options and fragility

### Industry Relevance
- **Cost**: Fewer containers = savings
- **Safety**: Stable stacks prevent damage
- **Sustainability**: Higher fill rates reduce emissions

### Extensions and Variations
- Multi-container selection with setup costs
- Load/unload precedence (last-in-first-out)
- Temperature-controlled zones

**Advanced Challenges:**
1. Mixed pallets and loose cartons
2. Crane lift center-of-mass bounds
3. Rolling horizon packing for daily orders

**Related Problems:**
- Bin packing
- Pallet loading

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: CP-SAT with noOverlap2D/3D
- **Alternative**: MiniZinc with diffn
- **Extensions**: Discretized support via table/element

**Difficulty Scaling:**
- **Beginner**: 30 items, 1 container
- **Intermediate**: 120 items, 2 containers
- **Advanced**: 300 items, 3–4 containers
