# Energy-Aware Job Shop Scheduling (Advanced)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-004
- **Difficulty Level**: Advanced
- **Learning Objective**: Integrate job shop precedence with time-of-use energy pricing
- **Related Topics**: NoOverlap, Precedence, Cumulative, Piecewise Linear Costs
- **Estimated Time**: 90 minutes
- **Taga**: [jobshop, energy, pricing, manufacturing]

---

## 1. Problem Framing

A factory schedules 10 jobs over 5 machines. Each job is a sequence of operations with known durations. Electricity prices vary hourly with peak surcharges.

### Scenario: Precedence-constrained operations with energy costs

### Given Information:

**[Data/Parameters Section]**
- Jobs J = {1..10}; operations O_j with machine m and duration p
- Machines M = {1..5}
- Price per hour price[h]; demand charges during peak H_peak
- Max power draw Pmax; each machine has draw pow[m]

### Constraints:

**[Constraint Categories]**
1. **Precedence**: Order of operations within each job
2. **NoOverlap**: Machine capacity = 1 concurrent operation
3. **Cumulative**: Σ pow[m] of running ops ≤ Pmax at any time

### Task/Objective:

Minimize makespan and energy cost (lexicographic or weighted).

## 2. Problem design

### Domain
Interval variables for operations; sequencing per machine.

### Variable space
- I[j,k] intervals with length p[j,k] on machine m[j,k]
- start[j,k], end[j,k]
- u[h] ∈ ℤ≥0: power consumption per hour

### Constraints
- NoOverlap({I on m}) for each machine
- Precedence end[j,k] ≤ start[j,k+1]
- Cumulative over time: u[h] = Σ pow[m]·active(m,h) ≤ Pmax

### Objective(s)
Minimize α·makespan + β·Σ_h price[h]·u[h] + γ·peak_indicator(H_peak).

### Relaxation opptions
Allow small Pmax overruns with penalty; allow overtime slot.

## 3. Extra

### Learning Connections
- **NoOverlap/Precedence**: Core job shop modeling
- **Cumulative**: Power draw limits
- **Piecewise Costs**: Time-of-use tariffs

### Industry Relevance
- **Cost Reduction**: Energy savings 5–15%
- **Sustainability**: Lower peak demand
- **Throughput**: Efficient machine use

### Extensions and Variations
- Alternative energy sources with storage
- Sequence-dependent setups
- Machine breakdown scenarios

**Advanced Challenges:**
1. Demand charge tiers (stepwise)
2. Multi-objective robustness to price uncertainty
3. Hybrid flow shop variant

**Related Problems:**
- Flow shop scheduling
- Resource leveling

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools CP-SAT intervals, piecewise costs
- **Alternative**: MiniZinc with cumulative and piecewise
- **Extensions**: Robust optimization via scenarios

**Difficulty Scaling:**
- **Beginner**: 4 jobs, 3 machines
- **Intermediate**: 10 jobs, 5 machines
- **Advanced**: 20 jobs, 8 machines
