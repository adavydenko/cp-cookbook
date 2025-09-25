# Railcar Loading with HazMat Separation and Weight Balancing (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-074
- **Difficulty Level**: Intermediate
- **Learning Objective**: Load railcars with pallets/drums under hazmat separation and axle weight limits
- **Related Topics**: NoOverlap 2D, Weight Balancing, Table, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [rail, packing, hazmat, weight]

---

## 1. Problem Framing

A shipper must load mixed freight—including hazardous materials (HazMat)—into rail boxcars. Pallets/drums have footprints and weights; the railcar floor is discretized into bays. HazMat classes require separation buffers or incompatibility (e.g., flammables vs oxidizers). Car loading must satisfy axle weight balance and center‑of‑mass bounds. The objective is to select and place items into cars to maximize shipped value while respecting safety and balance rules.

### Scenario: Mixed HazMat outbound

Two 60‑ft boxcars with floor bays 1..N. Items include general freight, Class 3 (flammable liquids) drums, Class 5 (oxidizers), and limited quantity aerosols. Weight per item varies; some items stackable (2 high). Axle groups have max loads; center of mass must lie within a range around mid‑car. Aisle access must be maintained to doors.

### Given Information:

**Data/Parameters Section**
- Items I with size (w,h), weight wt[i], haz class hz[i], stackable flag, value val[i]
- Cars C with floor (W,H), axle groups with bounds, CoM admissible region
- Incompatibility table Inc(hz1,hz2) and required buffer δ between hazard classes
- Door clearance areas that must stay empty

### Constraints:

**Constraint Categories**
1. NoOverlap 2D: placed rectangles must not overlap or intrude into door clearances; stack if allowed
2. HazMat Separation/Table: if Inc(hz[i],hz[j]) then enforce δ buffer between items i,j
3. Weight/CoM: total weight per axle group within bounds; global center of mass within allowed polygon
4. Selection: each item loaded at most once; optional multi‑car splitting

### Task/Objective:

Maximize Σ val[i]·loaded[i] − penalties for balance deviation and small buffer violations (if soft), subject to all hard constraints.

## 2. Problem design

### Domain
2D (or discretized) floor packing with additional weight/balance and class separation constraints.

### Variable space
- x[i], y[i] positions; r[i] orientation; car[i]∈C; loaded[i]∈{0,1}
- CoM variables cmx[car], cmy[car]; axle loads load[g,car]

### Constraints
- diffn/noOverlap for items in the same car; respect door clearances
- Separation: Manhattan or Chebyshev distance ≥ δ for incompatible classes
- Axle loads computed from item weights and positions; within bounds
- CoM (cmx,cmy) within admissible region per car

### Objective(s)
Maximize Σ val[i]·loaded[i] − α·Σ balance_deviation − β·Σ buffer_slacks.

### Relaxation opptions
Allow limited buffer shortfalls with large penalties; allow minor CoM deviation with penalty; enable alternative orientation for fit.

## 3. Extra

### Learning Connections
- 2D packing plus physics (weight/balance)
- Hazard separation via table constraints
- Multi‑car selection and balancing

### Industry Relevance
- Safety compliance for HazMat shipments
- Optimized utilization of rail assets
- Reduced rework and damage risk

### Extensions and Variations
- Temperature‑sensitive goods with zone constraints
- Mixed rail/road transfer with door orientation
- Rolling horizon loading by arrival time

**Advanced Challenges:**
1. Non‑rectangular items with convex approximations
2. Dynamic axle compliance with suspension effects
3. Stacking stability with support ratios

**Related Problems:**
- Container loading with hazards
- Pallet loading with separation

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 40 items, 1 car, no stacking
- Intermediate: 90 items, 2 cars, stacking and classes
- Advanced: 200 items, 4 cars, complex separation

**Implementation Hints:**
- Discretize the floor to reduce search; pre‑place heavy items near center to meet CoM early.
- Encode separation by expanding bounding boxes for incompatible pairs (inflate by δ) to reuse diffn.
- Compute axle and CoM via linear expressions from positions; penalize small deviations to guide search.
