# Just-in-Time vs Just-in-Case Inventory Planning (Hard)

## Question Metadata
- **Problem Category**: Network/Inventory
- **Question Number**: NET-029
- **Difficulty Level**: Hard
- **Learning Objective**: Optimize multi-echelon inventory with service and disruption risk
- **Related Topics**: Multi-period Flow, GCC, Precedence, Soft Constraints, Lexicographic
- **Estimated Time**: 110 minutes
- **Taga**: [inventory, supply-chain, resilience]

---

## 1. Problem Framing

A retailer manages 50 SKUs across suppliers, a central DC, and 12 stores. It must balance lean JIT replenishment with JIC safety stocks under disruption risk and service-level targets.

### Scenario: Multi-echelon, multi-period flows with risk-aware buffers

### Given Information:

**[Data/Parameters Section]**
- Periods t=1..T (weeks); demand dem[store,sku,t]
- Lead times L[supplier→DC], L[DC→store]
- Holding cost h, ordering cost K, stockout penalty π
- Service level targets SL[sku]
- Disruption scenarios Ω with lead time and capacity shocks

### Constraints:

**[Constraint Categories]**
1. **Flow Balance**: Inventory_t+1 = Inventory_t + receipts − demand
2. **Capacity**: Supplier and DC processing limits
3. **Service Levels**: Chance or buffer stock constraints per SKU

### Task/Objective:

Minimize total cost while meeting service levels across scenarios; output order quantities and safety stocks.

## 2. Problem design

### Domain
Time-indexed inventory and order decisions with scenario considerations.

### Variable space
- q_sup[s,sku,t], q_dc[sku,t], q_store[store,sku,t] ≥ 0
- inv_dc[sku,t], inv_store[store,sku,t] ≥ 0
- ss[sku] safety stock levels

### Constraints
- Lead-time receipts modeled via precedence/lagged flows
- Service: fill rate or (s,S) approximation with GCC on stockouts per period
- Capacity by period; backorders allowed with penalty

### Objective(s)
Minimize Σ costs + λ·stockout_penalties + μ·variance_of_orders (stability).

### Relaxation opptions
Allow service level shortfalls with penalties; allow expedited shipments at higher cost.

## 3. Extra

### Learning Connections
- **Multi-period flow**
- **Service level** modeling via soft constraints
- **Lexicographic** stability vs. cost

### Industry Relevance
- **Resilience**: Balance JIT/JIC
- **Cost**: Reduce holding and stockouts
- **Service**: Meet SLAs

### Extensions and Variations
- Multi-DC network
- Substitution across SKUs
- Perishables with spoilage

**Advanced Challenges:**
1. Stochastic lead times
2. Vendor MOQ and calendars
3. Inventory pooling

**Related Problems:**
- Newsvendor multi-period
- Base-stock policies

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc time-indexed flows
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Scenario robustness

**Difficulty Scaling:**
- **Beginner**: 10 SKUs, 4 stores
- **Intermediate**: 30 SKUs, 8 stores
- **Advanced**: 50 SKUs, 12 stores
