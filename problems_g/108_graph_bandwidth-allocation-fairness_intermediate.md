# Bandwidth Allocation with Fairness and QoS on a Network (Intermediate)

## Question Metadata
- **Problem Category**: Graph Coloring & CSP
- **Question Number**: GRP-108
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate bandwidth to flows across links with capacity, QoS, and fairness objectives
- **Related Topics**: Multi-commodity Flow, atMost/atLeast, Soft Constraints, Max–Min Fairness
- **Estimated Time**: 70 minutes
- **Taga**: [bandwidth, fairness, qos, network]

---

## 1. Problem Framing

An operator must allocate bandwidth to a set of user flows traversing a fixed IP/MPLS network. Each flow has a demand, latency/QoS class, and a preselected path (or small set of candidate paths). Links have capacities and class-based priorities. The goal is to assign per-flow rates that respect link capacities and QoS reservations while maximizing fairness (e.g., max–min or proportional fairness) and penalizing unserved demand.

### Scenario: Backbone with class reservations

Network of 40 links and 30 flows. Each flow belongs to a QoS class (Gold/Silver/Bronze). Gold must receive at least a minimum reserved share where possible; Silver and Bronze are best-effort with proportional fairness. Some flows have alternate paths; selecting one path fixes the link usage pattern.

### Given Information:

**Data/Parameters Section**
- Graph G=(V,E) with link capacities cap[e]
- Flows F with demand D[f], class cls[f]∈{Gold,Silver,Bronze}
- Path sets P_f ⊆ Paths for each flow; binary select z[f,p]
- Incidence a[e,f,p]∈{0,1} whether path p of f uses link e
- Reserved capacities res[e,Gold] for class Gold

### Constraints:

**Constraint Categories**
1. Path Selection: Σ_{p∈P_f} z[f,p] = 1 for each flow (choose one path)
2. Link Capacity: for each link e, Σ_f Σ_p a[e,f,p]·rate[f]·z[f,p] ≤ cap[e]
3. Class Reservation: Σ_{f:cls=Gold} Σ_p a[e,f,p]·rate[f]·z[f,p] ≥ min( res[e,Gold], total_gold_demand_on_e ) (soft if infeasible)
4. Rate Bounds: 0 ≤ rate[f] ≤ D[f]

### Task/Objective:

Maximize a fairness objective (e.g., Σ_f w[f]·log(rate[f]) for proportional fairness) − penalties for reservation shortfalls and unserved demand.

## 2. Problem design

### Domain
Continuous rates with binary path selections; linear link constraints; convex fairness objective (if using log) or max–min via iterative CP.

### Variable space
- z[f,p]∈{0,1} path selection
- rate[f]≥0 allocated bandwidth
- slack_res[e]≥0 for reservation shortfalls

### Constraints
- Path selection per flow
- Link capacity coupling z and rate
- Reservation shortfall slack for Gold per link

### Objective(s)
Maximize Σ_f w[f]·log(ε + rate[f]) − α·Σ_e slack_res[e] − β·Σ_f (D[f] − rate[f])_+.

### Relaxation opptions
Allow small capacity overshoot with heavy penalties; allow splitting across 2 paths by relaxing Σ z≤2 (optional extension).

## 3. Extra

### Learning Connections
- Coupled routing and bandwidth allocation
- Fairness functions (log utility) vs. max–min lexicographic goals
- Soft reservations with link-level penalties

### Industry Relevance
- QoS provisioning on backbones
- SLA-aware resource allocation
- Practical policy knobs: weights per class

### Extensions and Variations
- Latency constraints via path filtering
- Multi-slot (time) allocation
- Admission control (reject flows under thresholds)

**Advanced Challenges:**
1. Max–min fairness via bisection on target rate and feasibility checks
2. Joint path/rate optimization with per-class weights
3. Robustness to demand uncertainty with worst-case penalties

**Related Problems:**
- Frequency assignment and graph coloring analogs
- Multi-commodity flow with concave utilities

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: fixed single path per flow, linear objective
- Intermediate: path choice + proportional fairness
- Advanced: multi-period, joint fairness and reservations

**Implementation Hints:**
- Linearize link constraints with selected paths: introduce x[e,f]=rate[f] if z[f,p]=1 and a[e,f,p]=1; or use big‑M linking on z and rate.
- For proportional fairness, solve as convex optimization; for CP/MIP, approximate log with piecewise linear segments.
- For max–min, iteratively raise a common rate floor ρ and test feasibility with rate[f]≥min(D[f],ρ); then allocate residual fairly.
