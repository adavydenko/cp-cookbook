# Cloud Batch Job Scheduling with Deadlines and Precedence (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-066
- **Difficulty Level**: Intermediate
- **Learning Objective**: Schedule CPU/GPU batch jobs with deadlines, precedence, and cost-aware machine choices
- **Related Topics**: NoOverlap, Cumulative, Precedence, Piecewise Costs, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [cloud, batch, scheduling, deadlines]

---

## 1. Problem Framing

A data platform runs nightly batch workflows with tasks that require CPUs, GPUs, or both. Jobs have precedence relations (extract→transform→train→report), deadlines aligned to business SLAs, and heterogeneous instance types with different costs. Instances have limited cores and GPUs per hour. Some jobs are skippable with degraded output quality (soft). The goal is to assign start times and instance choices to all jobs to meet precedence and deadlines while minimizing cost and lateness.

### Scenario: Nightly SLA run 20:00–06:00

There are 48 tasks across 9 DAGs. Instance types: c-standard (32 vCPU), g-1xGPU, g-4xGPU; each billed per hour with partial-hour rounding. Certain training tasks need ≥1 GPU; ETL tasks need CPU only. Two shared feature stores limit concurrent IO to 2 tasks each. Deadlines: 04:00 for reports, 05:30 for dashboards.

### Given Information:

**Data/Parameters Section**
- Tasks J with durations dur[j] by instance type, resource needs (cpu[j], gpu[j])
- Precedence edges E: j→k
- Instance pool per hour: CPU capacity C[h], GPU capacity G[h]
- Cost per hour per instance type; billing rounds up to full hour
- Deadlines dl[j]; penalty weights w[j]
- Shared resources R={IO1, IO2} with capacity 2

### Constraints:

**Constraint Categories**
1. Precedence: end[j] ≤ start[k] for all j→k
2. Cumulative: per hour h, Σ running cpu[j] ≤ C[h], Σ running gpu[j] ≤ G[h]
3. NoOverlap on shared IO resources: at most 2 IO-heavy tasks overlap per store
4. Deadlines: end[j] ≤ dl[j] + tard[j], tard[j]≥0
5. Instance choice consistency: chosen type must satisfy cpu/gpu requirements; duration depends on type

### Task/Objective:

Minimize total cost (instance-hours) + Σ w[j]·tard[j], with lexicographic priority on zero tardiness if feasible.

## 2. Problem design

### Domain
Time-indexed scheduling with renewable resources (CPU/GPU/IO) and type-dependent processing times/costs.

### Variable space
- start[j], end[j] for each task; interval I[j]
- type[j] ∈ {c, g1, g4}; binary selection z[j,t]
- running indicators run[j,h] for hour h; tard[j] ≥ 0

### Constraints
- Precedence constraints on intervals
- Resource cumulatives per hour using run[j,h] and type capacities
- Duration binding: end[j] = start[j] + Σ_t z[j,t]·dur[j,t]; Σ_t z[j,t]=1
- Billing: bill_h[h] ≥ Σ_j run[j,h] mapped to instance counts; cost computed from billable hours per type
- Deadline slacks tard[j]

### Objective(s)
Minimize Σ_t cost[t]·billable_hours[t] + α·Σ_j w[j]·tard[j].

### Relaxation opptions
Allow controlled CPU/GPU cap overruns with steep penalties; allow skipping low-impact jobs with penalty; allow shifting IO limits with small slack.

## 3. Extra

### Learning Connections
- Cumulative resources with heterogeneous types
- Precedence DAG scheduling
- Piecewise/billing rounding cost modeling

### Industry Relevance
- Meets nightly SLAs at minimal spend
- Avoids GPU bottlenecks
- Shares IO stores safely

### Extensions and Variations
- Spot instance interruptions with restart overhead
- Multi-region capacity pools with egress costs
- Carbon-aware objective weighting

**Advanced Challenges:**
1. Preemption with checkpoint times
2. Mixed integer rounding for billing aggregation
3. Multi-day carryover tasks

**Related Problems:**
- Multiprocessor scheduling with resource limits
- Project portfolio scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 16 tasks, 1 GPU type, fixed CPU
- Intermediate: 48 tasks, 3 types, IO stores
- Advanced: 120 tasks, multi-region pools, spot scenarios

**Implementation Hints:**
- Build hour-level cumulatives for CPU/GPU; derive billable hours from ceiling of active instance-hours per type.
- Start with a topological order schedule to seed feasible starts; then swap types to reduce cost under slack.
- Use lexicographic objective: eliminate tardiness, then minimize cost; or solve with escalating penalty α.
