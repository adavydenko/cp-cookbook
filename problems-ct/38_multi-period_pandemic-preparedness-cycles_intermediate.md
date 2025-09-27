# Multi-Period Pandemic Preparedness Cycle Planning (Intermediate)

## Question Metadata
- **Problem Category**: Multi-Period Planning (Dynamic planning across time periods)
- **Question Number**: PERIOD-38
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master multi-period planning with state transitions and inter-period dependencies
- **Related Topics**: Multi-Period Optimization, Dynamic Planning, Pandemic Preparedness
- **Estimated Time**: 55 minutes
- **Tags**: multi-period, pandemic-preparedness, dynamic-planning, state-transitions, cycle-planning

---

## 1. Problem Framing

Pandemic preparedness requires strategic planning across multiple time periods with different threat levels, resource availability, and policy responses. The challenge is to model dynamic resource allocation, capacity building, and response readiness across preparedness cycles while accounting for budget constraints, resource depreciation, and varying threat scenarios over time.

### Scenario: National Pandemic Preparedness Strategic Planning

A national health authority must develop a 5-year pandemic preparedness plan with annual planning cycles. Each year involves different phases: preparedness building, threat monitoring, response activation, and recovery planning. Resources carry over between periods, stockpiles depreciate, healthcare capacity evolves, and lessons learned from previous cycles inform future planning decisions.

### Given Information:

**Planning Periods (5 years):**
- Year 1: Post-pandemic recovery, rebuilding stockpiles
- Year 2: Enhanced surveillance, capacity expansion  
- Year 3: Advanced preparation, international coordination
- Year 4: Maintenance phase, technology updates
- Year 5: Next-generation preparedness, future threats

**Resource Categories:**
- Medical Supplies: PPE, ventilators, medications (shelf life: 2-3 years)
- Healthcare Capacity: ICU beds, staff training, emergency facilities
- Surveillance Systems: Testing capacity, data systems, early warning
- Research & Development: Vaccine platforms, diagnostic tools
- Logistics Infrastructure: Distribution networks, cold storage

**Preparedness Phases per Year:**
1. **Planning Phase** (Q1): Budget allocation, capacity planning
2. **Building Phase** (Q2-Q3): Procurement, training, infrastructure
3. **Maintenance Phase** (Q4): Stockpile rotation, system updates
4. **Assessment Phase** (Year-end): Evaluation, lessons learned

**Multi-Period Dynamics:**
- Stockpile depreciation: 10-15% annual loss
- Staff turnover: 20% annual turnover requiring retraining
- Technology evolution: Systems need updates every 2-3 years
- Budget constraints: Annual budget with carryover limitations
- International coordination: Multi-year commitments and agreements

### Constraints:

**Inter-Period Resource Dynamics**
1. **Stockpile Carryover**: Resources from previous periods with depreciation
2. **Capacity Evolution**: Healthcare capacity building across multiple years
3. **Budget Limitations**: Annual budgets with multi-year project funding

**Preparedness Requirements**
4. **Readiness Targets**: Minimum preparedness levels each year
5. **Response Capability**: Ability to scale up during different threat scenarios
6. **International Commitments**: Multi-year agreements and coordination

### Task/Objective:

Design 5-year preparedness plan that maximizes pandemic response readiness while managing resource constraints and inter-period dependencies efficiently.

## 2. Problem design

### Domain

Planning periods P = {Year1, Year2, Year3, Year4, Year5}
Resource types R = {Medical_Supplies, Healthcare_Capacity, Surveillance, R&D, Logistics}
Threat scenarios T = {Low, Medium, High, Extreme}
Preparedness phases F = {Planning, Building, Maintenance, Assessment}

### Variable space

- `resource_level[r][p]` ∈ [0, max_capacity]: Resource level r at end of period p
- `investment[r][p]` ∈ [0, annual_budget]: Investment in resource r during period p
- `readiness_score[p]` ∈ [0, 100]: Overall preparedness score for period p
- `response_capacity[t][p]` ∈ [0, 1]: Capacity to respond to threat level t in period p
- `carryover_loss[r][p]` ∈ [0, resource_level[r][p-1]]: Resources lost due to depreciation

### Constraints

1. **Resource Carryover Dynamics**:
   ```
   For each resource r and period p > 1:
   resource_level[r][p] = resource_level[r][p-1] * (1 - depreciation_rate[r]) + 
                         new_acquisition[r][p] - emergency_usage[r][p]
   
   Medical supplies depreciation:
   carryover_loss[Medical_Supplies][p] = 0.15 * resource_level[Medical_Supplies][p-1]
   
   Healthcare capacity evolution:
   resource_level[Healthcare_Capacity][p] ≥ resource_level[Healthcare_Capacity][p-1] * 0.95
   // Capacity loss due to staff turnover, but can be rebuilt
   ```

2. **Budget Constraints Across Periods**:
   ```
   For each period p:
   sum(investment[r][p] for r in R) ≤ annual_budget[p]
   
   Multi-year project funding:
   For major infrastructure projects spanning multiple periods:
   sum(infrastructure_investment[p] for p in project_duration) = total_project_cost
   ```

3. **Preparedness Readiness Requirements**:
   ```
   For each period p:
   readiness_score[p] = weighted_average(resource_level[r][p] / target_level[r] for r in R)
   readiness_score[p] ≥ minimum_readiness[p]
   
   Increasing readiness targets over time:
   minimum_readiness = [60, 70, 80, 85, 90] for years 1-5
   ```

4. **Response Capacity Scaling**:
   ```
   For each threat level t and period p:
   response_capacity[t][p] = min(resource_level[r][p] / required_resources[r][t] for r in R)
   
   Surge capacity requirements:
   response_capacity[High][p] ≥ 0.8 for p ≥ 3
   response_capacity[Extreme][p] ≥ 0.6 for p ≥ 4
   ```

5. **Inter-Period Learning and Improvement**:
   ```
   Efficiency gains from experience:
   efficiency_factor[p] = 1 + 0.05 * (p - 1)  // 5% efficiency gain per year
   
   effective_investment[r][p] = investment[r][p] * efficiency_factor[p]
   
   Technology upgrade cycles:
   For surveillance systems:
   major_upgrade[Surveillance][p] required if p % 3 = 0
   ```

6. **International Coordination Commitments**:
   ```
   Multi-year international agreements:
   For periods p ∈ {2, 3, 4}:
   international_contribution[p] = 0.1 * sum(investment[r][p] for r in R)
   
   Global stockpile commitments:
   reserve_allocation[Medical_Supplies][p] ≥ 0.05 * resource_level[Medical_Supplies][p]
   ```

### Objective(s)

Maximize weighted preparedness effectiveness across all periods:
```
maximize sum(period_weight[p] * (readiness_score[p] + response_effectiveness[p] - 
                                 resource_waste[p]) for p in P)

where:
period_weight = [0.8, 1.0, 1.2, 1.1, 1.3]  // Higher weight for later years
response_effectiveness[p] = sum(threat_probability[t] * response_capacity[t][p] for t in T)
resource_waste[p] = sum(carryover_loss[r][p] + underutilization[r][p] for r in R)
```

### Relaxation options

If infeasible:
1. Allow temporary readiness score drops during transition years
2. Permit budget overruns with penalty costs for critical investments
3. Extend depreciation timelines for medical supplies by 6 months
4. Reduce international commitment percentages by 25%

## 3. Extra

### Learning Connections

This problem integrates:
- **Multi-Period Optimization**: Planning decisions that affect future periods
- **Dynamic Resource Management**: Resource levels that evolve over time
- **State Transition Modeling**: How system state changes between periods

### Industry Relevance

Multi-period pandemic planning problems are important because:
- **Long-term Preparedness**: Pandemic cycles require sustained multi-year investment
- **Resource Optimization**: Efficient allocation across time prevents waste and shortages
- **Policy Continuity**: Multi-period planning ensures consistent preparedness despite political changes

### Extensions and Variations

**Advanced Challenges:**
1. **Stochastic Multi-Period**: Include uncertainty in threat emergence timing
2. **Adaptive Planning**: Modify future periods based on realized outcomes
3. **Multi-Jurisdiction Coordination**: Extend to coordinated planning across regions

**Related Problems:**
- Infrastructure investment planning with asset depreciation
- Military readiness planning across threat scenarios
- Climate adaptation with long-term infrastructure planning

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 3 periods, 3 resource types, simple carryover
- **Intermediate**: 5 periods, 5 resource types, complex dynamics (current)
- **Advanced**: 10+ periods, 8+ resource types, stochastic elements

**Implementation Hints:**
- Model each period's constraints separately, then add inter-period links
- Use auxiliary variables for complex carryover calculations
- Consider rolling horizon approaches for very long planning periods
- Start with deterministic model before adding uncertainty

---
