# Multi-Dimensional Knapsack with Conflicts (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-025
- **Difficulty Level**: Intermediate
- **Learning Objective**: Select items under multiple capacities and conflict graph
- **Related Topics**: Knapsack, atMost/atLeast, Table, Reified, Soft Constraints
- **Estimated Time**: 55 minutes
- **Taga**: [knapsack, conflicts, sustainability]

---

## 1. Problem Framing

A relief mission packs supplies into a cargo hold with limits on weight, volume, and CO₂ budget. Some items conflict (e.g., chemicals) or require co-selection (kits).

### Scenario: Select high-value items while respecting multiple constraints

### Given Information:

**[Data/Parameters Section]**
- Items I={1..120} with value v[i], weight w[i], volume u[i], carbon c[i]
- Capacities: Wmax, Umax, Cmax
- Conflict graph edges Cnf={(i,j)}; dependency pairs Dep={(i→j)}
- Priority categories with minimum counts per category

### Constraints:

**[Constraint Categories]**
1. **Capacities**: Σ w[i]·x[i] ≤ Wmax; Σ u[i]·x[i] ≤ Umax; Σ c[i]·x[i] ≤ Cmax
2. **Conflicts/Dependencies**: x[i]+x[j] ≤ 1 for (i,j)∈Cnf; x[i] ≤ x[j] for (i→j)
3. **atLeast/atMost**: Category quotas

### Task/Objective:

Maximize total value and prioritize lifesaving categories.

## 2. Problem design

### Domain
Binary selection per item with side constraints.

### Variable space
- x[i] ∈ {0,1}

### Constraints
- Capacity constraints across dimensions
- Conflict and dependency via table or direct constraints
- Category quotas via GCC or atLeast/atMost

### Objective(s)
Maximize Σ v[i]·x[i] + bonus for priority items; tie-break by weight slack.

### Relaxation opptions
Allow exceeding carbon budget by ε with large penalty; allow substitutes for dependencies.

## 3. Extra

### Learning Connections
- **Multi-constraint knapsack**
- **Reified** dependencies/conflicts
- **Soft** budget flexibility

### Industry Relevance
- **Humanitarian**: Maximize aid impact
- **Sustainability**: Carbon-aware packing
- **Safety**: Avoid conflicts

### Extensions and Variations
- Multiple cargos (bin packing variant)
- Temperature-controlled items
- Uncertain item availability

**Advanced Challenges:**
1. Multiple knapsacks with balance
2. Robust capacities
3. Stowage location constraints

**Related Problems:**
- Bin packing with conflicts
- Budgeted selection

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with atMost/atLeast
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Reified penalties

**Difficulty Scaling:**
- **Beginner**: 40 items
- **Intermediate**: 120 items
- **Advanced**: 300 items
