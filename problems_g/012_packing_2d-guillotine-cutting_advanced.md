# 2D Guillotine Cutting with Grain and Defects (Advanced)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-012
- **Difficulty Level**: Advanced
- **Learning Objective**: Model 2D cutting with guillotine constraints and defect avoidance
- **Related Topics**: NoOverlap, Precedence, Regular/Grammar, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [cutting-stock, wood, guillotine, defects]

---

## 1. Problem Framing

A furniture plant cuts boards into parts with grain direction requirements. Raw boards have defects (knots) to avoid. Cuts must be guillotine (full-length) with limited kerf.

### Scenario: Pattern generation with quality constraints

### Given Information:

**[Data/Parameters Section]**
- Parts P with sizes (w,h), demand d[p], grain dir g[p]
- Boards B with size (W,H), defects as rectangles D_b
- Kerf k; max number of stages S

### Constraints:

**[Constraint Categories]**
1. **Guillotine**: Cuts follow recursive pattern encoded by a grammar/regular constraint
2. **NoOverlap**: Parts cannot overlap each other or defects
3. **Precedence**: Stage limits and cut ordering

### Task/Objective:

Minimize number of boards used and total trim loss; output cut patterns.

## 2. Problem design

### Domain
Hierarchical cuts represented by slicing trees.

### Variable space
- Pattern tree decisions (split orientation, positions)
- y[p,b,n] ∈ {0,1}: part p on board b at node n

### Constraints
- Regular/Grammar enforces guillotine sequences
- Grain direction alignment
- NoOverlap on placements; kerf allowances

### Objective(s)
Minimize boards and waste; secondary minimize defect adjacency penalties.

### Relaxation opptions
Allow limited non-guillotine cuts with penalty; allow back-rotation for symmetric parts.

## 3. Extra

### Learning Connections
- **Regular/Grammar**: Encode guillotine patterns
- **NoOverlap**: Placement feasibility
- **Precedence**: Stage sequencing

### Industry Relevance
- **Yield**: Less waste
- **Quality**: Avoid defects
- **Speed**: Compatible with industrial cutters

### Extensions and Variations
- Multiple board sizes and costs
- Demand uncertainty
- Multi-objective: yield vs. setup times

**Advanced Challenges:**
1. Mixed orientation parts
2. Tool wear and kerf growth
3. Parallel saws with shared loads

**Related Problems:**
- Cutting stock
- Nesting

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with regular/grammar
- **Alternative**: OR-Tools CP-SAT with custom automata
- **Extensions**: Column generation interface

**Difficulty Scaling:**
- **Beginner**: 10 parts, 2 boards
- **Intermediate**: 40 parts, 8 boards
- **Advanced**: 120 parts, 20 boards
