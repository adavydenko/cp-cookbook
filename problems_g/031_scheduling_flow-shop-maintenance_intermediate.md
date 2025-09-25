# Flow Shop Scheduling with Maintenance Windows (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-031
- **Difficulty Level**: Intermediate
- **Learning Objective**: Sequence jobs in a flow shop with machine maintenance downtime
- **Related Topics**: NoOverlap, Precedence, Cumulative, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [flow-shop, maintenance, manufacturing]

---

## 1. Problem Framing

A factory processes 18 jobs across 4 machines in the same order (flow shop). Each machine has planned maintenance windows that block processing. Some jobs have due dates and sequence-dependent setups.

### Scenario: Throughput with downtime and due date adherence

### Given Information:

**[Data/Parameters Section]**
- Machines M={1..4}; Jobs J={1..18}
- Processing times p[j,m]
- Maintenance windows on machine m: W[m] = list of [start,end]
- Setup time s[m,prev,cur]
- Due dates dd[j]

### Constraints:

**[Constraint Categories]**
1. **Precedence**: For each job j, operations follow m=1→2→3→4
2. **NoOverlap**: Per machine, operations and maintenance intervals cannot overlap
3. **Cumulative**: Optional shared resource (operator) limiting concurrent setups

### Task/Objective:

Minimize total weighted tardiness and makespan; output operation start/end per machine.

## 2. Problem design

### Domain
Interval variables for operations with machine disjunction.

### Variable space
- I[j,m] intervals with length p[j,m]
- start[j,m], end[j,m]
- seq[m] machine order variable for setups

### Constraints
- NoOverlap(seq[m]) with transition times = s[m,prev,cur]
- Precedence end[j,m] ≤ start[j,m+1]
- Blackout: I[j,m] must not intersect any window in W[m]

### Objective(s)
Minimize α·Σ tardiness[j] + β·makespan.

### Relaxation opptions
Allow minor overlap into maintenance with large penalty; allow expedited setup shortcuts with cost.

## 3. Extra

### Learning Connections
- **NoOverlap** with transition times
- **Precedence** across machines
- **Cumulative** shared setup crew

### Industry Relevance
- **Uptime**: Respect maintenance
- **Delivery**: Meet due dates
- **Efficiency**: Lower setups

### Extensions and Variations
- Unplanned breakdowns scenarios
- Overtime maintenance shifts
- Batch-compatible jobs

**Advanced Challenges:**
1. Blocking flow shop (no buffers)
2. Hybrid flow shop with parallel machines
3. Energy-aware tariffs

**Related Problems:**
- Job shop with downtime
- Resource leveling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools intervals + transitions
- **Alternative**: MiniZinc noOverlap with transitions
- **Extensions**: Tardiness via reified lateness

**Difficulty Scaling:**
- **Beginner**: 8 jobs, 3 machines
- **Intermediate**: 18 jobs, 4 machines
- **Advanced**: 40 jobs, 6 machines
