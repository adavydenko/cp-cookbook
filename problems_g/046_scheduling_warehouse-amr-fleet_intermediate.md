# Warehouse AMR Fleet Scheduling with Charging and Congestion (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-046
- **Difficulty Level**: Intermediate
- **Learning Objective**: Schedule autonomous mobile robots (AMRs) for picks, transfers, and charging under aisle congestion
- **Related Topics**: NoOverlap, Precedence, Cumulative, Sequence/Stretch, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [warehouse, robotics, scheduling, charging]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: High‑throughput warehouses deploy fleets of autonomous mobile robots (AMRs) to shuttle totes between storage aisles, picking stations, and packing. Throughput depends on sequencing jobs, preventing aisle conflicts, and interleaving opportunity charging to avoid deep discharges that degrade batteries. The goal is to assign and sequence tasks per AMR over a 6–8 hour horizon, insert charging where needed, and respect station and aisle capacities so service level targets are met.]

### Scenario: Peak shift with tight SLAs

[PROBLEM_DETAILED_DESC: Fifty AMRs serve 24 pick stations and 6 pack stations. Each AMR starts with a state‑of‑charge (SoC) and has a preferred SoC window (40–80%). Tasks (pick→transfer→drop) have due times and precedence; some require specific totes in given aisles. Aisles are one‑way per time slice to reduce conflicts; stations have limited berths. Chargers are shared (12 ports), and a charge session must last at least 10 minutes to be effective.]

### Given Information:

**[Data/Parameters Section]**
- Robots K={1..50} with initial SoC soc0[k], speed, battery capacity B
- Tasks J with sequence (aisle a[j] → station s[j] → pack p[j]), durations dur_pick[j], dur_drop[j], due time due[j]
- Aisles A with capacity capA[a] (max AMRs concurrently), time‑sliced direction dir[a,h]∈{fwd,bwd}
- Stations S with berths capS[s]; chargers C with ports capC and charge rate r (SoC units/min)
- Minimum charge session minchg; SoC bounds [θmin, θmax]

### Constraints:

**[Constraint Categories]**
1. **NoOverlap**: Each AMR executes one interval at a time (move/task/charge)
2. **Cumulative**: Aisle occupancy ≤ capA; station berths ≤ capS; chargers used ≤ capC
3. **Precedence**: pick→transfer→drop within each task; optional staging before pack

### Task/Objective:

[PROBLEM_OBJECTIVE: Meet task due times and maximize on‑time throughput while minimizing lateness, congestion penalties, and deep‑discharge events.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Time horizon H partitioned into discrete minutes; resources include per‑robot timelines, aisle capacities capA[a], station berths capS[s], and charger ports capC.]

### Variable space
[PROBLEM_VARIABLES: For each robot k and activity u, an interval I[k,u] with start s[k,u] and end e[k,u], where u ∈ {move arcs, pick j, drop j, charge}; binary assign[k,j] ∈ {0,1} assigns task j to robot k; soc[k,h] ∈ [0,B] is SoC at time h; occA[a,h], occS[s,h], chg[h] are non‑negative integers capturing aisle/station/charger usage.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Σ_k assign[k,j] = 1 ∀j; (ii) NoOverlap on {I[k,u]} ∀k; (iii) e[k,pick j] + travel/setup ≤ s[k,drop j]; (iv) Σ_k inAisle(k,a,h) ≤ capA[a] and forbid counter‑flow when dir[a,h] mismatches; (v) Σ_k atStation(k,s,h) ≤ capS[s]; chg[h] ≤ capC; (vi) soc[k,h+1] = soc[k,h] − e_use(k,h) + r·active_charge[k,h], with θmin ≤ soc[k,h] ≤ θmax and |charge interval| ≥ minchg; (vii) e[k,drop j] ≤ due[j] + tardy[j], tardy[j] ≥ 0.]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Lexicographic objective: minimize (1) Σ_j tardy[j]; (2) Σ_h (overAisle[h]+overBerth[h]+overChg[h]) + Σ_{k,h} deepDischargeSlack[k,h]; (3) makespan max_k e[k,last].]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow limited over‑occupancy via slacks overAisle/overBerth/overChg; permit brief SoC dips via deepDischargeSlack; soften a small subset of low‑priority due[j] with penalties.]

## 3. Extra

### Learning Connections

This problem integrates:
- **NoOverlap/Disjunctive**: AMR timelines
- **Cumulative**: Aisles, stations, chargers
- **Precedence**: Task phases

### Industry Relevance

[Problem domain] problems are important because:
- **Throughput**: Better sequencing boosts picks/hr
- **Battery Health**: Avoid deep cycles
- **Safety**: Fewer aisle conflicts

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- Dynamic one‑way aisle policy optimized jointly
- Heterogeneous robots and chargers
- Joint SKUs batching and AMR routing

**Advanced Challenges:**
1. Multi‑floor elevators as scarce resources
2. Maintenance tasks inserted online
3. Uncertainty in travel times and station dwell

**Related Problems:**
- Job shop with secondary resources
- Vehicle scheduling with charging

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 10 AMRs, 40 tasks, 4 chargers
- **Intermediate**: 50 AMRs, 200 tasks, 12 chargers
- **Advanced**: 100 AMRs, 600 tasks, mixed chargers

**Implementation Hints:**
- Build an initial feasible plan by assigning tasks greedily by due time and inserting minimum charge blocks when SoC drops below a safety buffer.
- Model aisles as cumulatives with time‑sliced direction; add strong penalties for counter‑flow to deter violations before hard‑banning.
- Use sequence‑dependent transitions between move and task intervals to include realistic travel/setup times.
- Iterate: tighten SoC bounds and congestion penalties after feasibility to improve quality. 