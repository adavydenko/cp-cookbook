# Air Cargo ULD Packing with CoG and Dangerous Goods Separation (Hard)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-038
- **Difficulty Level**: Hard
- **Learning Objective**: Pack items into aircraft ULDs with center-of-gravity, stacking, and dangerous goods constraints
- **Related Topics**: NoOverlap 3D, Cumulative, Table, Reified, Sequence/Stretch
- **Estimated Time**: 110 minutes
- **Taga**: [air-cargo, ULD, packing, dangerous-goods, aviation]

---

## 1. Problem Framing

Airlines consolidate freight into Unit Load Devices (ULDs) before loading aircraft. Each ULD has dimensional limits, max gross weight, and tie‑down points. Cargo includes general freight, perishables requiring temperature zones, and dangerous goods (DG) subject to IATA separation minima and segregation tables. The packing must respect stackability, maintain a center‑of‑gravity (CoG) within allowable bounds, and ensure that priority consignments are accessible for intermediate offloads. This problem integrates geometric placement, weight distribution, and categorical separation to produce flight‑ready ULD plans.

### Scenario: Mixed freight on a long‑haul flight

You are planning 3 PMC pallets and 2 AKH containers for a widebody aircraft. There are 180 consignments with heterogeneous sizes and weights; 12 are DG across multiple UN classes with required separations, 20 are perishables that must be within refrigerated zones (one ULD has active cooling), and 15 are priority items destined for the first intermediate stop. Aircraft trim requires each ULD’s CoG to lie within a manufacturer‑specified polygon and total weight within ±1% of target per position to aid overall balance.

### Given Information:

**[Data/Parameters Section]**
- ULD set U with dimensions, weight limits Wmax[u], and CoG admissible polygons Γ[u]
- Items I with sizes (lx,ly,lz), weight w[i], orientation set O[i]
- Categories cat[i] ∈ {general, perishable, DG‑class}, DG separation table sep[c1,c2] (min distance or barrier)
- Temperature zones per ULD and capacity limits; priority flag prio[i]
- Offload stop index stop[i] for multi‑stop flights

### Constraints:

**[Constraint Categories]**
1. **NoOverlap (3D)**: Axis‑aligned placement within ULD bounds with orientable items
2. **Cumulative/Weight**: Sum of w[i] in any floor section ≤ section_limit; global ≤ Wmax[u]
3. **Center‑of‑Gravity**: Weighted centroid of placed items ∈ Γ[u]
4. **DG Separation/Table**: sep[cat[i],cat[j]] enforced as min spacing or barrier assignments; incompatible items must not be co‑located
5. **Accessibility/Sequence**: Items offloaded earlier must be placed near edges/top; limit buried depth (stretch on z‑layers)

### Task/Objective:

Minimize number of ULDs used and trim deviations while prioritizing accessibility of early offloads and minimizing DG segregation violations. Output placements, orientations, and assigned ULD per item.

## 2. Problem design

### Domain
3D placement with additional continuous weight and centroid constraints, plus categorical separation rules.

### Variable space
- x[i], y[i], z[i] ∈ ℤ; o[i] ∈ O[i]; u[i] ∈ U
- cogx[u], cogy[u] continuous centroid variables
- layer[i] for accessibility sequencing

### Constraints
- diffn/noOverlap within each ULD; bounds with orientation
- CoG calculation using weighted averages; membership in polygon Γ[u]
- DG separation via table constraints or reified distance slacks
- Perishable items assigned to cooled ULDs or cooled zones; capacity respected
- Accessibility: layer/sequence constraints ensure offload order feasibility

### Objective(s)
Lexicographic: (1) minimize ULD count; (2) minimize total trim deviation and overweight; (3) minimize DG separation slack; (4) maximize accessibility for early stops.

### Relaxation opptions
Allow limited DG separation slack with large penalties; allow temporary CoG margin overshoot during packing but not final.

## 3. Extra

### Learning Connections
- **NoOverlap 3D** with orientation choices
- **Cumulative** and section weight modeling
- **Table/Reified** dangerous goods segregation

### Industry Relevance
- **Safety**: DG rules and trim are non‑negotiable
- **Efficiency**: Fewer ULDs reduce handling costs and aircraft fuel burn
- **Operations**: Faster intermediate offloads

### Extensions and Variations
- Pallet build‑up time windows with worker shifts
- Netting/strapping pattern feasibility
- Aircraft position mapping to global aircraft CoG targets

**Advanced Challenges:**
1. Mixed temperature control within ULDs
2. Curved fuselage walls (non‑rectangular bounds)
3. Vibration and tilt limits for sensitive cargo

**Related Problems:**
- Container loading with hazards
- Palletization with multi‑criteria

## 4. Implementation Notes

**Implementation Hints:**
- Start with a 2D baseline (x,y,orientation) and add z‑layering once placements are stable; this reduces early combinatorics. Then add CoG constraints and DG separations.
- Approximate CoG polygon membership with bounding boxes or supporting half‑planes; tighten later. Precompute per‑item moments to speed centroid calculations.
- Encode DG separations as either noOverlap with inflated safety boxes or distance slacks reified with large penalties; begin with strict separation to find feasible patterns.
- Enforce accessibility by assigning early‑offload items to higher layers or edge bands first; penalize buried depth.

**Difficulty Scaling:**
- **Beginner**: 60 items, 1–2 ULDs, no DG
- **Intermediate**: 120 items, 3 ULDs, some DG
- **Advanced**: 180 items, 5 ULDs, multiple DG classes


