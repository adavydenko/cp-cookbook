# Pandemic Supply Chain Risk-Cost Optimization (Intermediate)

## Question Metadata
- **Problem Category**: Table Constraints (Complex relationship modeling)
- **Question Number**: TABLE-22
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master table constraints for modeling complex multi-dimensional relationships
- **Related Topics**: Table Constraints, Supply Chain Risk, Multi-Dimensional Optimization
- **Estimated Time**: 50 minutes
- **Tags**: table-constraints, supply-chain, pandemic-response, risk-management, multi-dimensional

---

## 1. Problem Framing

Pandemic-resilient supply chains require careful balance of cost, delivery time, and risk factors across multiple suppliers and transportation modes. The challenge is to model complex relationships between supplier characteristics, shipping methods, and resulting cost-risk-time trade-offs using table constraints to capture real-world supply chain dynamics.

### Scenario: Medical Equipment Global Sourcing

A healthcare procurement organization needs to source critical medical equipment from global suppliers during pandemic conditions. Each combination of supplier, shipping method, and order quantity results in different cost, delivery time, and supply risk profiles that must be optimized considering current global disruption patterns.

### Given Information:

**Suppliers and Capabilities:**
- S1: US Domestic (High cost, low risk, fast delivery)
- S2: Mexico (Medium cost, medium risk, medium delivery)  
- S3: China (Low cost, high risk, slow delivery)
- S4: Germany (High cost, low risk, medium delivery)
- S5: India (Very low cost, very high risk, variable delivery)

**Shipping Methods:**
- Air Express: Fast, expensive, medium risk
- Air Standard: Medium speed, medium cost, low risk
- Sea Container: Slow, cheap, high risk during pandemic
- Land Transport: Medium speed, low cost, low risk (regional only)

**Supply Chain Relationship Table:**
```
[Supplier, Shipping, Quantity_Range, Cost_Per_Unit, Delivery_Days, Risk_Score, Reliability_%]
[S1, Air_Express, Small(1-100), 150, 2, 1, 98]
[S1, Air_Express, Medium(101-500), 140, 3, 1, 97]
[S1, Air_Express, Large(501+), 130, 4, 2, 95]
[S1, Air_Standard, Small, 120, 5, 1, 96]
[S1, Air_Standard, Medium, 110, 6, 1, 95]
[S1, Air_Standard, Large, 100, 7, 2, 94]
[S2, Air_Express, Small, 120, 4, 3, 92]
[S2, Air_Express, Medium, 110, 5, 3, 90]
[S2, Land_Transport, Small, 100, 3, 2, 94]
[S2, Land_Transport, Medium, 90, 4, 2, 93]
[S2, Land_Transport, Large, 80, 5, 3, 91]
[S3, Air_Express, Medium, 80, 8, 5, 85]
[S3, Air_Express, Large, 70, 10, 6, 80]
[S3, Sea_Container, Large, 50, 25, 8, 75]
[S4, Air_Express, Small, 140, 3, 2, 96]
[S4, Air_Express, Medium, 130, 4, 2, 95]
[S4, Air_Standard, Medium, 110, 7, 1, 97]
[S4, Air_Standard, Large, 100, 8, 1, 96]
[S5, Air_Express, Large, 60, 12, 7, 70]
[S5, Sea_Container, Large, 40, 30, 9, 65]
```

### Constraints:

**Supply Requirements**
1. **Total Quantity**: Must source 1,000 units total across all suppliers
2. **Diversification**: Use at least 2 different suppliers (risk mitigation)
3. **Delivery Window**: Average delivery time ≤ 10 days

**Risk Management**
4. **Risk Threshold**: Weighted average risk score ≤ 4.0
5. **Reliability Standard**: Weighted average reliability ≥ 90%
6. **Single Source Limit**: No single supplier > 60% of total quantity

### Task/Objective:

Optimize supplier and shipping selections to minimize total procurement cost while meeting all delivery, risk, and reliability requirements.

## 2. Problem design

### Domain

Supplier set S = {S1, S2, S3, S4, S5}
Shipping methods H = {Air_Express, Air_Standard, Sea_Container, Land_Transport}
Quantity ranges Q = {Small, Medium, Large}
Decision combinations D = valid tuples from supply chain table

### Variable space

- `selection[d]` ∈ {0, 1}: Whether to use supply chain option d
- `quantity[d]` ∈ [0, 1000]: Quantity ordered through option d
- `total_cost` ∈ ℝ⁺: Total procurement cost
- `avg_delivery` ∈ ℝ⁺: Weighted average delivery time
- `avg_risk` ∈ ℝ⁺: Weighted average risk score

### Constraints

1. **Table Constraints for Valid Combinations**:
   ```
   For each selected option d:
   table([supplier[d], shipping[d], quantity_range[d], cost[d], delivery[d], risk[d], reliability[d]], 
         supply_chain_table)
   ```

2. **Quantity Requirements**:
   ```
   sum(quantity[d] for d in D) = 1000
   
   For each option d:
   selection[d] = 1 ↔ quantity[d] > 0
   ```

3. **Quantity Range Consistency**:
   ```
   For each option d:
   (quantity_range[d] = Small) → (1 ≤ quantity[d] ≤ 100)
   (quantity_range[d] = Medium) → (101 ≤ quantity[d] ≤ 500)  
   (quantity_range[d] = Large) → (501 ≤ quantity[d] ≤ 1000)
   ```

4. **Risk and Reliability Constraints**:
   ```
   sum(risk[d] * quantity[d] for d in D) / sum(quantity[d] for d in D) ≤ 4.0
   
   sum(reliability[d] * quantity[d] for d in D) / sum(quantity[d] for d in D) ≥ 90
   ```

5. **Diversification Requirements**:
   ```
   count(distinct(supplier[d]) for d where selection[d] = 1) ≥ 2
   
   For each supplier s:
   sum(quantity[d] for d where supplier[d] = s) ≤ 600
   ```

### Objective(s)

Minimize total procurement cost:
```
minimize sum(cost[d] * quantity[d] for d in D)
```

### Relaxation options

If infeasible:
1. Increase average delivery time limit to 12 days
2. Relax risk threshold to 4.5
3. Allow single supplier up to 70% of quantity
4. Reduce reliability requirement to 88%

## 3. Extra

### Learning Connections

This problem integrates:
- **Table Constraints**: Complex multi-dimensional relationship modeling
- **Conditional Logic**: Quantity range consistency and selection dependencies
- **Weighted Aggregation**: Risk and performance averaging across decisions

### Industry Relevance

Supply chain optimization problems are important because:
- **Pandemic Resilience**: COVID-19 highlighted critical vulnerabilities in global supply chains
- **Risk Management**: Proper diversification prevents catastrophic supply disruptions
- **Cost Efficiency**: Optimized sourcing can reduce procurement costs by 15-30%

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Risk Modeling**: Include time-varying risk factors based on global conditions
2. **Multi-Period Planning**: Extend to quarterly planning with inventory considerations
3. **Currency Risk**: Add exchange rate fluctuations to international sourcing decisions

**Related Problems:**
- Vendor selection in IT procurement
- Energy sourcing with renewable portfolio standards
- Food supply chain optimization with seasonality

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 3 suppliers, 2 shipping methods, simplified table
- **Intermediate**: 5 suppliers, 4 shipping methods, complex relationships (current)
- **Advanced**: 10+ suppliers, regional restrictions, dynamic pricing

**Implementation Hints:**
- Use table constraints to enforce valid supplier-shipping-quantity combinations
- Model quantity ranges carefully with conditional constraints
- Consider using auxiliary variables for weighted average calculations
- Preprocess the table to identify feasible combinations for efficiency

---
