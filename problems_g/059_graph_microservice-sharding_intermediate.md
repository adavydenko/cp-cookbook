# Microservice Graph Sharding with Traffic and Compliance Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Graph Partitioning
- **Question Number**: GRP-059
- **Difficulty Level**: Intermediate
- **Learning Objective**: Partition a service dependency graph into K shards minimizing cross-shard traffic under capacity and compliance rules
- **Related Topics**: Graph Partitioning, GCC, Table, Soft Constraints, Symmetry Breaking
- **Estimated Time**: 65 minutes
- **Taga**: [microservices, partitioning, sharding, compliance]

---

## 1. Problem Framing

A platform team must place hundreds of microservices into a small number of shards (clusters or namespaces). Calls between services incur latency and cost if they cross shards, while calls inside a shard are fast and cheap. Each shard has CPU/memory capacity and sometimes geographic compliance constraints (e.g., services handling EU PII must run in EU shards). Some service pairs must be co-located due to tight latency SLOs; others must be separated for resilience and blast radius control. The goal is to assign each service to a shard to minimize cross-shard traffic cost while respecting shard capacities, co-location/separation policies, and compliance requirements.

### Scenario: Three shards with mixed workloads and policies

There are K=3 shards: EU, US-East, and US-West. Each shard has a CPU budget and a memory budget. The service call matrix provides average QPS and serialized payload per edge to estimate cross-shard cost. A set of services process EU PII and must be placed in the EU shard. A few stateful stores must not be co-located in the same shard. Several latency-critical RPC pairs should be co-located where possible.

### Given Information:

**Data/Parameters Section**
- Directed graph G=(V,E); for each service v∈V: cpu[v], mem[v], tags[v] (e.g., EU_PII)
- For each edge (u→v)∈E: traffic qps[u,v], payload bytes[u,v]; cost per cross-shard unit cost_c
- Shards S={EU, USE, USW} with capacities CPU[s], MEM[s]
- Co-location pairs CoLoc, separation pairs Sep; compliance rules comp[v]⊆S allowed shards

### Constraints:

**Constraint Categories**
1. Assignment: each service assigned to exactly one shard s∈S
2. Capacity/GCC: Σ_{v assigned to s} cpu[v] ≤ CPU[s] and Σ mem[v] ≤ MEM[s]
3. Compliance/Table: service v can only be in shards comp[v]; EU_PII services restricted to EU
4. Co-location/Separation: for (a,b)∈CoLoc enforce shard[a]=shard[b]; for (a,b)∈Sep enforce shard[a]≠shard[b]
5. Symmetry Breaking: order shard loads to reduce equivalent partitions

### Task/Objective:

Minimize total cross-shard traffic cost estimated as Σ_{(u→v)∈E} cost_c·qps[u,v]·bytes[u,v]·1[shard[u]≠shard[v]], with soft penalties for violating suggested (non-mandatory) co-location hints.

## 2. Problem design

### Domain
Labeling V with shard IDs S; costs induced by edges cut across shard boundaries.

### Variable space
- part[v]∈S: shard label for service v
- cut[u,v]∈{0,1}: 1 if part[u]≠part[v]
- loadCPU[s], loadMEM[s] shard loads; dev_load optional for balancing

### Constraints
- Σ_{s∈S} 1[part[v]=s] = 1 for each v
- Capacity: loadCPU[s]=Σ_{v:part[v]=s} cpu[v] ≤ CPU[s]; similarly for memory
- Compliance: part[v]∈comp[v]
- CoLoc/Sep: equalities and inequalities on part[·]
- cut[u,v] = 1 ⇔ part[u]≠part[v] (reified inequality)

### Objective(s)
Minimize Σ_{(u→v)∈E} cut[u,v]·cost_c·qps[u,v]·bytes[u,v] + α·Σ_{(a,b)∈CoLoc_soft} 1[part[a]≠part[b]] + β·Σ_s dev_load[s].

### Relaxation opptions
Allow small capacity overruns with heavy penalties; allow a limited number of separation violations for resilience testing with very high penalties; allow deviations from soft co-location hints.

## 3. Extra

### Learning Connections
- Graph partitioning with capacity/label constraints
- GCC and reified inequalities for cut edges
- Symmetry breaking to improve solver performance

### Industry Relevance
- Reduces latency and egress cost by minimizing cross-shard traffic
- Ensures regulatory compliance for data residency
- Improves reliability via separation policies

### Extensions and Variations
- Weighted balancing across shards for headroom
- Time-of-day varying traffic scenarios (multi-snapshot)
- Joint placement of databases and compute with anti-affinity

**Advanced Challenges:**
1. Multi-region shards with replication cost modeling
2. Failure domain constraints beyond shards (rack/zone)
3. Blue/green rollout partition with temporary duplication

**Related Problems:**
- k-way graph partitioning
- Facility location with assignment costs

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 40 services, 2 shards
- Intermediate: 120 services, 3 shards
- Advanced: 300 services, 4–5 shards with complex policies

**Implementation Hints:**
- Precompute edge weights w[u,v]=qps·bytes to quantify cut cost; ignore edges below a threshold during early search.
- Start with compliance filtering to reduce candidate shards per service, then add capacity constraints and co-location/separation.
- Add cut[u,v] as reified inequality only for edges above a percentile to reduce model size; tighten later for optimality.
