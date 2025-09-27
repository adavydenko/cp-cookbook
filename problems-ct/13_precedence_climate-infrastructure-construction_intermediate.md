# Climate-Resilient Infrastructure Construction Project (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling (Project scheduling with dependencies)
- **Question Number**: SCHED-13
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master precedence constraints for activity dependencies
- **Related Topics**: Project Management, Critical Path Method, Climate Adaptation
- **Estimated Time**: 50 minutes
- **Tags**: precedence, project-scheduling, climate-resilience, dependencies, construction

---

## 1. Problem Framing

Climate-resilient infrastructure projects require careful sequencing of construction activities due to complex dependencies, weather constraints, and technical requirements. The challenge is to schedule all project activities while respecting precedence relationships and minimizing project duration during suitable weather windows.

### Scenario: Coastal Flood Protection System Construction

A coastal city is constructing a comprehensive flood protection system including seawalls, pump stations, and storm water management facilities. The project involves 12 interdependent construction activities that must be completed before the next hurricane season. Each activity has specific predecessors and weather-dependent constraints that affect scheduling.

### Given Information:

**Construction Activities:**
- A1: Site Survey & Planning (Duration: 2 weeks)
- A2: Environmental Impact Assessment (Duration: 3 weeks)
- A3: Foundation Excavation (Duration: 4 weeks)
- A4: Seawall Foundation Pour (Duration: 3 weeks)
- A5: Pump Station Foundation (Duration: 2 weeks)
- A6: Seawall Construction (Duration: 6 weeks)
- A7: Pump Station Building (Duration: 5 weeks)
- A8: Electrical Installation (Duration: 3 weeks)
- A9: Storm Drain Network (Duration: 4 weeks)
- A10: System Integration Testing (Duration: 2 weeks)
- A11: Environmental Restoration (Duration: 3 weeks)
- A12: Final Inspection & Certification (Duration: 1 week)

**Precedence Dependencies:**
- A2 must start after A1 completes
- A3 must start after A2 completes  
- A4 must start after A3 completes
- A5 must start after A3 completes
- A6 must start after A4 completes
- A7 must start after A5 completes
- A8 must start after A7 completes
- A9 must start after A6 and A7 complete
- A10 must start after A8 and A9 complete
- A11 must start after A6 completes
- A12 must start after A10 and A11 complete

### Constraints:

**Precedence Constraints**
1. **Activity Dependencies**: Each activity must respect its predecessor requirements
2. **Resource Constraints**: Only 3 construction crews available simultaneously
3. **Weather Windows**: Outdoor activities (A3, A4, A6, A9, A11) cannot occur during weeks 8-10 (storm season)

**Timeline Constraints**
4. **Project Deadline**: All activities must complete within 20 weeks
5. **Critical Path**: Identify and minimize the longest sequence of dependent activities
6. **Crew Assignments**: Each activity requires exactly one crew for its full duration

### Task/Objective:

Schedule all construction activities to minimize total project duration while respecting all precedence relationships and weather constraints.

## 2. Problem design

### Domain

Time domain T = [0, 20] representing project weeks
Activity set A = {A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12}
Crew set C = {Crew1, Crew2, Crew3}

### Variable space

- `start_time[i]` ∈ [0, 20-duration[i]]: Start week for activity i
- `end_time[i]` = start_time[i] + duration[i]: End week for activity i
- `crew_assigned[i]` ∈ {1, 2, 3}: Crew assigned to activity i

### Constraints

1. **Precedence Constraints**:
   ```
   start_time[A2] ≥ end_time[A1]
   start_time[A3] ≥ end_time[A2]
   start_time[A4] ≥ end_time[A3]
   start_time[A5] ≥ end_time[A3]
   start_time[A6] ≥ end_time[A4]
   start_time[A7] ≥ end_time[A5]
   start_time[A8] ≥ end_time[A7]
   start_time[A9] ≥ max(end_time[A6], end_time[A7])
   start_time[A10] ≥ max(end_time[A8], end_time[A9])
   start_time[A11] ≥ end_time[A6]
   start_time[A12] ≥ max(end_time[A10], end_time[A11])
   ```

2. **Weather Window Constraints**:
   ```
   For outdoor activities {A3, A4, A6, A9, A11}:
   ¬(start_time[i] ≤ 8 ≤ end_time[i]) ∧ ¬(start_time[i] ≤ 9 ≤ end_time[i]) ∧ ¬(start_time[i] ≤ 10 ≤ end_time[i])
   ```

3. **Resource Constraints**:
   ```
   cumulative([start_time[i] for i in A],
              [duration[i] for i in A],
              [1 for i in A],
              3)
   ```

4. **Project Deadline**:
   ```
   end_time[A12] ≤ 20
   ```

### Objective(s)

Minimize project completion time (makespan):
```
minimize end_time[A12]
```

### Relaxation options

If infeasible:
1. Extend project deadline to 24 weeks
2. Add a 4th construction crew
3. Allow weather window violations with delay penalties
4. Split large activities into smaller phases

## 3. Extra

### Learning Connections

This problem integrates:
- **Precedence Constraints**: Activity dependencies and ordering relationships
- **Resource Constraints**: Limited crew availability over time
- **Temporal Constraints**: Weather windows and deadline management

### Industry Relevance

Infrastructure scheduling problems are important because:
- **Climate Adaptation**: Critical infrastructure must be completed before extreme weather events
- **Resource Optimization**: Construction crews and equipment are expensive and limited
- **Risk Management**: Proper sequencing reduces weather-related delays and cost overruns

### Extensions and Variations

**Advanced Challenges:**
1. **Multi-Resource Types**: Include specialized equipment and materials with different availability
2. **Stochastic Durations**: Handle uncertain activity durations due to weather and site conditions
3. **Cost-Time Trade-offs**: Option to crash activities with additional cost to reduce duration

**Related Problems:**
- Software development project scheduling
- Manufacturing process planning
- Clinical trial protocol scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 activities, simple linear dependencies, no weather constraints
- **Intermediate**: 12 activities, complex dependencies, weather windows (current)
- **Advanced**: 20+ activities, multiple resource types, probabilistic weather patterns

**Implementation Hints:**
- Build precedence graph first to visualize critical path
- Use topological sorting to validate precedence relationships
- Consider time-indexed variables for complex weather constraints
- Start with critical path analysis to identify minimum project duration

---
