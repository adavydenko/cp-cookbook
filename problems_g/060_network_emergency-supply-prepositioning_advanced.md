# Emergency Supply Pre‑Positioning with Scenario Robustness (Advanced)

## Question Metadata
- **Problem Category**: Network/Flow
- **Question Number**: NET-060
- **Difficulty Level**: Advanced
- **Learning Objective**: Decide pre‑positioning and distribution flows robust to disaster scenarios
- **Related Topics**: Multi‑commodity Flow, GCC, Precedence, Soft Constraints, Scenario Optimization
- **Estimated Time**: 95 minutes
- **Taga**: [disaster, logistics, prepositioning, robustness]

---

## 1. Problem Framing

Relief agencies stockpile emergency supplies (water, food, medical kits, shelter) at warehouses ahead of disasters. When an event occurs, damaged roads and surges in demand alter feasible flows. The challenge is to choose where and how much to pre‑position before the event and plan post‑event distribution so that across a set of scenarios (e.g., flood, earthquake) demand is met quickly with minimal shortages and cost. Some items have cold‑chain requirements or shelf‑life limits; vehicles and staff are limited.

### Scenario: Coastal state with flood and wind scenarios

Three pre‑positioning warehouses and twelve potential drop sites are available. Items include water, ready‑to‑eat meals, tarps, and medical kits. Two scenarios are considered: S1 (coastal flood) damages two bridges; S2 (wind) blocks different segments but leaves bridges passable. Each scenario has different demand vectors and road availability. Vehicles have capacity and duty limits; some items (medical) have priority weights.

### Given Information:

**Data/Parameters Section**
- Items I; nodes V with warehouses W⊂V and drop sites D⊂V
- Pre‑position amounts pre[w,i] to decide; scenario demands dem[s,d,i]
- Scenario‑dependent arc sets E_s with capacity cap_s[e] and travel time tt_s[e]
- Vehicle fleet K with capacity Q and duty limit H (optional aggregation)
- Priority weights w_prio[i]; holding costs h[i]; stockout penalty p[i]

### Constraints:

**Constraint Categories**
1. Pre‑positioning Budget: Σ_{w,i} cost[i]·pre[w,i] ≤ B; shelf‑life limits optional
2. Flow Conservation per Scenario: For each s, flows send pre‑positioned stocks from W to D via E_s respecting capacities
3. Capacity/Vehicle: Aggregated throughput per day limited by vehicles/duty (optional cumulative)
4. Priority/Minimums: Minimum coverage for critical items before others; precedence in loading if vehicle model used

### Task/Objective:

Minimize total expected cost across scenarios: pre‑positioning holding + transport − equity bonuses + stockout penalties, with a robustness term penalizing worst‑case shortages.

## 2. Problem design

### Domain
Two‑stage decision: stage‑1 pre‑position levels; stage‑2 scenario flows. Multi‑commodity time‑aggregated network per scenario.

### Variable space
- pre[w,i]≥0: pre‑position quantity at warehouse w of item i
- f_s[e,i]≥0: flow on arc e for item i under scenario s
- short_s[d,i]≥0: unmet demand in scenario s at site d for item i

### Constraints
- Budget: Σ_{w,i} cost[i]·pre[w,i] ≤ B
- For each s and item i: conservation at nodes; source supply limited by Σ_w pre[w,i]
- Arc capacity: Σ_i f_s[e,i] ≤ cap_s[e]
- Demand satisfaction: Σ_{in to d} f_s[e,i] + short_s[d,i] = dem[s,d,i]
- Priority minimums: Σ_d short_s[d,i] ≤ max(0, total_dem[s,i] − min_cov[i])

### Objective(s)
Minimize Σ_i h[i]·Σ_w pre[w,i] + Σ_s π[s]·(Σ_e transport_cost[e]·Σ_i f_s[e,i] + Σ_{d,i} p[i]·short_s[d,i]) + λ·max_s Σ_{d,i} short_s[d,i].

### Relaxation opptions
Allow limited budget overrun with heavy penalty; allow small violations of arc capacities with penalty; relax priority minimums with scenario‑weighted penalties.

## 3. Extra

### Learning Connections
- Two‑stage (here-and-now vs wait-and-see) planning
- Multi‑commodity flows with scenario‑dependent networks
- Robustness via max‑term in the objective

### Industry Relevance
- Faster response reduces human impact
- Efficient stockpile use lowers costs
- Robustness hedges against uncertain infrastructure damage

### Extensions and Variations
- Add time phases and vehicle tours (VRP coupling)
- Perishable items with spoilage and cold‑chain capacity
- Equity constraints across districts

**Advanced Challenges:**
1. Scenario generation from simulations
2. Inter‑agency resource sharing constraints
3. Stochastic programming with recourse and chance constraints

**Related Problems:**
- Facility location with capacitated flows
- Disaster relief distribution

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 2 warehouses, 6 sites, 2 items, 2 scenarios
- Intermediate: 3 warehouses, 12 sites, 4 items, 2–3 scenarios
- Advanced: 5 warehouses, 20 sites, 6 items, 5+ scenarios

**Implementation Hints:**
- Start with a pure flow recourse model per scenario given fixed pre‑positions; then add stage‑1 decisions and couple by supply constraints.
- Normalize costs/penalties for items to balance priorities; ensure units consistent (per‑unit flows vs pallets).
- Use λ to tune robustness; test sensitivity by varying scenario weights π[s] and worst‑case penalties.
