# 2D Strip Packing with Guillotine Cuts and Stability (Intermediate)

## Question Metadata
- **Problem Category**: Packing & Covering
- **Question Number**: PAC-106
- **Difficulty Level**: Intermediate
- **Learning Objective**: Pack rectangles into a fixed-width strip minimizing height with guillotine cuts and stability constraints
- **Related Topics**: Strip Packing, Guillotine Cuts, NoOverlap, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [strip-packing, guillotine, packing, stability]

---

## 1. Problem Framing

Given a set of rectangular items with widths and heights, place them within a strip of fixed width W and minimal height H subject to guillotine cutting patterns (only full‑length horizontal/vertical cuts). Some items can rotate; some must keep orientation. Add simple stability: heavy items should not be placed cantilevered on small supports; avoid tall columns of tiny pieces that cause toppling. The objective is to minimize strip height while respecting guillotine patterns and stability/spacing rules.

### Scenario: Cutting patterns for a saw line

Items (n≈60) with widths up to W/2. The saw enforces guillotine cuts. Certain groups must be kept together (adjacent) or separated. Edge clearance δ required at borders and between items.

### Given Information:

**Data/Parameters Section**
- Strip width W; decision height H to minimize
- Items i with sizes (w[i], h[i]), rotation rot[i]∈{0,1}
- Clearance δ; adjacency/separation sets Adj, Sep
- Weights wt[i] for stability scoring

### Constraints:

**Constraint Categories**
1. NoOverlap/Bounds: each placed rectangle lies within [0,W]×[0,H] with clearances; no overlaps
2. Guillotine Pattern: obtainable by a sequence of full‑length cuts; encode via slicing tree (binary) or regular grammar
3. Rotation: if rot[i]=0, fixed orientation; else may rotate (swap w/h)
4. Stability (soft): penalize large overhangs and tall stacks of small items; enforce adjacency/separation

### Task/Objective:

Minimize H + α·stability_penalty + β·violations (adj/sep) subject to feasibility.

## 2. Problem design

### Domain
Slicing tree representation (guillotine) with item assignment to leaves; geometric constraints for widths/heights; soft stability.

### Variable space
- Tree nodes with orientation (H/V) and cut positions
- Leaf assignment var leaf[i]; rectangle coordinates (x[i], y[i], w'[i], h'[i])
- Binary adjacency indicators for Adj/Sep

### Constraints
- Slicing tree recursion yields rectangles that partition the strip; items assigned to leaves
- Leaf sizes sum to parent dimension consistent with cut orientation
- NoOverlap derived from disjoint leaves; bounds within strip
- Stability proxy: penalize items whose support width below threshold relative to wt[i]

### Objective(s)
Minimize H + α·stability_penalty + β·adj/sep penalties.

### Relaxation opptions
Allow non‑guillotine placement with large penalty for diagnostics; permit small clearance shortfalls with penalty.

## 3. Extra

### Learning Connections
- Strip packing via slicing trees/regular constraints
- Soft stability metrics for practical feasibility
- Grouping constraints (adjacency/separation)

### Industry Relevance
- Wood/metal/glass cutting with guillotine saws
- Logistics pallet layout variants
- Manufacturability and safety considerations

### Extensions and Variations
- Multi‑strip allocation with batching
- Blade width (kerf) losses
- Mixed orientation constraints by material grain

**Advanced Challenges:**
1. Robust stability with center‑of‑mass checks
2. Multi‑objective height vs. number of cuts
3. Online strip packing with arrivals

**Related Problems:**
- Cutting stock with guillotine
- Container loading with slicing trees

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 20 items, no rotations
- Intermediate: 60 items, rotations, adj/sep
- Advanced: 150 items, kerf, multi‑strip planning

**Implementation Hints:**
- Encode guillotine via a recursive grammar: nodes split horizontally/vertically; enforce dimension sums and item assignment to leaves.
- Start with shelf/skyline heuristic to seed H; then refine with slicing tree decisions.
- Add stability proxies: minimum support ratio under each item; penalize violations to guide placement.
