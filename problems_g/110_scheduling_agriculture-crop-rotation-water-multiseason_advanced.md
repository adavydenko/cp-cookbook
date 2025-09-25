# Multi‑Season Crop Rotation with Water Constraints and Profit Goals (Advanced)

## Question Metadata
- **Problem Category**: Scheduling & Resource Leveling
- **Question Number**: SCH-110
- **Difficulty Level**: Advanced
- **Learning Objective**: Plan crop choices across seasons with rotation rules, water limits, and multi‑objective profit/sustainability
- **Related Topics**: Cumulative, Regular/Sequence, Table/Element, Soft Constraints, Multi‑Objective Optimization
- **Estimated Time**: 90 minutes
- **Taga**: [agriculture, crop-rotation, irrigation, water, scheduling]

---

## 1. Problem Framing

Water scarcity and climate variability increasingly shape farm planning decisions. Rotation rules protect yields and soil health, while irrigation quotas limit seasonal water usage. In 2024–2025, many regions operate under seasonal allocation caps and drought triggers; growers must choose crop sequences that meet market demand, preserve soil, and respect water budgets. The planning challenge is to assign one crop per field per season, decide irrigation levels, and satisfy agronomic rotation constraints, balancing profit against water use and sustainability.

### Scenario: Four-season horizon under irrigation caps

You manage 6 fields over T = 4 seasons. Candidate crops are Wheat (W), Corn (C), Soy (S), and Fallow (F). Each field must have exactly one crop per season. Some crop transitions are discouraged or forbidden (e.g., Corn after Corn due to pest pressure; at least one legume like Soy within the horizon). Yields depend on crop and irrigation applied that season, with diminishing returns. Seasonal water allocations are capped at the farm level.

### Given Information:

**Data/Parameters Section**
- Fields Flds = {F1..F6} with areas (ha): {12, 10, 8, 8, 6, 6}
- Seasons t = 1..4; Crops C = {W, C, S, F}
- Prices p (USD/ton): W=220, C=200, S=240; F has no revenue
- Base yields at zero irrigation y0 (t/ha): W=3.0, C=4.0, S=2.8
- Marginal yield gain per 100 m³ water g (t/ha): W=0.20, C=0.25, S=0.18 up to caps capW (100 m³/ha): W=10, C=12, S=9
- Variable costs per ha (USD): W=300, C=340, S=280; F=40 (maintenance)
- Water cost wc (USD per 100 m³): 5
- Seasonal water budgets (100 m³): B = {1200, 900, 700, 900}
- Rotation rules: (1) No Corn after Corn; (2) At least one Soy over 4 seasons per field; (3) At least one Fallow or Soy over 4 seasons per field; (4) No more than two Wheat in a row
- Minimum crop share per season farm‑wide: Soy ≥ 10% of total area; Fallow ≥ 5%

### Constraints:

**Constraint Categories**
1. Assignment/NoOverlap: each field-season picks exactly one crop
2. Rotation/Regular: per field, the 4‑symbol string over {W,C,S,F} must avoid CC, avoid WWW, and include ≥1 S and ≥1 of {F,S}
3. Water cumulative: Σ_{fields} area[field]·w[field,t] ≤ B[t], with 0 ≤ w[field,t] ≤ capW[crop[field,t]]
4. Yield function: yield[field,t] = y0[c] + g[c]·min(w[field,t], capW[c]) (piecewise linear saturating)
5. Profit per field-season: profit = area·(p[c]·yield − cost[c]) − area·wc·w
6. Farm‑wide minimum shares per season via atLeast constraints on crop counts weighted by area

### Task/Objective:

Maximize total profit over 4 seasons subject to rotation and water limits, with soft penalties for violating minimum Soy/Fallow shares when infeasible; optionally add a second objective to minimize total water use or maximize diversity.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Multi‑period assignment with cumulative resources and sequence constraints; yields are piecewise linear in water up to caps; objectives can be single or lexicographic.

### Variable space
- crop[f,t] ∈ {W,C,S,F}
- w[f,t] ≥ 0 irrigation (100 m³/ha), bounded by crop‑specific caps
- yld[f,t] ≥ 0 realized yield (t/ha)
- sel[f,t,c] ∈ {0,1} selection indicators; link to crop
- u_ShareViol[t] ≥ 0, u_FallowViol[t] ≥ 0 soft share slack

### Constraints
- Exactly‑one: Σ_c sel[f,t,c] = 1 and Element to map crop to parameters (y0,g,capW,p,cost)
- Rotation Regular: use a DFA over {W,C,S,F} that forbids CC and WWW and requires at least one S and one of {F,S}; enforce with Regular or Table over 4‑length strings per field
- Cumulative water: Σ_f area[f]·w[f,t] ≤ B[t]
- Link yields: yld[f,t] = y0[c] + g[c]·min(w[f,t], capW[c]) using piecewise segments; cap by introducing s[f,t] ≤ capW[c]
- Shares: Σ_f area[f]·sel[f,t,S] ≥ 0.10·Σ_f area[f] − u_ShareViol[t]; Σ_f area[f]·sel[f,t,F] ≥ 0.05·Σ_f area[f] − u_FallowViol[t]

### Objective(s)
Maximize Σ_{f,t} area[f]·(p[c]·yld[f,t] − cost[c]) − wc·area[f]·w[f,t] − M·(u_ShareViol[t]+u_FallowViol[t]). Optionally lexicographic with (1) maximize profit, (2) minimize water Σ area·w, (3) maximize diversity (e.g., entropy proxy via penalties).

### Relaxation opptions
- Allow modest share violations with penalties (soft atLeast)
- Temporarily relax the no‑Corn‑after‑Corn rule with heavy penalties to diagnose infeasibility
- Convert yield to linear cap at capW and treat diminishing returns in extensions

## 3. Extra

### Learning Connections
This problem integrates:
- **Cumulative**: seasonal water budget as a renewable resource
- **Regular/Sequence**: crop rotation grammar over seasons
- **Element/Table**: parameter lookup by crop choice

### Industry Relevance
Farm planning under water stress requires rotation discipline and careful irrigation budgeting. The model mirrors operational decisions used by growers and cooperatives to align profitability with sustainability policies.
- **Water stewardship**: comply with allocations while preserving yields
- **Soil health**: enforce rotations and legume inclusion
- **Market alignment**: meet minimum crop commitments

### Extensions and Variations
- Stochastic rainfall scenarios with state‑dependent water needs
- Field‑specific soil classes altering y0 and g; salinity constraints
- Labor and machinery calendars as additional cumulative resources

**Advanced Challenges:**
1. Multi‑year carryover of soil nitrogen state linking Soy to Wheat yields
2. Endogenous water price tiers (increasing block tariffs) via piecewise costs
3. Crop failure risk with chance constraints on minimum production

**Related Problems:**
- Nurse rostering with cumulative resources
- Energy resource leveling and reservoir management
- Production planning with setup/transition constraints

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: fixed yields, no rotation; choose crops under water caps
- Intermediate: add rotation DFA and farm‑wide shares
- Advanced: piecewise yields, soft shares, and multi‑objective treatment

**Implementation Hints:**
- Encode rotation with a small DFA and a Regular constraint over 4 steps per field; precompute allowed 4‑tuples as a Table if Regular is unavailable.
- Use selection binaries sel[f,t,c] and an Element to pick parameters by crop; ensure tight linking so w and yld respect the chosen crop’s caps.
- For piecewise yields, model min(w, capW[c]) with an auxiliary s≤cap and s≤w, then yld = y0 + g·s.
- Calibrate penalty M to strongly discourage share violations without overwhelming profit trade‑offs.

---


