# Microservice Placement with Affinity/Anti-Affinity and SLOs (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-054
- **Difficulty Level**: Intermediate
- **Learning Objective**: Place services on nodes with CPU/memory/IO limits, affinities, and latency SLOs
- **Related Topics**: Multi-dimensional Packing, atMost/atLeast, Cumulative, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [cloud, k8s, placement, SLO]

---

## 1. Problem Framing

[PROBLEM_GENERAL_DESC: A platform team must place microservices on a cluster with CPU, memory, and disk I/O limits. Some services require co-location (affinity) for low latency, others must be separated (anti-affinity) for resilience. Each service has replicas and SLO-driven latency budgets influenced by network hops. The goal is to place replicas on nodes to meet resource limits and SLOs while minimizing imbalance and violation penalties.]

### Scenario: Mixed workloads on a 3-rack cluster

[PROBLEM_DETAILED_DESC: There are 70 services with 1–10 replicas each, including stateful databases (high IOPS) and stateless APIs. Nodes are grouped into 3 racks; cross-rack traffic adds latency. Some services must spread across racks, others co-locate with caches. Nodes differ in CPU/memory, and some have NVMe for IOPS.]

### Given Information:

**[Data/Parameters Section]**
- Services S with replicas R[s], demands cpu[s], mem[s], iops[s]
- Nodes N with capacities CPU[n], MEM[n], IOPS[n], rack r[n]
- Affinity pairs Aff and anti-affinity pairs Anti; spread groups Spread with min racks
- Latency budgets L[s] and hop penalties hop[rack1,rack2]

### Constraints:

**[Constraint Categories]**
1. **Capacities**: Σ assigned replicas’ resources ≤ node capacities
2. **Affinity/Anti-Affinity**: co-location or separation enforced per pair
3. **Spread/GCC**: services in Spread must cover ≥ k racks
4. **SLO/Hops**: latency penalty from placements must be ≤ L[s]

### Task/Objective:

[PROBLEM_OBJECTIVE: Minimize total SLO penalties and resource imbalance; secondary minimize number of active nodes.]

## 2. Problem design
[This section helps to formulate the problem in math terms]

### Domain
[PROBLEM_DOMAIN_DESC: Multi-bin multi-resource assignment with rack-level topology and pairwise placement relations.]

### Variable space
[PROBLEM_VARIABLES: x[s,r,n]∈{0,1} replica r of service s placed on node n; y[n]∈{0,1} node activation; z[s] latency penalty.]

### Constraints
[PROBLEM_CONSTRAINTS: (i) Σ_n x[s,r,n]=1 for each replica; (ii) Σ_{s,r} cpu[s]·x[s,r,n] ≤ CPU[n] etc.; (iii) For (s1,s2)∈Aff ensure some replica co-location; for (s1,s2)∈Anti ensure no replica co-location; (iv) Rack spread for groups: count distinct racks ≥ k; (v) Latency penalty z[s] computed from placements ≤ L[s].]

### Objective(s)
[PROBLEM_OBJECTIVES_FN: Minimize Σ z[s] + α·max_node_util + β·Σ y[n].]

### Relaxation opptions
[PROBLEM_OPTIONS: Allow limited SLO overflow with penalties; allow temporary node activation beyond budget; convert hard affinities to soft with graded costs.]

## 3. Extra

### Learning Connections

This problem integrates:
- **Multi-dimensional packing** across CPU/MEM/IOPS
- **Affinity/Anti-affinity** placement
- **Topology-aware SLOs**

### Industry Relevance

[Problem domain] problems are important because:
- **Reliability**: Spread for fault domains
- **Performance**: SLO-aware co-location
- **Cost**: Fewer active nodes

### Extensions and Variations

[This section shows how the problem could be extended, what are the variations, etc.]
- NUMA/socket locality
- Heterogeneous storage tiers
- Carbon-aware rack preferences

**Advanced Challenges:**
1. Interference models for noisy neighbors
2. Burst buffer IOPS reservations
3. Live migration costs

**Related Problems:**
- Bin packing with conflicts
- VM placement

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 200 replicas, 50 nodes
- **Intermediate**: 600 replicas, 120 nodes
- **Advanced**: 1500 replicas, 300 nodes

**Implementation Hints:**
- Start by packing without affinities to ensure capacity feasibility; then add pairwise constraints and spreads.
- Model SLO latency by counting cross-rack pairs for each service; penalize overflow beyond L[s].
- Balance utilization by minimizing max_node_util or via squared deviations.
- Add node activation variables to allow power-down of idle nodes.
