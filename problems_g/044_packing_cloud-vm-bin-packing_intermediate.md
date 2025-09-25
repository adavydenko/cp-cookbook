# Cloud VM Bin Packing with Anti-Affinity and IOPS Limits (Intermediate)

## Question Metadata
- **Problem Category**: Packing
- **Question Number**: PAC-044
- **Difficulty Level**: Intermediate
- **Learning Objective**: Place VMs/containers on hosts with multi-dimensional capacities and anti-affinity
- **Related Topics**: Multi-dimensional Packing, atMost/atLeast, Cumulative, Table, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [cloud, bin-packing, scheduling]

---

## 1. Problem Framing

A cloud operator must place 400 VMs (or containers) onto a pool of 120 hosts. Each VM requests CPU cores, memory, disk, and network egress; some require GPUs. Hosts have per‑resource capacities and per‑disk IOPS limits. To improve resilience, certain VMs must not co‑locate (anti‑affinity), while others should be spread across failure domains (racks/availability zones). Conversely, latency‑sensitive microservices should be co‑located with their caches. The problem is to decide placements and, optionally, the number of active hosts to minimize cost while honoring constraints.

### Scenario: Heterogeneous cluster with failure domains

Hosts are grouped into 6 racks with separate power domains. Some hosts support GPUs; some are memory‑optimized. Storage is local NVMe with per‑device IOPS caps that multiple VMs share cumulatively. Network egress is charged; consolidating noisy‑neighbor VMs can create contention. The operator can power down idle hosts to save energy or keep headroom for bursts.

### Given Information:

**[Data/Parameters Section]**
- VMs V with demands cpu[v], mem[v], disk[v], iops[v], net[v], gpu[v]∈{0,1}
- Hosts H with capacities CPU[h], MEM[h], DISK[h], IOPS[h], NET[h], GPU[h]
- Racks Z with mapping rack[h]
- Anti‑affinity sets A_k ⊆ V; affinity pairs P (co‑locate) and spread sets S_g across racks
- Cost per active host cost[h]

### Constraints:

**[Constraint Categories]**
1. **Capacities**: Σ_{v} demand_r[v]·x[v,h] ≤ capacity_r[h] for r∈{CPU,MEM,DISK,IOPS,NET,GPU}
2. **Cumulative**: IOPS usage across VMs per host ≤ IOPS[h]
3. **Affinity/Anti‑affinity**: x[v,h] + x[v',h] ≤ 1 for (v,v')∈A_k; co‑locate pairs require same h
4. **Spread/GCC**: VMs in S_g must span at least k racks; bound counts per rack via GCC
5. **GPU/Table**: gpu[v]=1 ⇒ assign only to GPU‑capable hosts

### Task/Objective:

Minimize total cost of active hosts and balance load to avoid hotspots; output x[v,h] placements and active host set.

## 2. Problem design

### Domain
Binary placement with per‑resource sums and rack‑level distribution.

### Variable space
- x[v,h] ∈ {0,1}; y[h] ∈ {0,1} host active indicators
- rack_count[g,z] for spread tracking

### Constraints
- Σ_h x[v,h] = 1 for each VM
- Resource sums per host bounded and linked to y[h]
- Anti‑affinity and co‑location pairs
- GCC/atLeast across racks for spreads

### Objective(s)
Lexicographic: (1) minimize Σ cost[h]·y[h]; (2) minimize maximum utilization across resources; (3) minimize migrations (if starting from a baseline).

### Relaxation opptions
Allow soft anti‑affinity violations with heavy penalties; allow fractional spreads for small groups; allow slight over‑utilization with penalty to capture bursting.

## 3. Extra

### Learning Connections
- **Multi‑dimensional packing** across CPU/MEM/IOPS/NET
- **Cumulative** modeling for IOPS
- **GCC/atMost/atLeast** for distribution and spreading

### Industry Relevance
- **Cost/Energy**: Consolidate and power down
- **Reliability**: Failure domain spreading
- **Performance**: Avoid noisy neighbors and I/O hotspots

### Extensions and Variations
- NUMA/socket awareness and CPU pinning
- Live migration scheduling coupling
- Carbon/price‑aware placement across regions

**Advanced Challenges:**
1. Interference‑aware packing (performance models)
2. Multi‑tier storage with per‑tier IOPS
3. Mixed VM/container workloads with overcommit

**Related Problems:**
- Bin packing with conflicts
- Multiprocessor scheduling

## 4. Implementation Notes

**Implementation Hints:**
- Link host activation y[h] to resource sums so idle hosts can be powered down. Start with capacity feasibility, then add anti‑affinity.
- For IOPS, either use a cumulative per host or add a soft cap with penalties to discourage hotspots while allowing feasibility.
- Encode rack spreading via GCC per rack and group; gradually tighten spreads to reach required diversity without exploding search early.
- Layer objectives: first minimize active hosts, then balance utilization (min‑max), then minimize migrations if you have a baseline.

**Difficulty Scaling:**
- **Beginner**: 120 VMs, 40 hosts
- **Intermediate**: 400 VMs, 120 hosts
- **Advanced**: 1,000 VMs, 300 hosts
