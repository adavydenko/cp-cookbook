# Electric Vehicle Charging Station Scheduling (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling (Non-overlapping resource scheduling)
- **Question Number**: SCHED-12
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master NoOverlap constraints for exclusive resource usage
- **Related Topics**: Constraint Satisfaction, Machine Scheduling, Green Transportation
- **Estimated Time**: 40 minutes
- **Tags**: nooverlap, scheduling, electric-vehicles, sustainability, resource-exclusivity

---

## 1. Problem Framing

Electric vehicle charging infrastructure requires efficient scheduling to maximize utilization while meeting diverse customer needs. The challenge is to assign charging sessions to stations such that no two vehicles use the same charging port simultaneously, while optimizing for customer preferences and energy grid constraints.

### Scenario: Smart EV Charging Network Management

A corporate campus operates 4 fast-charging stations for employee electric vehicles. Throughout the day, 10 employees need to charge their vehicles with different arrival times, charging durations, and deadline requirements. The charging stations cannot serve multiple vehicles simultaneously, requiring careful scheduling to ensure all vehicles are charged before employees leave work.

### Given Information:

**Charging Requests:**
- Vehicle 1: Arrival 8:00, Duration 2h, Deadline 12:00
- Vehicle 2: Arrival 8:30, Duration 1.5h, Deadline 11:00  
- Vehicle 3: Arrival 9:00, Duration 3h, Deadline 15:00
- Vehicle 4: Arrival 9:30, Duration 2.5h, Deadline 14:00
- Vehicle 5: Arrival 10:00, Duration 1h, Deadline 13:00
- Vehicle 6: Arrival 10:30, Duration 2h, Deadline 16:00
- Vehicle 7: Arrival 11:00, Duration 1.5h, Deadline 15:00
- Vehicle 8: Arrival 11:30, Duration 2h, Deadline 17:00
- Vehicle 9: Arrival 12:00, Duration 1h, Deadline 16:00
- Vehicle 10: Arrival 12:30, Duration 2.5h, Deadline 18:00

**Charging Infrastructure:**
- 4 fast-charging stations: {Station A, Station B, Station C, Station D}
- Each station can charge only one vehicle at a time
- Operating hours: 8:00 AM to 6:00 PM (10-hour window)
- All stations have identical charging capabilities

### Constraints:

**Resource Exclusivity Constraints**
1. **Station Non-Overlap**: No two vehicles can use the same station simultaneously
2. **Single Assignment**: Each vehicle must be assigned to exactly one station
3. **Capacity Limit**: Each station handles at most 3 charging sessions per day

**Timing Constraints**
4. **Arrival Times**: Vehicles cannot start charging before their arrival time
5. **Deadlines**: All vehicles must complete charging before their deadline
6. **Operating Hours**: All charging must occur within 8:00 AM - 6:00 PM

### Task/Objective:

Assign each vehicle to a charging station and determine start times such that all vehicles meet their deadlines while minimizing the maximum station utilization.

## 2. Problem design

### Domain

Time domain T = [8, 18] representing hours (8 AM to 6 PM)
Vehicle set V = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
Station set S = {A, B, C, D}

### Variable space

- `station[i]` ∈ {A, B, C, D}: Station assigned to vehicle i
- `start_time[i]` ∈ [arrival[i], deadline[i] - duration[i]]: Start time for vehicle i
- `end_time[i]` = start_time[i] + duration[i]: End time for vehicle i

### Constraints

1. **NoOverlap Constraints per Station**:
   ```
   For each station s ∈ S:
   nooverlap([start_time[i] for i where station[i] = s],
             [duration[i] for i where station[i] = s])
   ```

2. **Arrival Time Constraints**:
   ```
   start_time[i] ≥ arrival[i] for all i ∈ V
   ```

3. **Deadline Constraints**:
   ```
   start_time[i] + duration[i] ≤ deadline[i] for all i ∈ V
   ```

4. **Station Capacity**:
   ```
   count(station, s) ≤ 3 for all s ∈ S
   ```

5. **Operating Hours**:
   ```
   start_time[i] ≥ 8 and start_time[i] + duration[i] ≤ 18 for all i ∈ V
   ```

### Objective(s)

Minimize maximum station load imbalance:
```
minimize max(count(station, s) for s in S) - min(count(station, s) for s in S)
```

### Relaxation options

If infeasible:
1. Extend operating hours to 7:00 AM - 7:00 PM
2. Allow deadline violations with penalty costs
3. Add a 5th temporary charging station
4. Reduce charging duration requirements by 10-20%

## 3. Extra

### Learning Connections

This problem integrates:
- **NoOverlap Constraints**: Exclusive resource usage over time intervals
- **Assignment Problems**: Allocating tasks to resources
- **Time Window Constraints**: Managing arrival times and deadlines

### Industry Relevance

EV charging scheduling problems are important because:
- **Infrastructure Utilization**: Maximize ROI on expensive charging equipment
- **Customer Satisfaction**: Ensure reliable access to charging when needed
- **Grid Management**: Balance electricity demand to prevent peak load issues

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Pricing**: Include time-of-use electricity rates affecting charging costs
2. **Battery State Optimization**: Consider different starting battery levels and required charge amounts
3. **Renewable Integration**: Schedule charging to align with solar/wind energy availability

**Related Problems:**
- Machine scheduling in manufacturing
- Airport gate assignment
- Meeting room booking systems

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 vehicles, 3 stations, no deadlines
- **Intermediate**: 10 vehicles, 4 stations, tight deadlines (current)
- **Advanced**: 20 vehicles, 6 stations, multiple vehicle types, dynamic arrivals

**Implementation Hints:**
- Model each station separately with its own NoOverlap constraint
- Use element constraints to connect vehicle assignments to station-specific schedules
- Start with a simple assignment strategy before adding time optimization
- Consider symmetry breaking by assigning vehicles to stations in lexicographic order when possible

---
