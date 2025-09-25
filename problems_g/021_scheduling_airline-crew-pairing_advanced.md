# Airline Crew Pairing with Duty and Connection Constraints (Advanced)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-021
- **Difficulty Level**: Advanced
- **Learning Objective**: Model crew pairing with duty time, rests, and connection legality
- **Related Topics**: NoOverlap, Precedence, Cumulative, Regular/Grammar, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [airline, crew, pairing, scheduling]

---

## 1. Problem Framing

An airline must build legal pairings for 48 pilots and 80 flight attendants to cover 120 flight legs over 3 days. Legalities include maximum duty time, minimum rest, airport curfews, and connection times.

### Scenario: Build cost-efficient pairings covering all flight legs

### Given Information:

**[Data/Parameters Section]**
- Flight legs L with origin, destination, dep/arr times, required crew counts
- Connection feasibility matrix feas[i,j] and minimum connect times
- Duty time max per day Dmax; min rest Rmin; curfew windows per airport
- Crew base B (home airport) for start/end

### Constraints:

**[Constraint Categories]**
1. **Coverage**: Every leg’s required positions assigned to crew
2. **NoOverlap/Precedence**: Crew cannot operate overlapping legs; connections obey feas and turn times
3. **Regular/Grammar**: Pairing pattern legality (duty blocks followed by rest; base start/end)

### Task/Objective:

Minimize total pairing cost (time away from base, overnights) and soft violations; output pairings per crew.

## 2. Problem design

### Domain
Sequence of legs per crew with legal pattern automaton.

### Variable space
- x[c,l] ∈ {0,1}: crew c operates leg l
- order[c,k] indexes legs in pairing; interval variables for legs
- duty[c,d] intervals; rest[c,d] intervals

### Constraints
- Coverage: Σ_c x[c,l] = required_positions[l]
- NoOverlap on crew time; precedence for ordered legs
- Duty accumulation per day ≤ Dmax; rest between duties ≥ Rmin
- Start/end at base; curfews respected

### Objective(s)
Minimize Σ pairing_cost[c] + α·overnights + β·soft_legalities.

### Relaxation opptions
Allow ferry/ deadhead legs with cost; allow limited out-of-base starts.

## 3. Extra

### Learning Connections
- **NoOverlap/Precedence** sequencing
- **Regular** for legal duty/rest patterns
- **Cumulative** for daily duty accumulation

### Industry Relevance
- **Cost**: Lower hotel/positioning cost
- **Compliance**: Regulatory legality
- **Reliability**: Robust connections

### Extensions and Variations
- Reserve crew integration
- Seniority bidding
- Disruption recovery (IROPS)

**Advanced Challenges:**
1. Multi-fleet qualifications
2. Pairing and rostering integration
3. Stochastic delays

**Related Problems:**
- Train crew scheduling
- Nurse rostering

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: CP-SAT intervals + automata
- **Alternative**: MiniZinc with regular/sequence
- **Extensions**: Slack variables for soft legalities

**Difficulty Scaling:**
- **Beginner**: 40 legs, 20 crew
- **Intermediate**: 80 legs, 50 crew
- **Advanced**: 120 legs, 128 crew
