# ICU Nurse Rostering During Surges (Advanced)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-005
- **Difficulty Level**: Advanced
- **Learning Objective**: Build a surge-capacity nurse roster with skill mix and fairness
- **Related Topics**: Cumulative, GCC, Sequence/Stretch, Soft Constraints
- **Estimated Time**: 90 minutes
- **Taga**: [healthcare, ICU, rostering, surge, fairness]

---

## 1. Problem Framing

A hospital ICU must schedule 28 nurses across a 14-day horizon with day/evening/night shifts. Patient census can spike; each shift requires a skill mix (RN, CCRN). Rest rules, weekends, and night-shift rotations apply.

### Scenario: Surge-ready staffing with skill coverage

### Given Information:

**[Data/Parameters Section]**
- Nurses N = {n1..n28}; skills S ⊆ {RN, CCRN}
- Days D = {1..14}; Shifts = {D, E, N}
- Demand dem[d,sh,skill]
- Max consecutive nights: 3; min rest: 11h
- Fairness: 1–2 weekends per nurse; target nights per nurse t_night

### Constraints:

**[Constraint Categories]**
1. **Coverage**: Σ assigned nurses by skill ≥ dem
2. **Rest/Sequences**: Stretch constraints on consecutive shifts; min rest
3. **Fairness/GCC**: Distribution of weekends and nights across nurses

### Task/Objective:

Minimize deviation from fairness targets and penalties for understaffing.

## 2. Problem design

### Domain
Binary assignment per nurse-day-shift with sequence patterns.

### Variable space
- x[n,d,sh] ∈ {0,1}
- nights[n] ∈ ℤ, weekends[n] ∈ ℤ

### Constraints
- At most one shift per day per nurse
- Sequence: no D→N without rest; max 3 consecutive N
- GCC: nights and weekends distribution bounds

### Objective(s)
Minimize Σ understaff_penalty + α·Σ |nights[n]−t_night| + β·Σ weekend_deviation.

### Relaxation opptions
Permit limited understaffing with tiered penalties; optional float pool activation.

## 3. Extra

### Learning Connections
- **Cumulative/GCC**: Coverage and distribution
- **Sequence/Stretch**: Pattern limits
- **Soft Constraints**: Fairness and QoL

### Industry Relevance
- **Safety**: Adequate staffing saves lives
- **Retention**: Fair rosters reduce turnover
- **Resilience**: Prepared for surges

### Extensions and Variations
- Cross-ward float sharing
- Skill training shifts
- Demand uncertainty scenarios

**Advanced Challenges:**
1. Multi-objective lexicographic goals
2. Robust coverage across surge scenarios
3. Leave requests and seniority rules

**Related Problems:**
- OR nurse scheduling
- Airline crew rostering

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc with sequence/stretch
- **Alternative**: OR-Tools CP-SAT + automata
- **Extensions**: Robust scenario sets

**Difficulty Scaling:**
- **Beginner**: 10 nurses, 7 days
- **Intermediate**: 20 nurses, 14 days
- **Advanced**: 40 nurses, 28 days
