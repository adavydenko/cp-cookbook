# Public Transit Timetable Synchronization with Transfer SLAs (Advanced)

## Question Metadata
- **Problem Category**: Network/Scheduling
- **Question Number**: NET-045
- **Difficulty Level**: Advanced
- **Learning Objective**: Coordinate bus and rail timetables with headways, platforms, and transfer times
- **Related Topics**: NoOverlap, Precedence, Regular (cyclic schedules), Cumulative, Soft Constraints
- **Estimated Time**: 95 minutes
- **Taga**: [transit, timetable, synchronization, mobility]

---

## 1. Problem Framing

Transit agencies aim to minimize passenger door‑to‑door time, not just vehicle operating hours. Coordinating bus feeder lines with metro/rail arrivals can dramatically reduce transfer wait. However, platform capacities, dwell time requirements, cycle time constraints, and operator labor rules complicate schedule synchronization. This problem asks you to generate a 2‑hour cyclic timetable for 3 bus lines and 1 metro line across two transfer hubs, guaranteeing robust transfers for the busiest OD pairs while respecting headways, platform no‑overlap, and vehicle cycle constraints.

### Scenario: Two hubs, peaky demand, and constrained platforms

The metro runs every 10 minutes with variable dwell depending on load. Bus lines A, B, C serve radial corridors and must meet the metro at hubs H1 and H2. Platforms at each hub can berth only 2 buses simultaneously; layover space is limited. Driver shifts constrain continuous duty lengths, and layover buffers are required. Travel times vary mildly by direction; some segments have bus lanes.

### Given Information:

**[Data/Parameters Section]**
- Metro line with cycle time C_m, dwell times, arrival slots at hubs
- Bus lines L={A,B,C} with route segments, travel times per direction, desired headways (e.g., 10–12 min)
- Platforms per hub with capacity 2; minimum dwell/layover times
- Transfer OD pairs with target maximum transfer wait W* and priority weights

### Constraints:

**[Constraint Categories]**
1. **Regular/Cyclic**: Departures repeat with period C (e.g., 10–12 min); headways within band
2. **NoOverlap**: At each hub, simultaneous platform occupancy ≤ capacity
3. **Precedence**: For each vehicle, trip sequence with turnarounds and layovers must respect cycle constraints
4. **Cumulative**: Driver duty time per block ≤ limit; layover resource slots limited
5. **Transfer SLAs**: For chosen OD pairs, scheduled arrivals/departures must ensure wait ≤ W*

### Task/Objective:

Minimize weighted transfer waits and schedule deviation from target headways while avoiding platform conflicts and excessive duty times; output departure/arrival times for all trips and platform assignments.

## 2. Problem design

### Domain
Cyclic scheduling with shared platform resources and transfer time constraints.

### Variable space
- Departure times dep[l,trip], arrival times arr[l,trip] per line and trip within the cycle
- Platform assignment plat[h,slot]
- Duty block intervals for drivers

### Constraints
- Headway bands using regular patterns; sequence feasibility across route segments
- Platform no‑overlap constraints per hub
- Transfer time from metro to bus (and vice versa) ≤ W* for priority OD pairs
- Duty accumulation and layover minima

### Objective(s)
Lexicographic: (1) minimize weighted transfer wait; (2) minimize headway variance; (3) minimize platform conflicts and overtime.

### Relaxation opptions
Allow small SLA exceedances with penalties; allow slight headway band deviations during peak loadings.

## 3. Extra

### Learning Connections
- **Regular** cyclic timetables
- **NoOverlap** and **Cumulative** at platforms and duties
- **Precedence** along route segments

### Industry Relevance
- **Ridership**: Better transfers grow demand
- **Reliability**: Platform management reduces dwell delays
- **Efficiency**: Balanced duties reduce overtime

### Extensions and Variations
- Skip‑stop and short‑turn trips
- Real‑time control margins
- Special events overlays

**Advanced Challenges:**
1. Stochastic dwell times and robust buffers
2. Coordinating express vs local overlays
3. Platform reallocation during disruptions

**Related Problems:**
- Train timetabling
- Vehicle and crew scheduling

## 4. Implementation Notes

**Implementation Hints:**
- Express each line’s cyclic schedule as offsets modulo the cycle; use regular constraints to bound headway variations.
- Model platform occupancy as NoOverlap on dwell intervals; include layover intervals between trips to respect duty and vehicle cycle constraints.
- Tie key transfer pairs by constraining bus departures relative to metro arrivals within SLA windows; add slack variables for robustness and penalize them.
- Optimize lexicographically: transfer waits first, then headway variance, then platform conflicts and overtime.

**Difficulty Scaling:**
- **Beginner**: 1 hub, 2 bus lines
- **Intermediate**: 2 hubs, 3 bus lines, 1 metro
- **Advanced**: 3 hubs, 5 bus lines, 2 rail lines
