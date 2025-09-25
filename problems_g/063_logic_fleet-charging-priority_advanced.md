# Fleet Charging Priority with Time-of-Use and Depot Constraints (Advanced)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-063
- **Difficulty Level**: Advanced
- **Learning Objective**: Choose charging schedules and priorities for an EV fleet under TOU pricing and depot limits
- **Related Topics**: Reified Constraints, Cumulative, Table/Element, Soft Constraints, Lexicographic Optimization
- **Estimated Time**: 90 minutes
- **Taga**: [EV, charging, depot, priority]

---

## 1. Problem Framing

A delivery fleet returns to depots each evening with varying states of charge (SoC) and morning dispatch times. Chargers are limited and power‑constrained; TOU prices penalize peaks. Some vehicles have priority deliveries requiring higher minimum SoC by dispatch. Battery health guidelines discourage high C‑rates near full SoC. The decision is which vehicles to charge, when, and at what power (discrete levels), to ensure dispatch SoC targets while minimizing energy cost and violations of power limits and health guidelines.

### Scenario: Evening to morning charging with priorities

Two depots with 20 and 30 chargers respectively handle 120 vehicles. Dispatch windows start at 05:00–08:00. TOU prices are high 17:00–21:00, low 00:00–04:00. Each charger supports 7/11/22 kW modes. Depot transformers cap total power. Priority routes (fresh food) need ≥80% SoC; others ≥60%.

### Given Information:

**Data/Parameters Section**
- Vehicles V with soc0[v], capacity kWh[v], dispatch time t_out[v], target SoC soc_min[v]
- Chargers per depot d: count chg[d], power modes P={7,11,22} kW
- Depot transformer limits capPower[d,h], charger count limits per hour
- TOU price price[h]; health guideline penalty near SoC>90% at high power

### Constraints:

**Constraint Categories**
1. Charger Count: at hour h, number of active charges at depot d ≤ chg[d]
2. Power Cumulative: Σ power[v,h] ≤ capPower[d,h]
3. SoC Dynamics: soc[v,h+1] = soc[v,h] + η·power[v,h]·Δt/kWh[v]; soc[v,t_out[v]] ≥ soc_min[v]
4. Health Guideline (Reified): if soc[v,h]>90% and power[v,h]≥11 then apply penalty/forbid

### Task/Objective:

Minimize total energy cost plus penalties for health guideline breaches and unmet SoC targets, with lexicographic priority on meeting dispatch SoC.

## 2. Problem design

### Domain
Discrete time hours h∈{17..08}; per‑vehicle charging power as discrete choices; depot‑level cumulative power caps.

### Variable space
- z[v,h,p]∈{0,1} select power mode p for v at hour h; power[v,h]=Σ_p p·z[v,h,p]
- active[v,h]∈{0,1} whether charging; soc[v,h] continuous
- viol_health[v,h]∈{0,1}; shortfall[v]≥0

### Constraints
- Σ_p z[v,h,p] = active[v,h]; Σ_{v} active[v,h] ≤ chg[depot(v)]
- Σ_{v} power[v,h] ≤ capPower[depot(v),h]
- SoC recurrence; soc[v, t_out[v]] + shortfall[v] ≥ soc_min[v]
- viol_health[v,h] reifies soc[v,h]>0.9 and power[v,h]≥11

### Objective(s)
Lexicographic: (1) minimize Σ shortfall[v]; (2) minimize Σ_h price[h]·Σ_v power[v,h] + α·Σ viol_health[v,h].

### Relaxation opptions
Allow limited power cap exceedance with heavy penalty; allow at most ε fraction of vehicles to miss targets with escalating penalties.

## 3. Extra

### Learning Connections
- Reified soft constraints for battery health
- Cumulative resource modeling at depots
- Lexicographic optimization for priorities

### Industry Relevance
- Meets dispatch readiness while limiting energy spend
- Prolongs battery life via health constraints
- Works with existing depot power limits

### Extensions and Variations
- Add PV/onsite storage with arbitrage
- Variable charger efficiency and cable derating by temperature
- Vehicle‑to‑grid exports under demand response

**Advanced Challenges:**
1. Uncertain arrivals and SOC with robust buffers
2. Mixed depot slow/fast charger topology
3. Multi‑objective fairness across depots

**Related Problems:**
- Job shop with cumulatives (analogy)
- Economic dispatch with discrete units

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 40 vehicles, 1 depot, uniform chargers
- Intermediate: 120 vehicles, 2 depots, 3 power modes
- Advanced: 300 vehicles, 3 depots, variable modes, V2G

**Implementation Hints:**
- Start with SoC target feasibility under caps (greedy fill low TOU hours), then add health penalties.
- Use depot‑hour cumulatives for both charger counts and power; reify high‑SoC/high‑power penalties.
- Lexicographically prioritize meeting targets before cost; warm‑start by assigning priority routes first.
