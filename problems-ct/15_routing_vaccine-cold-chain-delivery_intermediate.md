# Vaccine Cold Chain Delivery Routing (Intermediate)

## Question Metadata
- **Problem Category**: Routing (Vehicle routing with constraints)
- **Question Number**: ROUTE-15
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master basic routing constraints with capacity and time windows
- **Related Topics**: Vehicle Routing Problem, Cold Chain Logistics, Public Health
- **Estimated Time**: 50 minutes
- **Tags**: routing, cold-chain, vaccines, logistics, capacity-constraints

---

## 1. Problem Framing

Vaccine distribution requires specialized cold chain logistics to maintain temperature integrity while efficiently delivering to multiple healthcare facilities. The challenge is to design delivery routes that minimize travel time while respecting vehicle capacity, temperature constraints, and delivery time windows.

### Scenario: Regional Vaccine Distribution Network

A pharmaceutical distributor needs to deliver COVID-19 vaccines from a central depot to 8 healthcare facilities using 3 refrigerated trucks. Each facility has specific vaccine requirements and time windows for delivery. The trucks have limited capacity and must maintain cold chain integrity throughout their routes.

### Given Information:

**Healthcare Facilities (with coordinates and requirements):**
- F1: Rural Clinic (2, 5) - 100 doses, Window: 8-10 AM
- F2: City Hospital (6, 8) - 300 doses, Window: 9-11 AM  
- F3: Community Center (1, 3) - 150 doses, Window: 10-12 PM
- F4: University Health (8, 6) - 200 doses, Window: 11-1 PM
- F5: Senior Care (3, 1) - 120 doses, Window: 12-2 PM
- F6: Pediatric Clinic (7, 2) - 80 doses, Window: 1-3 PM
- F7: Urgent Care (4, 7) - 180 doses, Window: 2-4 PM
- F8: Regional Hospital (5, 4) - 250 doses, Window: 3-5 PM

**Fleet Information:**
- Truck A: Capacity 500 doses, Speed 40 km/h
- Truck B: Capacity 400 doses, Speed 35 km/h  
- Truck C: Capacity 300 doses, Speed 45 km/h
- Depot Location: (4, 4)
- All trucks start and end at depot

### Constraints:

**Routing Constraints**
1. **Vehicle Capacity**: Each truck cannot exceed its dose capacity
2. **Time Windows**: Deliveries must occur within facility time windows
3. **Tour Completion**: All trucks must return to depot by 6 PM

**Cold Chain Constraints**
4. **Maximum Route Time**: No route can exceed 6 hours (temperature integrity)
5. **Facility Coverage**: Every facility must be visited exactly once
6. **Depot Constraints**: All routes start and end at the central depot

### Task/Objective:

Design delivery routes for all trucks to minimize total travel time while satisfying all capacity and time window constraints.

## 2. Problem design

### Domain

Facility set F = {F1, F2, F3, F4, F5, F6, F7, F8}
Vehicle set V = {TruckA, TruckB, TruckC}
Location set L = F ∪ {Depot}
Time domain T = [8, 18] (8 AM to 6 PM)

### Variable space

- `route[v][i]` ∈ {0, 1}: Whether vehicle v visits facility i
- `sequence[v]`: Ordered list of facilities visited by vehicle v
- `arrival_time[v][i]` ∈ T: Arrival time of vehicle v at facility i
- `route_duration[v]` ∈ [0, 6]: Total time for vehicle v route

### Constraints

1. **Facility Coverage**:
   ```
   For each facility i ∈ F:
   sum(route[v][i] for v in V) = 1
   ```

2. **Vehicle Capacity**:
   ```
   For each vehicle v ∈ V:
   sum(demand[i] * route[v][i] for i in F) ≤ capacity[v]
   ```

3. **Time Windows**:
   ```
   For each facility i and vehicle v:
   route[v][i] = 1 → earliest[i] ≤ arrival_time[v][i] ≤ latest[i]
   ```

4. **Route Continuity**:
   ```
   For each vehicle v:
   circuit(sequence[v] ∪ {Depot})
   ```

5. **Route Duration Limit**:
   ```
   For each vehicle v:
   route_duration[v] ≤ 6
   ```

### Objective(s)

Minimize total travel time:
```
minimize sum(route_duration[v] for v in V)
```

### Relaxation options

If infeasible:
1. Extend time windows by ±30 minutes
2. Add a 4th backup vehicle
3. Allow split deliveries to large facilities
4. Relax cold chain time limit to 8 hours

## 3. Extra

### Learning Connections

This problem integrates:
- **Vehicle Routing**: Path planning with multiple vehicles
- **Capacity Constraints**: Resource limitations and load balancing
- **Time Windows**: Temporal scheduling with deadlines

### Industry Relevance

Cold chain routing problems are important because:
- **Vaccine Efficacy**: Temperature maintenance ensures vaccine effectiveness
- **Cost Efficiency**: Optimized routes reduce fuel and operational costs
- **Public Health**: Reliable delivery ensures community vaccination coverage

### Extensions and Variations

**Advanced Challenges:**
1. **Stochastic Demand**: Handle uncertain vaccine requirements at facilities
2. **Multi-Temperature Zones**: Different vaccines requiring different temperature ranges
3. **Dynamic Rerouting**: Handle real-time traffic and facility availability changes

**Related Problems:**
- Food delivery routing optimization
- Medical supply distribution
- Pharmaceutical distribution networks

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 4 facilities, 2 vehicles, no time windows
- **Intermediate**: 8 facilities, 3 vehicles, time windows (current)
- **Advanced**: 15+ facilities, 5+ vehicles, multiple depots, dynamic constraints

**Implementation Hints:**
- Start with nearest neighbor heuristic for initial routes
- Use time-indexed variables for complex time window constraints
- Consider route symmetry breaking by ordering vehicles
- Validate travel time calculations using Manhattan distance

---
