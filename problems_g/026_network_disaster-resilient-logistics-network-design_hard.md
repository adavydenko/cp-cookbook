# Disaster-Resilient Logistics Network Design (Hard)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-026
- **Difficulty Level**: Hard
- **Learning Objective**: Design a survivable network with k-disjoint paths and scenario robustness
- **Related Topics**: Survivable Network, Multi-commodity Flow, Precedence, GCC, Soft Constraints
- **Estimated Time**: 110 minutes
- **Taga**: [disaster, resilience, logistics, network]

---

## 1. Problem Framing

A relief agency must choose warehouses and transport links to serve 80 demand points under flood and earthquake scenarios. The network must provide two disjoint paths from warehouses to each demand point.

### Scenario: Facility selection and arc hardening with robust flows

### Given Information:

**[Data/Parameters Section]**
- Candidate warehouses W with open cost open[w], capacity cap[w]
- Arcs E with base capacity cap[e], hardening cost hard[e] that increases capacity and reduces failure probability
- Demands D nodes with demand dem[d]
- Scenarios Ω with arc failures F_ω ⊆ E
- k=2 disjoint (edge-disjoint) paths requirement

### Constraints:

**[Constraint Categories]**
1. **Facility Location**: y[w] ∈ {0,1} decide open; flow only from open warehouses
2. **k-Disjoint Paths**: For each d, ensure two edge-disjoint feasible paths from some w∈W with capacity for dem[d]
3. **Scenario Robustness**: For each ω∈Ω, flows must satisfy demand considering failed arcs

### Task/Objective:

Minimize total cost (open + hardening + transport) while meeting robustness criteria.

## 2. Problem design

### Domain
Network design with scenario-indexed flows and disjointness constraints.

### Variable space
- y[w] ∈ {0,1}; z[e] ∈ {0,1}: harden arc e
- f[e,d,ω] ≥ 0: flow of commodity d on arc e in scenario ω

### Constraints
- Capacity: Σ_d f[e,d,ω] ≤ cap[e] + z[e]·boost[e]
- Disjointness: path selection encoded via cut constraints or flow decomposition with edge usage indicators
- Demand satisfaction per scenario

### Objective(s)
Minimize Σ open[w]·y[w] + Σ hard[e]·z[e] + Σ transport_cost·f.

### Relaxation opptions
Allow unmet demand up to ε with large penalty; allow only 1 path in low-risk regions.

## 3. Extra

### Learning Connections
- **Survivable network design**
- **Multi-commodity flows** with scenarios
- **GCC** for regional warehouse quotas

### Industry Relevance
- **Preparedness**: Serve during disasters
- **Cost**: Strategic hardening
- **Equity**: Geographic service levels

### Extensions and Variations
- Vehicle fleet routing coupling
- Budget-limited variants
- Time-phased recovery

**Advanced Challenges:**
1. Node failures and depot fortification
2. Uncertain demands
3. Multi-modal transport

**Related Problems:**
- Hub-and-spoke design
- Spanning network with survivability

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc flows with scenarios
- **Alternative**: CP-SAT with path constraints
- **Extensions**: Benders-like cuts for disjointness

**Difficulty Scaling:**
- **Beginner**: 20 demand points, 2 warehouses
- **Intermediate**: 50 demand points, 4 warehouses
- **Advanced**: 80 demand points, 6 warehouses
