# Hospital Resource Scheduling During COVID Surge (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling (Resource-constrained scheduling)
- **Question Number**: SCHED-11
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master cumulative constraints for resource allocation over time
- **Related Topics**: Constraint Satisfaction, Resource-Constrained Scheduling, Healthcare Operations
- **Estimated Time**: 45 minutes
- **Tags**: cumulative, scheduling, healthcare, pandemic-response, resource-allocation

---

## 1. Problem Framing

Hospital resource management during pandemic surges requires careful coordination of limited resources across multiple patients and treatments over time. The challenge is to schedule medical procedures, staff assignments, and equipment usage while respecting resource capacity limits that vary over time.

### Scenario: COVID-19 ICU Resource Management

A major hospital is experiencing a COVID-19 surge and needs to optimize the scheduling of 8 critical care procedures over a 12-hour period. The hospital has limited ICU beds, ventilators, and specialized nursing staff that must be shared across all procedures. Each procedure requires specific resources for different durations, and the hospital must ensure that resource capacity is never exceeded while minimizing patient wait times.

### Given Information:

**Procedures and Resource Requirements:**
- Procedure 1 (Emergency Surgery): Duration 4 hours, requires 2 ICU beds, 1 ventilator, 3 nurses
- Procedure 2 (COVID Treatment): Duration 6 hours, requires 1 ICU bed, 1 ventilator, 2 nurses
- Procedure 3 (Cardiac Care): Duration 3 hours, requires 1 ICU bed, 0 ventilators, 2 nurses
- Procedure 4 (Respiratory Support): Duration 5 hours, requires 1 ICU bed, 1 ventilator, 1 nurse
- Procedure 5 (Post-Surgery Care): Duration 2 hours, requires 1 ICU bed, 0 ventilators, 1 nurse
- Procedure 6 (Emergency Treatment): Duration 3 hours, requires 1 ICU bed, 1 ventilator, 2 nurses
- Procedure 7 (Monitoring): Duration 4 hours, requires 1 ICU bed, 0 ventilators, 1 nurse
- Procedure 8 (Critical Care): Duration 3 hours, requires 1 ICU bed, 1 ventilator, 2 nurses

**Available Resources:**
- ICU Beds: 6 total
- Ventilators: 4 total  
- Specialized Nurses: 8 total
- Scheduling Window: 12 hours (0-12)

### Constraints:

**Resource Capacity Constraints**
1. **ICU Bed Limit**: No more than 6 ICU beds used simultaneously
2. **Ventilator Limit**: No more than 4 ventilators used simultaneously
3. **Nursing Staff Limit**: No more than 8 nurses assigned simultaneously

**Scheduling Constraints**
4. **Time Windows**: All procedures must complete within 12-hour window
5. **Priority Procedures**: Emergency procedures (1, 6) must start within first 4 hours
6. **Sequential Dependencies**: Procedure 5 cannot start until Procedure 1 is complete

### Task/Objective:

Schedule all 8 procedures to minimize the maximum completion time while ensuring no resource capacity is exceeded at any point in time.

## 2. Problem design

### Domain

Time domain T = [0, 12] representing hours
Procedure set P = {1, 2, 3, 4, 5, 6, 7, 8}
Resource types R = {ICU_beds, ventilators, nurses}

### Variable space

- `start_time[i]` ∈ [0, 12-duration[i]]: Start time for procedure i
- `resource_usage[r][t]` ∈ [0, capacity[r]]: Resource r usage at time t
- Where:
  - duration[i] = procedure duration
  - capacity[ICU_beds] = 6
  - capacity[ventilators] = 4  
  - capacity[nurses] = 8

### Constraints

1. **Cumulative Resource Constraints**:
   ```
   cumulative([start_time[i] for i in P], 
              [duration[i] for i in P],
              [demand[i][r] for i in P], 
              capacity[r]) for r in R
   ```

2. **Priority Scheduling**:
   ```
   start_time[1] ≤ 4
   start_time[6] ≤ 4
   ```

3. **Precedence Constraint**:
   ```
   start_time[5] ≥ start_time[1] + duration[1]
   ```

4. **Time Window**:
   ```
   start_time[i] + duration[i] ≤ 12 for all i ∈ P
   ```

### Objective(s)

Minimize maximum completion time (makespan):
```
minimize max(start_time[i] + duration[i] for i in P)
```

### Relaxation options

If infeasible:
1. Extend scheduling window from 12 to 16 hours
2. Relax priority constraints (allow emergency procedures to start within 6 hours)
3. Allow resource over-allocation with penalty costs
4. Split longer procedures into shorter phases

## 3. Extra

### Learning Connections

This problem integrates:
- **Cumulative Constraints**: Resource usage over time with capacity limits
- **Precedence Relationships**: Dependencies between activities
- **Time Window Constraints**: Deadlines and earliest start times

### Industry Relevance

Healthcare scheduling problems are important because:
- **Patient Safety**: Proper resource allocation prevents critical shortages
- **Operational Efficiency**: Optimal scheduling reduces costs and improves throughput
- **Emergency Preparedness**: Effective surge capacity management saves lives during crises

### Extensions and Variations

**Advanced Challenges:**
1. **Multi-Day Scheduling**: Extend to schedule procedures across multiple days with varying resource availability
2. **Stochastic Durations**: Handle uncertain procedure durations with probabilistic constraints
3. **Staff Qualification Matching**: Include nurse specialization requirements for different procedure types

**Related Problems:**
- Project scheduling with resource constraints
- Manufacturing job shop scheduling
- Operating room scheduling optimization

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 4 procedures, 2 resource types, 8-hour window
- **Intermediate**: 8 procedures, 3 resource types, 12-hour window (current)
- **Advanced**: 15 procedures, 5 resource types, multiple shifts, staff qualifications

**Implementation Hints:**
- Start by modeling the cumulative constraint for the most constrained resource (ICU beds)
- Use precedence constraints to model procedure dependencies clearly
- Consider using implied constraints to improve propagation (e.g., minimum start times based on resource availability)
- Test with smaller instances first to validate the model structure

---
