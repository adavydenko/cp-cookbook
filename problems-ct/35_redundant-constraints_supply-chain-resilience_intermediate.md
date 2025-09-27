# Supply Chain Resilience Planning with Redundant Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Redundant Constraints (Constraint strengthening and propagation enhancement)
- **Question Number**: REDUND-35
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master redundant constraints for enhanced propagation and solver efficiency
- **Related Topics**: Redundant Constraints, Supply Chain Planning, Constraint Strengthening
- **Estimated Time**: 50 minutes
- **Tags**: redundant-constraints, supply-chain, resilience-planning, constraint-strengthening, propagation-enhancement

---

## 1. Problem Framing

Supply chain resilience planning requires robust optimization that can handle disruptions while maintaining efficiency. The challenge is to enhance constraint propagation using redundant constraints that don't change the feasible solution space but strengthen the constraint model, leading to faster solving and better bounds during optimization.

### Scenario: Global Electronics Supply Chain Disruption Planning

An electronics manufacturer must design a resilient supply chain for semiconductor components across 8 suppliers and 6 manufacturing plants, considering potential disruptions from geopolitical tensions, natural disasters, and pandemic-related shutdowns. The model uses redundant constraints to strengthen propagation and improve solving efficiency for this complex planning problem.

### Given Information:

**Supply Network:**
- Suppliers: S1 (Taiwan), S2 (Korea), S3 (Japan), S4 (China), S5 (USA), S6 (Germany), S7 (India), S8 (Malaysia)
- Manufacturing Plants: P1 (Mexico), P2 (Poland), P3 (Vietnam), P4 (Turkey), P5 (Brazil), P6 (Morocco)
- Component Types: CPU, GPU, Memory, Storage, Sensors (5 types)

**Supply Capacities (units/month):**
```
Supplier | CPU | GPU | Memory | Storage | Sensors | Risk Level
S1       | 1000| 800 | 1500   | 1200    | 900     | High
S2       | 800 | 1200| 1000   | 800     | 600     | Medium  
S3       | 600 | 400 | 800    | 1000    | 1200    | Low
S4       | 1500| 600 | 2000   | 1500    | 800     | High
S5       | 400 | 300 | 600    | 400     | 500     | Low
S6       | 300 | 200 | 400    | 600     | 400     | Low
S7       | 500 | 100 | 800    | 400     | 600     | Medium
S8       | 800 | 300 | 1000   | 800     | 700     | Medium
```

**Manufacturing Demands (units/month):**
```
Plant | CPU | GPU | Memory | Storage | Sensors
P1    | 400 | 300 | 600    | 500     | 400
P2    | 300 | 200 | 400    | 300     | 300
P3    | 500 | 400 | 800    | 600     | 500
P4    | 200 | 150 | 300    | 250     | 200
P5    | 350 | 250 | 500    | 400     | 350
P6    | 250 | 200 | 400    | 350     | 250
```

**Disruption Scenarios:**
- Geopolitical Risk: 50% capacity reduction for high-risk suppliers
- Natural Disaster: 80% capacity reduction for affected region
- Pandemic: 30% capacity reduction globally
- Single Point of Failure: Complete supplier shutdown

### Constraints:

**Primary Constraints**
1. **Supply Capacity**: Shipments cannot exceed supplier capacities
2. **Demand Satisfaction**: All plant demands must be met
3. **Resilience Requirements**: Survive single supplier failure

**Redundant Constraints (for enhanced propagation)**
4. **Aggregate Bounds**: Strengthen capacity and demand constraints
5. **Implied Resilience**: Additional constraints that follow from resilience requirements
6. **Flow Conservation**: Redundant material balance constraints

### Task/Objective:

Design supply allocation that minimizes cost while ensuring resilience, using redundant constraints to improve solving efficiency and solution quality.

## 2. Problem design

### Domain

Suppliers S = {S1, S2, ..., S8}
Plants P = {P1, P2, ..., P6}
Components C = {CPU, GPU, Memory, Storage, Sensors}
Scenarios R = {Normal, Geopolitical, Disaster, Pandemic, Single_Failure}

### Variable space

- `shipment[s][p][c]` ∈ [0, capacity[s][c]]: Units shipped from supplier s to plant p for component c
- `total_supply[s][c]` ∈ [0, capacity[s][c]]: Total supply from supplier s for component c
- `total_demand[p][c]` ∈ [demand[p][c], demand[p][c]]: Total demand at plant p for component c
- `backup_allocation[s][p][c]` ∈ [0, capacity[s][c]]: Emergency allocation paths

### Constraints

1. **Primary Supply Capacity Constraints**:
   ```
   For each supplier s and component c:
   sum(shipment[s][p][c] for p in P) ≤ capacity[s][c]
   ```

2. **Primary Demand Satisfaction**:
   ```
   For each plant p and component c:
   sum(shipment[s][p][c] for s in S) ≥ demand[p][c]
   ```

3. **Primary Resilience Requirement**:
   ```
   For each supplier s_fail and scenario where s_fail fails:
   sum(shipment[s][p][c] for s ≠ s_fail, p in P, c in C) ≥ 
   sum(demand[p][c] for p in P, c in C)
   ```

4. **Redundant Constraint: Aggregate Supply Bounds**:
   ```
   For each component c:
   sum(total_supply[s][c] for s in S) ≥ sum(demand[p][c] for p in P)
   
   This is implied by constraints 1 & 2 but strengthens propagation
   ```

5. **Redundant Constraint: Individual Plant Upper Bounds**:
   ```
   For each plant p and component c:
   sum(shipment[s][p][c] for s in S) ≤ 
   min(sum(capacity[s][c] for s in S), 2 * demand[p][c])
   
   Tighter bound than individual capacity constraints
   ```

6. **Redundant Constraint: Resilience Strengthening**:
   ```
   For each high-risk supplier s_risk ∈ {S1, S4}:
   sum(shipment[s][p][c] for s ≠ s_risk, p in P, c in C) ≥ 
   0.8 * sum(demand[p][c] for p in P, c in C)
   
   Stronger than single-failure constraint for risky suppliers
   ```

7. **Redundant Constraint: Flow Conservation**:
   ```
   For each component c:
   sum(shipment[s][p][c] for s in S, p in P) = 
   sum(total_demand[p][c] for p in P)
   
   Implied by supply/demand constraints but helps propagation
   ```

8. **Redundant Constraint: Supplier Diversification**:
   ```
   For each plant p and component c:
   count(s for s in S where shipment[s][p][c] > 0) ≥ 2
   
   Implied by resilience but explicitly enforces diversification
   ```

### Objective(s)

Minimize total supply chain cost including transportation and risk penalties:
```
minimize sum(cost[s][p][c] * shipment[s][p][c] for s,p,c) + 
         sum(risk_penalty[s] * total_supply[s][c] for s,c)
```

### Relaxation options

If infeasible:
1. Allow demand satisfaction at 95% instead of 100%
2. Reduce resilience requirement to survive top 6 suppliers (not all 8)
3. Permit temporary capacity expansion at 150% cost
4. Allow emergency procurement at 300% normal cost

## 3. Extra

### Learning Connections

This problem integrates:
- **Redundant Constraints**: Adding implied constraints for better propagation
- **Constraint Strengthening**: Tightening bounds without changing feasible region
- **Problem Decomposition**: Breaking complex problems into manageable constraint groups

### Industry Relevance

Supply chain redundant constraint problems are important because:
- **Solving Efficiency**: Redundant constraints can reduce solving time by 50-80% for large supply chain models
- **Solution Quality**: Better bounds during search lead to improved solutions
- **Resilience Planning**: Complex supply chains require sophisticated constraint models for reliability

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Redundant Constraints**: Add/remove redundant constraints based on search progress
2. **Learning Redundant Constraints**: Automatically identify useful implied constraints
3. **Multi-Objective Redundancy**: Redundant constraints for multiple objectives simultaneously

**Related Problems:**
- Manufacturing production planning with redundant capacity constraints
- Network design with redundant flow conservation
- Portfolio optimization with redundant risk bounds

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 4 suppliers, 3 plants, 2 components, basic redundant constraints
- **Intermediate**: 8 suppliers, 6 plants, 5 components, multiple redundancy types (current)
- **Advanced**: 20+ suppliers, 15+ plants, complex multi-level redundant constraints

**Implementation Hints:**
- Start with primary constraints, then systematically add redundant constraints
- Measure solving time with/without redundant constraints to validate improvements
- Focus redundant constraints on the most constrained parts of the problem
- Use domain-specific knowledge to identify meaningful implied constraints

---
