# Cloud Resource Allocation for AI Training Jobs (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-017
- **Difficulty Level**: Intermediate
- **Learning Objective**: Schedule GPU jobs with spot/reserved trade-offs and deadlines
- **Related Topics**: Cumulative, NoOverlap, Precedence, Piecewise Costs, Reified
- **Estimated Time**: 60 minutes
- **Taga**: [cloud, GPU, scheduling, AI]

---

## 1. Problem Framing

A startup runs 25 ML training jobs with varying GPU, CPU, and memory needs. Instances can be reserved or preemptible (spot) with cheaper prices but failure risk.

### Scenario: Meet deadlines at minimum expected cost

### Given Information:

**[Data/Parameters Section]**
- Jobs J with durations dur[j], GPU g[j], CPU c[j], memory m[j], deadline dl[j]
- Instance types T with capacities (G,C,M) and costs cost_res[t], cost_spot[t]
- Preemption probability p[t] and restart overhead r[j]
- Reserved pool limits per hour; spot capacity caps

### Constraints:

**[Constraint Categories]**
1. **Cumulative**: Aggregate G, C, M per time ≤ available
2. **NoOverlap**: Exclusive use per instance
3. **Precedence**: Data preprocessing before training and evaluation

### Task/Objective:

Minimize expected cost while meeting deadlines with high probability.

## 2. Problem design

### Domain
Time-indexed resource scheduling with job-instance assignment.

### Variable space
- I[j] interval; assign to instance k of type t
- b[j,t,mode] ∈ {0,1}: reserved/spot choice
- start[j], end[j]

### Constraints
- Cumulative resources per hour
- Mode selection reified to cost and failure risk buffers
- Slack: end[j] ≤ dl[j] − buffer(t)

### Objective(s)
Minimize Σ cost(mode,t)·len(j) + penalties for missed deadlines.

### Relaxation opptions
Allow controlled deadline misses with quadratic penalties; allow job splitting for checkpointed jobs.

## 3. Extra

### Learning Connections
- **Cumulative** multi-resource
- **Piecewise** expected costs for spot
- **Reified** mode selection

### Industry Relevance
- **Cost**: Optimize cloud spend
- **Reliability**: Deadline assurance
- **Scalability**: Many jobs and types

### Extensions and Variations
- Region-aware capacity
- Priority jobs with SLAs
- Multi-tenant fairness

**Advanced Challenges:**
1. Spot interruptions modeled as scenarios
2. Reserved capacity reservations over weeks
3. Data locality constraints

**Related Problems:**
- Multiprocessor scheduling
- Project scheduling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools CP-SAT intervals
- **Alternative**: MiniZinc cumulative
- **Extensions**: Chance constraints via buffers

**Difficulty Scaling:**
- **Beginner**: 8 jobs, 2 instance types
- **Intermediate**: 25 jobs, 4 types
- **Advanced**: 60 jobs, 6 types
