# Production Line Sequencing with Changeovers and Energy Peaks (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-061
- **Difficulty Level**: Intermediate
- **Learning Objective**: Sequence batches on a single line with family changeovers and time-of-use energy costs
- **Related Topics**: NoOverlap, Sequence/Stretch, Piecewise Costs, Cumulative, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [manufacturing, changeover, energy, sequencing]

---

## 1. Problem Framing

A plant operates a shared filling/packing line that produces multiple SKUs grouped into families. Switching between families incurs sequence-dependent changeovers; within a family, changeovers are negligible. Electricity prices vary by hour with critical peaks that should be avoided. Customer orders have due windows and minimum lot sizes; some SKUs must be produced consecutively to maintain quality. The goal is to choose a daily sequence of batches that meets demand while minimizing changeover and energy costs and avoiding peak periods.

### Scenario: Daily plan with critical peak hours

The line runs 06:00–22:00 with a planned break at 13:00. There are 15 orders across 6 SKUs, grouped into 3 families. Sequence-dependent changeovers between families range 15–45 minutes; within-family changeovers are 0–5 minutes. Critical peak energy window: 17:00–19:00. Each batch has a fixed duration plus small setup/clean times. Due windows cluster late afternoon.

### Given Information:

**Data/Parameters Section**
- Orders O with SKU k[o], family fam[k], processing time p[o], due window [a[o], b[o]], lot size q[o]
- Changeover matrix CO[f1,f2] (minutes); within-family ≈ 0
- Energy price per hour price[h]; critical peak hours H_peak
- Line availability windows and a planned break interval B

### Constraints:

**Constraint Categories**
1. NoOverlap: batches placed as non-overlapping intervals on the single line
2. Sequence/Changeover: between consecutive batches o→o' add transition CO[fam[k[o]], fam[k[o']]]
3. Break: no processing during break interval B
4. Due Windows: end(o) ≤ b[o] with soft tardiness; starts after a[o] if required
5. Peak Avoidance: limit processing inside H_peak via soft penalties or cap cumulative power

### Task/Objective:

Minimize weighted sum of changeover time, energy cost during processing, and tardiness penalties; secondary objective smooths family switches.

## 2. Problem design

### Domain
Intervals for batches and transition times; hour-indexed energy cost accumulation.

### Variable space
- I[o] intervals with start s[o], end e[o]
- Binary precedences y[o,o'] for immediate succession
- Power activity act[h] indicating processing during hour h
- Tardiness tard[o] ≥ 0

### Constraints
- NoOverlap({I[o] plus transition times})
- Exactly one predecessor/successor per batch in a single sequence
- e[o] ≤ b[o] + tard[o]
- act[h] derived from union of batch intervals; optional cap during H_peak

### Objective(s)
Minimize Σ_{o,o'} y[o,o']·CO[fam[k[o]],fam[k[o']]] + Σ_h price[h]·act[h] + α·Σ_o tard[o].

### Relaxation opptions
Allow limited processing in peak hours with penalties; allow small due-window relaxations; permit within-family preemptions if quality allows.

## 3. Extra

### Learning Connections
- NoOverlap with transition times for changeovers
- Piecewise/time-of-use energy modeling
- Sequencing on a single machine with due windows

### Industry Relevance
- Reduces costly changeovers and peak energy exposure
- Meets delivery windows
- Simplifies operations via family grouping

### Extensions and Variations
- Sequence-dependent sanitation after allergen families
- Multiple breaks and maintenance windows
- Parallel identical lines with load balancing

**Advanced Challenges:**
1. Stochastic order durations with buffers
2. Setup carryover across days
3. Energy demand charges (peak maximum term)

**Related Problems:**
- Single-machine sequencing with setups
- Lot sizing with sequence dependence

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 8 orders, 2 families, 10:00–18:00 horizon
- Intermediate: 15 orders, 3 families, 06:00–22:00
- Advanced: 30 orders, 4 families, multiple breaks and peaks

**Implementation Hints:**
- Build transition times via a transition matrix; model with NoOverlap and sequence variables or a circuit constraint with setup times.
- Aggregate energy cost by intersecting batch intervals with hourly buckets; approximate activity per hour for tractability.
- Optimize lexicographically: feasibility and due dates first, then changeovers, then energy cost.
