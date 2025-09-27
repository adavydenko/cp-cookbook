# Cloud Computing Resource Allocation with Shared Infrastructure (Intermediate)

## Question Metadata
- **Problem Category**: Resource Sharing (Dynamic allocation with sharing constraints)
- **Question Number**: SHARE-30
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master resource sharing constraints for dynamic allocation and utilization optimization
- **Related Topics**: Resource Sharing, Cloud Computing, Dynamic Allocation
- **Estimated Time**: 50 minutes
- **Tags**: resource-sharing, cloud-computing, dynamic-allocation, infrastructure-optimization, multi-tenancy

---

## 1. Problem Framing

Cloud computing platforms must dynamically allocate shared computing resources across multiple tenants with varying workload patterns while ensuring performance guarantees, cost efficiency, and fair resource access. The challenge is to optimize resource sharing among competing applications while respecting isolation requirements, SLA commitments, and infrastructure constraints.

### Scenario: Multi-Tenant Cloud Infrastructure Optimization

A cloud service provider operates a data center with shared computing resources serving 8 enterprise clients with diverse workload patterns. The system must allocate CPU cores, memory, storage, and network bandwidth dynamically across 24-hour periods while maintaining performance SLAs, ensuring security isolation, and optimizing resource utilization and energy efficiency.

### Given Information:

**Enterprise Clients and SLA Requirements:**
- Client A: E-commerce (Variable load, 99.9% uptime, 2ms latency)
- Client B: Financial Services (High security, guaranteed resources, 99.99% uptime)
- Client C: Media Streaming (Bandwidth-intensive, 95% availability, scalable)
- Client D: Scientific Computing (Batch processing, flexible timing, high CPU)
- Client E: Database Services (Memory-intensive, consistent performance)
- Client F: Web Applications (Moderate load, cost-optimized)
- Client G: AI/ML Training (GPU-intensive, burstable, interruptible)
- Client H: Backup Services (Storage-intensive, low priority, off-peak)

**Available Infrastructure:**
- CPU Cores: 480 total (60 per server × 8 servers)
- Memory: 3.84 TB total (480 GB per server)
- Storage: 100 TB SSD + 500 TB HDD
- Network: 40 Gbps total bandwidth
- GPU Units: 32 high-performance units
- Power Budget: 120 kW maximum consumption

**Workload Patterns (24-hour cycle):**
- Peak hours (9 AM - 6 PM): High demand for A, B, E, F
- Off-peak (6 PM - 9 AM): Batch jobs for D, G, backup for H
- Maintenance windows: 2-4 AM (reduced capacity)

### Constraints:

**Resource Sharing Constraints**
1. **SLA Guarantees**: Minimum resource allocations for guaranteed performance
2. **Isolation Requirements**: Security boundaries between sensitive workloads
3. **Fair Sharing**: Prevent resource monopolization by any single client

**Infrastructure Constraints**
4. **Capacity Limits**: Total resources cannot exceed physical infrastructure
5. **Co-location Rules**: Some workloads cannot share physical servers
6. **Energy Constraints**: Power consumption within sustainable limits

### Task/Objective:

Allocate shared resources dynamically to maximize overall system utilization while meeting all SLA requirements and maintaining cost efficiency.

## 2. Problem design

### Domain

Clients C = {A, B, C, D, E, F, G, H}
Resources R = {CPU, Memory, Storage_SSD, Storage_HDD, Network, GPU}
Time slots T = {0, 1, 2, ..., 23} (hourly allocation)
Servers S = {S1, S2, S3, S4, S5, S6, S7, S8}

### Variable space

- `allocation[c][r][t]` ∈ [0, capacity[r]]: Resources allocated to client c for resource r at time t
- `server_assignment[c][s][t]` ∈ {0, 1}: Whether client c uses server s at time t
- `resource_utilization[r][t]` ∈ [0, 1]: Utilization ratio for resource r at time t
- `energy_consumption[t]` ∈ [0, 120]: Power consumption at time t (kW)

### Constraints

1. **Resource Capacity Constraints**:
   ```
   For each resource r and time t:
   sum(allocation[c][r][t] for c in C) ≤ capacity[r]
   
   For maintenance window t ∈ {2, 3}:
   sum(allocation[c][r][t] for c in C) ≤ 0.7 * capacity[r]
   ```

2. **SLA Minimum Guarantees**:
   ```
   Client A (E-commerce): allocation[A][CPU][t] ≥ 32 during peak hours
   Client B (Financial): allocation[B][CPU][t] ≥ 48, allocation[B][Memory][t] ≥ 256GB (always)
   Client C (Streaming): allocation[C][Network][t] ≥ 10Gbps during peak
   Client E (Database): allocation[E][Memory][t] ≥ 512GB (always)
   ```

3. **Isolation and Co-location Rules**:
   ```
   Financial (B) and other high-security cannot share servers:
   server_assignment[B][s][t] = 1 → server_assignment[c][s][t] = 0 for c ∈ {A,C,D}
   
   AI/ML (G) requires dedicated GPU servers:
   allocation[G][GPU][t] > 0 → exclusive_gpu_server_access[G][t]
   ```

4. **Fair Sharing Constraints**:
   ```
   For each resource r and time t:
   allocation[c][r][t] ≤ 0.4 * capacity[r] for any client c (prevent monopolization)
   
   For non-guaranteed resources:
   fair_share[c][r][t] = base_allocation + demand_proportional_share[c][r][t]
   ```

5. **Energy and Performance Constraints**:
   ```
   For each time t:
   energy_consumption[t] = sum(server_power[s] * server_utilization[s][t] for s in S)
   energy_consumption[t] ≤ 120 kW
   
   For each client c with SLA latency requirements:
   response_time[c][t] ≤ SLA_latency[c]
   ```

6. **Dynamic Allocation Rules**:
   ```
   Burstable resources for scalable clients:
   allocation[C][r][t] can scale up to 2x base allocation during peak demand
   
   Interruptible workloads (G, H):
   allocation[G][r][t] can be preempted for higher priority clients
   ```

### Objective(s)

Maximize weighted resource utilization efficiency:
```
maximize sum(priority_weight[c] * (allocation[c][r][t] / demand[c][r][t]) * SLA_bonus[c]
             for c in C, r in R, t in T)
             
- energy_penalty * sum(energy_consumption[t] for t in T)
```

### Relaxation options

If infeasible:
1. Allow temporary SLA violations with penalty costs during peak demand
2. Increase power budget to 130 kW for short periods
3. Allow shared server access for medium-security workloads
4. Permit resource over-subscription up to 110% with performance degradation

## 3. Extra

### Learning Connections

This problem integrates:
- **Resource Sharing**: Complex allocation with multiple competing demands
- **Dynamic Constraints**: Time-varying resource availability and demand
- **Multi-Objective Optimization**: Performance, cost, energy, and fairness trade-offs

### Industry Relevance

Cloud resource allocation problems are important because:
- **Market Growth**: Cloud services market growing 15% annually, requiring efficient resource management
- **Cost Optimization**: Proper allocation can reduce operational costs by 30-40%
- **SLA Compliance**: Service violations cost cloud providers $100K+ per incident in enterprise contracts

### Extensions and Variations

**Advanced Challenges:**
1. **Predictive Allocation**: Use machine learning to anticipate demand patterns
2. **Multi-Region Coordination**: Extend to geographically distributed data centers
3. **Spot Pricing Integration**: Include dynamic pricing for interruptible workloads

**Related Problems:**
- Telecommunications network resource allocation
- Manufacturing shared equipment scheduling
- Hospital shared resource management (ORs, equipment, staff)

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 4 clients, 3 resource types, 12-hour window
- **Intermediate**: 8 clients, 6 resource types, 24-hour dynamic allocation (current)
- **Advanced**: 20+ clients, multi-site coordination, real-time optimization

**Implementation Hints:**
- Model resource sharing with global capacity constraints and local fairness rules
- Use time-indexed variables for dynamic allocation patterns
- Consider hierarchical optimization: SLA guarantees first, then efficiency optimization
- Start with static allocation then add dynamic adjustment capabilities

---
