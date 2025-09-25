# Shift Break Scheduling with Pattern and Run‑Length Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Sequences/Regular
- **Question Number**: SEQ-068
- **Difficulty Level**: Intermediate
- **Learning Objective**: Enforce break patterns and run-length rules using regular/sequence constraints
- **Related Topics**: Regular, Sequence/Stretch, GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [rostering, breaks, patterns, regular]

---

## 1. Problem Framing

Contact center agents work 8‑hour shifts that must include rest breaks and meal breaks at compliant times. Agents cover queues with varying load; each agent’s timeline is a sequence of activity codes (Work, ShortBreak, Meal, Training, Aux). Regulations require a meal within 4–6 hours from shift start, at least two short breaks not adjacent to the meal, and no more than 120 minutes of continuous Work. Business rules discourage break clustering and prefer staggering across teams. The goal is to assign activity sequences to agents over the day meeting coverage while respecting pattern and run‑length rules.

### Scenario: Midweek roster with lunch waves

There are 90 agents in two teams across a 9‑hour operating window (one paid 30‑min meal). Coverage by 15‑minute intervals is given. Meal duration is 30 minutes; short breaks are 15 minutes; Training/Aux sessions are scheduled windows that should not overlap breaks. Meal waves should be staggered to preserve coverage.

### Given Information:

**Data/Parameters Section**
- Time slots H in 15‑minute increments; coverage cov[h]
- Agents A with shift windows [start[a], end[a]]; team team[a]
- Allowed activities Σ={W,S,M,T,X}; durations: S=1 slot, M=2 slots; W and T/X variable
- Pattern rules: meal within [4h,6h] from start; at least two S not adjacent to M; max run of W ≤ 8 slots
- Team staggering: per slot, meals per team ≤ capMeal[team,h]

### Constraints:

**Constraint Categories**
1. Regular/Pattern: per agent sequence over Σ must satisfy a DFA encoding meal timing, short-break count/placement, and max W-runs
2. Coverage/GCC: number of agents in W at slot h ≥ cov[h]
3. Staggering: for each team and slot h, meals scheduled ≤ capMeal[team,h]
4. NoOverlap: Training/Aux sessions preassigned cannot overlap breaks/meal

### Task/Objective:

Minimize deviation from coverage (under/over), then minimize break clustering and late meals; secondary balance break times across agents.

## 2. Problem design

### Domain
Per-agent sequences of length |H_a| over an alphabet of activities, combined with global slot‑wise counts for coverage and staggering.

### Variable space
- act[a,h] ∈ Σ for each agent a and slot h
- bin indicators for W,S,M,T,X at (a,h) for counting
- meal_pos[a] slot index of meal start; short_count[a]

### Constraints
- Regular constraint on act[a,·] using a DFA capturing: (i) meal window [4h,6h]; (ii) two S not adjacent to M; (iii) max W run length
- Coverage: Σ_a 1[act[a,h]=W] ≥ cov[h]
- Staggering: Σ_{a:team[a]=t} 1[act[a,h]∈{M}] ≤ capMeal[t,h]
- Preassigned T/X slots fixed; forbid S/M on those slots

### Objective(s)
Lexicographic: (1) minimize Σ_h under[h] + over[h]; (2) minimize Σ_a lateness of meal beyond ideal; (3) minimize clustering measured by consecutive M counts per team.

### Relaxation opptions
Allow slight violations of W run-length with heavy penalties; allow one agent per team to take meal outside window with penalty; permit +1 short break for fatigue mitigation.

## 3. Extra

### Learning Connections
- Regular automata capture complex per‑agent patterns
- Sequence/stretch control run lengths
- Global counts connect sequences to coverage

### Industry Relevance
- Compliance with labor regulations
- Sustained service quality via staggered breaks
- Workforce well‑being

### Extensions and Variations
- Two meals in longer shifts
- Skill‑based coverage (multi‑queue)
- Split shifts and on‑call windows

**Advanced Challenges:**
1. DFA with time‑since‑last‑break counters
2. Robust coverage with absence scenarios
3. Preference‑aware break timing (soft)

**Related Problems:**
- Nurse breaks scheduling
- Crew meal windows in transport

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 20 agents, single team, simple coverage
- Intermediate: 90 agents, two teams, staggered meals
- Advanced: 200 agents, multi‑queue coverage and preferences

**Implementation Hints:**
- Design the DFA states to track (hours since start, W run length, S count, adjacency to meal); generate transitions programmatically.
- Use bin indicators from act[a,h] to build coverage/staggering cumulatives efficiently.
- Seed meal waves by capping meals per slot, then let the regular constraint arrange S/M order around W blocks.
