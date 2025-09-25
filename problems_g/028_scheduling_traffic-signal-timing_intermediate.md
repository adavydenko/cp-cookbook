# Urban Traffic Signal Timing with Coordinated Greens (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-028
- **Difficulty Level**: Intermediate
- **Learning Objective**: Schedule signal phases with offsets and minimum greens
- **Related Topics**: NoOverlap, Regular/Grammar, Cumulative, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [traffic, signals, scheduling, smart-city]

---

## 1. Problem Framing

A corridor of 10 intersections needs coordinated signal timing for AM peak. Each intersection has 4 phases with minimum green and clearance times. Progression bands should align along the corridor.

### Scenario: Cycle-based phase sequencing with offsets

### Given Information:

**[Data/Parameters Section]**
- Intersections I={1..10}; phases P={p1..p4}
- Cycle length C; min green gmin[p], amber a[p], all-red r[p]
- Offset off[i] per intersection; travel times between intersections
- Queue capacities cap[i]

### Constraints:

**[Constraint Categories]**
1. **Regular/Grammar**: Phase order per cycle (e.g., p1→p2→p3→p4)
2. **NoOverlap**: Conflicting movements cannot be green simultaneously
3. **Cumulative**: Queue spillback must not exceed cap[i]

### Task/Objective:

Minimize total delay and stops along the corridor; output phase times and offsets.

## 2. Problem design

### Domain
Intervals for greens within cycles; offsets align progression.

### Variable space
- start[i,p] ∈ [0,C), len[i,p] ≥ gmin[p]
- off[i] ∈ [0,C)

### Constraints
- Sequence phases with mandated clearances
- Conflict groups noOverlap within intersection
- Band alignment via travel-time-constrained offsets

### Objective(s)
Minimize Σ delay[i] + β·stops + γ·queue_overflow.

### Relaxation opptions
Allow minor deviations from cycle length and band widths with penalties.

## 3. Extra

### Learning Connections
- **NoOverlap** for conflict groups
- **Regular** for phase sequencing
- **Cumulative** for queues

### Industry Relevance
- **Mobility**: Reduced congestion
- **Safety**: Clearance times
- **Sustainability**: Lower idling emissions

### Extensions and Variations
- Adaptive timings per 15-min slice
- Pedestrian phases and priority
- Transit signal priority

**Advanced Challenges:**
1. Multiple corridors coordination
2. Incident-responsive offsets
3. Saturation robustness

**Related Problems:**
- Machine scheduling
- Event timetabling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools CP-SAT intervals
- **Alternative**: MiniZinc regular/noOverlap
- **Extensions**: Soft band constraints

**Difficulty Scaling:**
- **Beginner**: 4 intersections
- **Intermediate**: 10 intersections
- **Advanced**: 20 intersections
