# Semiconductor Supply Chain Allocation During Shortage (Intermediate)

## Question Metadata
- **Problem Category**: Capacity Planning (Supply allocation with priorities)
- **Question Number**: PLAN-18
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master capacity planning with supply constraints and priority allocation
- **Related Topics**: Supply Chain Management, Resource Scarcity, Priority Scheduling
- **Estimated Time**: 45 minutes
- **Tags**: capacity-planning, supply-chain, semiconductors, shortage-management, priority-allocation

---

## 1. Problem Framing

Global semiconductor shortages require strategic allocation of limited chip supplies across competing demands from different industries. The challenge is to distribute available semiconductor inventory to maximize economic impact while considering industry priorities, supply relationships, and long-term strategic goals.

### Scenario: Automotive Semiconductor Crisis Management

A major semiconductor distributor faces a critical shortage and must allocate limited chip inventory among 8 automotive manufacturers and 4 consumer electronics companies. Each customer has urgent production needs, different priority levels, and varying impact on the overall economy. The allocation must balance short-term customer satisfaction with long-term business relationships.

### Given Information:

**Customer Requirements (Monthly Chip Demand):**
- Auto Manufacturer A: 10,000 units (Priority: Critical - Medical vehicles)
- Auto Manufacturer B: 15,000 units (Priority: High - Electric vehicles)  
- Auto Manufacturer C: 12,000 units (Priority: Medium - Traditional vehicles)
- Auto Manufacturer D: 8,000 units (Priority: High - Autonomous vehicles)
- Auto Manufacturer E: 20,000 units (Priority: Medium - Luxury vehicles)
- Electronics Company F: 25,000 units (Priority: Low - Gaming consoles)
- Electronics Company G: 18,000 units (Priority: Medium - Smartphones)
- Electronics Company H: 22,000 units (Priority: Low - Smart TVs)
- Electronics Company I: 30,000 units (Priority: Medium - Laptops)
- Medical Device Company J: 5,000 units (Priority: Critical - Life support)
- Telecom Company K: 16,000 units (Priority: High - 5G infrastructure)
- Defense Contractor L: 7,000 units (Priority: Critical - Military systems)

**Supply Constraints:**
- Total Available Inventory: 120,000 units per month
- Minimum allocation per customer: 30% of requested amount
- Maximum allocation per customer: 100% of requested amount
- Contract commitments require serving all Critical priority customers at 80%+ of demand

### Constraints:

**Supply Constraints**
1. **Total Capacity**: Cannot allocate more than 120,000 units total
2. **Minimum Service**: Each customer must receive at least 30% of requested amount
3. **Critical Priority**: Critical customers must receive at least 80% of demand

**Business Constraints**
4. **Relationship Maintenance**: High priority customers should receive at least 60% of demand
5. **Sector Balance**: Automotive sector should receive at least 40% of total allocation
6. **Contract Fulfillment**: Existing contracts limit flexibility for some customers

### Task/Objective:

Allocate semiconductor inventory to maximize weighted customer satisfaction while respecting all supply and business constraints.

## 2. Problem design

### Domain

Customer set C = {A, B, C, D, E, F, G, H, I, J, K, L}
Priority levels P = {Critical, High, Medium, Low}
Allocation range per customer: [0.3 × demand[c], demand[c]]

### Variable space

- `allocation[c]` ∈ [0.3 × demand[c], demand[c]]: Units allocated to customer c
- `satisfaction[c]` ∈ [0.3, 1.0]: Satisfaction ratio for customer c
- `sector_allocation[s]` ∈ [0, 120000]: Total allocation per sector s

### Constraints

1. **Total Supply Constraint**:
   ```
   sum(allocation[c] for c in C) ≤ 120000
   ```

2. **Minimum Service Levels**:
   ```
   For each customer c:
   allocation[c] ≥ 0.3 × demand[c]
   ```

3. **Critical Priority Requirements**:
   ```
   For each customer c with priority = Critical:
   allocation[c] ≥ 0.8 × demand[c]
   ```

4. **High Priority Service**:
   ```
   For each customer c with priority = High:
   allocation[c] ≥ 0.6 × demand[c]
   ```

5. **Automotive Sector Minimum**:
   ```
   sum(allocation[c] for c in {A,B,C,D,E}) ≥ 0.4 × 120000
   ```

6. **Satisfaction Calculation**:
   ```
   For each customer c:
   satisfaction[c] = allocation[c] / demand[c]
   ```

### Objective(s)

Maximize weighted customer satisfaction:
```
maximize sum(priority_weight[c] × satisfaction[c] for c in C)
where priority_weight = {Critical: 10, High: 5, Medium: 2, Low: 1}
```

### Relaxation options

If infeasible:
1. Reduce minimum service level from 30% to 20%
2. Negotiate emergency supply increase to 140,000 units
3. Allow critical customers to receive 75% instead of 80%
4. Extend allocation period to reduce monthly constraints

## 3. Extra

### Learning Connections

This problem integrates:
- **Capacity Planning**: Resource allocation under scarcity
- **Priority Systems**: Weighted objective functions
- **Constraint Hierarchies**: Hard vs soft constraint management

### Industry Relevance

Semiconductor allocation problems are important because:
- **Economic Impact**: Chip shortages affect multiple critical industries
- **Strategic Planning**: Long-term supplier relationships require careful management
- **Crisis Management**: Effective allocation minimizes broader economic disruption

### Extensions and Variations

**Advanced Challenges:**
1. **Multi-Period Planning**: Extend allocation across multiple months with inventory carryover
2. **Supply Uncertainty**: Handle probabilistic supply availability
3. **Substitution Options**: Allow alternative chip types with different specifications

**Related Problems:**
- Hospital bed allocation during emergencies
- Vaccine distribution priority systems
- Raw material allocation in manufacturing

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 customers, 2 priority levels, simple constraints
- **Intermediate**: 12 customers, 4 priority levels, sector requirements (current)
- **Advanced**: 20+ customers, multiple chip types, dynamic priorities

**Implementation Hints:**
- Start with critical customers and work down by priority
- Use weighted objective to reflect business importance
- Consider using soft constraints for business relationship requirements
- Model sector allocations as derived variables for clarity

---
