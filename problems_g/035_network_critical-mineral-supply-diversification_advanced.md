# Critical Mineral Supply Diversification Planning (Advanced)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-035
- **Difficulty Level**: Advanced
- **Learning Objective**: Allocate flows across regions with risk, ESG, and quotas
- **Related Topics**: Multi-commodity Flow, GCC, Table, Soft Constraints, Lexicographic
- **Estimated Time**: 90 minutes
- **Taga**: [minerals, lithium, cobalt, nickel, supply-chain]

---

## 1. Problem Framing

An EV manufacturer must source lithium, nickel, and cobalt from mines/refiners worldwide, considering quotas, ESG scores, and geopolitical risks, while feeding battery plants.

### Scenario: Multi-commodity sourcing with diversification and ESG constraints

### Given Information:

**[Data/Parameters Section]**
- Commodities C={Li,Ni,Co}; nodes: mines M, refiners R, plants P
- Capacities cap on arcs and nodes; costs; ESG scores esg[n]
- Regional risk classes with max share per class
- Product demand dem[p]

### Constraints:

**[Constraint Categories]**
1. **Flow Conservation** for each commodity
2. **Capacity**: Node/arc limits
3. **GCC**: Regional risk-share bounds; ESG minimum average score

### Task/Objective:

Meet plant demands with minimal cost subject to diversification and ESG; output flows.

## 2. Problem design

### Domain
Network with commodity-specific flows and constraints.

### Variable space
- f[e,c] ≥ 0 per arc and commodity
- y[n] for node activation if optional

### Constraints
- Conservation at each node, commodity-wise
- GCC on shares per region
- Table: only qualified mine→refiner pairs for each commodity

### Objective(s)
Lexicographic: minimize unmet demand, then cost, then risk concentration.

### Relaxation opptions
Allow shortfall ≤ ε with penalty; allow ESG exceptions with offset purchases cost.

## 3. Extra

### Learning Connections
- **Multi-commodity** flows
- **GCC** for diversification
- **Table** qualifications

### Industry Relevance
- **Sustainability**: ESG
- **Resilience**: Risk diversification
- **Cost**: Competitive sourcing

### Extensions and Variations
- Recycling streams
- Long-term contracts
- Carbon intensity constraints

**Advanced Challenges:**
1. Sanction scenarios
2. Weather-related disruptions
3. Price volatility

**Related Problems:**
- Supply network design
- Portfolio selection

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc flows + GCC
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Scenario robustness

**Difficulty Scaling:**
- **Beginner**: 2 commodities, 10 nodes
- **Intermediate**: 3 commodities, 20 nodes
- **Advanced**: 4+ commodities, 40 nodes
