# Multi-Modal Transportation Network Scheduling (Intermediate)

## Question Metadata
- **Problem Category**: Advanced Scheduling (Complex multi-resource coordination)
- **Question Number**: SCHED-29
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master advanced scheduling combining multiple constraint types for complex coordination
- **Related Topics**: Multi-Modal Transportation, Resource Coordination, Network Scheduling
- **Estimated Time**: 55 minutes
- **Tags**: advanced-scheduling, multi-modal, transportation, network-coordination, resource-optimization

---

## 1. Problem Framing

Multi-modal transportation systems require sophisticated coordination of trains, buses, bikes, and ride-sharing services to provide seamless passenger journeys while optimizing resource utilization. The challenge is to schedule interconnected transportation modes with transfer timing, capacity constraints, and service frequency requirements while maintaining network efficiency.

### Scenario: Smart City Integrated Transportation System

A metropolitan area operates an integrated transportation network serving 12 stations across train, bus, bike-share, and ride-share systems. The system must coordinate schedules to minimize passenger transfer times while optimizing vehicle utilization, energy consumption, and service coverage during peak and off-peak periods.

### Given Information:

**Transportation Network:**
- Train Line: 6 stations (T1-T6), 15-minute frequency, 200-passenger capacity
- Bus Routes: 3 routes connecting 8 stations (B1-B8), 10-minute frequency, 50-passenger capacity  
- Bike Stations: 12 locations (K1-K12), 100 bikes total, 15-bike capacity per station
- Ride-Share: On-demand service, 50 vehicles, 4-passenger capacity per vehicle

**Station Connections:**
- Train-Bus transfers: T2↔B2, T4↔B5, T6↔B8
- Bus-Bike transfers: B1↔K1, B3↔K4, B6↔K8, B8↔K12
- Bike-RideShare hubs: K2, K5, K9 (pickup/dropoff points)

**Service Requirements:**
- Peak hours (7-9 AM, 5-7 PM): Maximum 5-minute transfer times
- Off-peak hours: Maximum 10-minute transfer times
- Minimum service frequency: Train 15min, Bus 10min, Bike rebalancing 30min
- Capacity utilization targets: 70% peak, 40% off-peak

**Operational Constraints:**
- Train maintenance: 2-hour window daily (midnight-2 AM)
- Bus depot returns: Every 4 hours for driver changes
- Bike rebalancing: Redistribute bikes based on demand patterns
- Ride-share coverage: 95% of requests served within 8 minutes

### Constraints:

**Scheduling Coordination Constraints**
1. **Transfer Timing**: Minimize waiting times at transfer points
2. **Service Frequency**: Maintain minimum service levels for each mode
3. **Capacity Management**: Balance passenger loads across network

**Resource Utilization Constraints**
4. **Vehicle Scheduling**: Coordinate maintenance and operational windows
5. **Bike Rebalancing**: Maintain adequate bike availability at all stations
6. **Staff Coordination**: Driver schedules across bus routes and ride-share

### Task/Objective:

Create a 24-hour integrated schedule that minimizes total passenger travel time while maintaining service quality and resource efficiency targets.

## 2. Problem design

### Domain

Transportation modes M = {Train, Bus, Bike, RideShare}
Time periods T = {0, 1, 2, ..., 23} (hourly scheduling)
Stations S = {T1-T6, B1-B8, K1-K12}
Transfer points X = {(T2,B2), (T4,B5), (T6,B8), (B1,K1), (B3,K4), (B6,K8), (B8,K12)}

### Variable space

- `train_schedule[t]`: Train departure times at hour t
- `bus_schedule[r][t]`: Bus route r departure times at hour t  
- `bike_rebalance[s][t]` ∈ [0, 100]: Bikes to move to/from station s at hour t
- `rideshare_capacity[t]` ∈ [0, 50]: Active ride-share vehicles at hour t
- `transfer_wait[x][t]` ∈ [0, 60]: Average wait time at transfer point x during hour t

### Constraints

1. **Service Frequency Requirements**:
   ```
   For train service:
   count(train_schedule[t] for minute in hour t) = 4  // Every 15 minutes
   
   For bus routes:
   count(bus_schedule[r][t] for minute in hour t) = 6  // Every 10 minutes
   ```

2. **Transfer Coordination**:
   ```
   For each transfer point x = (mode1_station, mode2_station):
   transfer_wait[x][t] ≤ 5 during peak hours {7-9, 17-19}
   transfer_wait[x][t] ≤ 10 during off-peak hours
   
   synchronize(mode1_arrival[x], mode2_departure[x], transfer_wait[x][t])
   ```

3. **Capacity Constraints**:
   ```
   For train services:
   passenger_load[train][t] ≤ 0.7 * capacity during peak
   passenger_load[train][t] ≤ capacity at all times
   
   For bike stations:
   0 ≤ bike_count[s][t] ≤ 15
   sum(bike_count[s][t] for s in bike_stations) = 100
   ```

4. **Operational Windows**:
   ```
   For train maintenance:
   no_service(train, t ∈ [0, 2])  // Midnight to 2 AM
   
   For bus depot returns:
   depot_return(bus_route[r]) every 4 hours
   ```

5. **Bike Rebalancing**:
   ```
   For each station s and hour t:
   bike_count[s][t+1] = bike_count[s][t] + bike_arrivals[s][t] - bike_departures[s][t] + bike_rebalance[s][t]
   
   Every 30 minutes:
   activate_rebalancing_if(bike_count[s] < 3 OR bike_count[s] > 12)
   ```

6. **Ride-Share Coverage**:
   ```
   For each hour t:
   rideshare_response_time[t] ≤ 8 minutes for 95% of requests
   rideshare_capacity[t] ≥ 0.4 * max_capacity during off-peak
   rideshare_capacity[t] ≥ 0.8 * max_capacity during peak
   ```

### Objective(s)

Minimize total system travel time:
```
minimize sum(passenger_travel_time[m][t] + transfer_wait_time[x][t] + access_time[s][t] 
             for m in M, t in T, x in X, s in S)
```

### Relaxation options

If infeasible:
1. Allow transfer wait times up to 12 minutes during peak hours
2. Reduce bike rebalancing frequency to every 45 minutes
3. Allow train capacity utilization up to 85% during peak
4. Permit ride-share response times up to 10 minutes for 90% coverage

## 3. Extra

### Learning Connections

This problem integrates:
- **Advanced Scheduling**: Multiple interconnected scheduling problems
- **Resource Coordination**: Shared resources across different transportation modes
- **Network Optimization**: System-wide optimization rather than mode-specific solutions

### Industry Relevance

Multi-modal transportation problems are important because:
- **Urban Mobility**: Integrated systems can reduce travel times by 30% compared to single-mode
- **Sustainability**: Coordinated public transit reduces private vehicle usage by 25%
- **Economic Efficiency**: Optimized schedules reduce operational costs by 15-20%

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Demand Response**: Real-time schedule adjustments based on passenger flows
2. **Weather Integration**: Service modifications for weather conditions affecting different modes
3. **Special Event Coordination**: Temporary schedule changes for concerts, sports, emergencies

**Related Problems:**
- Airport ground transportation coordination
- Hospital patient flow optimization
- Supply chain multi-modal logistics

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 2 modes (train + bus), 6 hours, simple transfers
- **Intermediate**: 4 modes, 24 hours, complex coordination (current)
- **Advanced**: 6+ modes, weekly planning, dynamic real-time updates

**Implementation Hints:**
- Model each transportation mode with separate constraints then coordinate
- Use time-indexed variables for precise transfer timing
- Consider hierarchical optimization: frequency first, then coordination
- Start with simplified transfer points before adding full network complexity

---
