# Semiconductor Shortage Mitigation via Alternative Sourcing (Advanced)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-016
- **Difficulty Level**: Advanced
- **Learning Objective**: Model multi-commodity flows with risk quotas and lead times
- **Related Topics**: Multi-Commodity Flow, GCC, Table, Soft Constraints, Precedence
- **Estimated Time**: 90 minutes
- **Taga**: [supply-chain, semiconductors, resilience]

---

## 1. Problem Framing

An OEM assembles three product families requiring overlapping chip sets. Covid-era shortages persist, forcing alternative sourcing across foundries with varying yields, geopolitical risks, and lead times.

### Scenario: Allocate chip orders across suppliers, fabs, and assemblers

### Given Information:

**[Data/Parameters Section]**
- Components C = {MCU, PMIC, RF}; products P = {A,B,C}; BOM req[p,c]
- Suppliers S supply wafers to foundries F; yields y[s,f,c]
- Lead time L[s,f]; min order qty moq[s,f,c]
- Risk class r[s] ∈ {low,med,high}; max share per class q_r
- Assembly plants A with capacity cap[a]

### Constraints:

**[Constraint Categories]**
1. **Flow Conservation**: Supplier→Foundry→Assembly for each component
2. **Capacity**: cap at suppliers, foundries, assembly
3. **GCC**: Share of volume from each risk class ≤ q_r; per-region minimums

### Task/Objective:

Meet monthly demand by product with minimum cost and lateness; maximize resilience by diversifying sources.

## 2. Problem design

### Domain
Time-expanded network over weeks with discrete orders.

### Variable space
- x[s,f,c,t] ∈ ℤ≥0: wafer lots
- z[f,a,c,t] ∈ ℤ≥0: finished dies to assembly
- prod[a,p,t] ∈ ℤ≥0

### Constraints
- Flow balance with yields: z = y·x delayed by L[s,f]
- Assembly capacity and BOM: Σ_c req[p,c]·prod ≤ available dies
- GCC: risk-class volume distribution bounds
- Table for qualification: only qualified (s,f,c) combos allowed

### Objective(s)
Minimize cost + α·lateness + β·concentration_penalty; lexicographic: fill rate first.

### Relaxation opptions
Allow substitution between similar components with penalty; allow backorders with SLA penalties.

## 3. Extra

### Learning Connections
- **Multi-commodity flow** with yields and lead times
- **GCC** for diversification
- **Table** for qualifications

### Industry Relevance
- **Resilience**: Avoid single-source risk
- **Service**: Meet demand despite shortages
- **Cost**: Balance expedite and risk

### Extensions and Variations
- Dual-sourcing minimums
- Wafer-to-die binning yields
- Export control constraints

**Advanced Challenges:**
1. Scenario-based disruptions
2. Currency and tariff costs
3. Foundry cycle-time uncertainty

**Related Problems:**
- Network design
- Inventory allocation

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with flows and GCC
- **Alternative**: CP-SAT time-indexed flows
- **Extensions**: Robust optimization via scenarios

**Difficulty Scaling:**
- **Beginner**: 2 components, 2 suppliers
- **Intermediate**: 3 components, 3 suppliers
- **Advanced**: 5 components, 6 suppliers
