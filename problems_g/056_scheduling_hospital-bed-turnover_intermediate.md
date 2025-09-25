# Hospital Ward Bed Turnover with Cleaning and Admissions (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-056
- **Difficulty Level**: Intermediate
- **Learning Objective**: Coordinate discharges, cleaning crews, and admissions to minimize wait and overtime
- **Related Topics**: NoOverlap, Precedence, Cumulative, GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [healthcare, beds, cleaning, admissions]

---

## 1. Problem Framing

Hospital wards face morning discharge peaks and afternoon admission surges. Each bed requires a cleaning cycle between discharge and next admission; isolation rooms need longer turnover and specially trained staff. Admissions have target start windows driven by ED boarding and elective surgery arrivals. The goal is to sequence discharges, cleaning tasks, and admissions across beds and crews to minimize admission wait, overtime, and isolation violations.

### Scenario: Realistic ward with isolation and pod limits

A 64-bed ward has 6 cleaning crews, of which 2 are isolation-trained. Expected discharges with time windows are known; 48 admissions arrive over the day with target windows. Cleaning durations vary by room type. Beds are grouped in pods with noise restrictions limiting simultaneous cleaning. Staff shifts run 07:00–19:00 with break constraints.
A 64-bed ward has 6 cleaning crews, of which 2 are isolation-trained. Expected discharges with time windows are known; 48 admissions arrive over the day with target windows. Cleaning durations vary by room type. Beds are grouped in pods with noise restrictions limiting simultaneous cleaning. Staff shifts run 07:00–19:00 with break constraints.

### Given Information:

**Data/Parameters Section**
- Beds B (subset Iso ⊆ B isolation rooms), pods P with pod(b)
- Discharges D with windows [a_d, b_d]
- Admissions A with target windows [a_a, b_a] and isolation flag
- Cleaning crews C (subset C_iso ⊆ C isolation-trained)
- Durations dur_clean[b], extra for isolation; pod capacity capP per time slice

### Constraints:

**Constraint Categories**
1. NoOverlap on each bed: discharge interval, then cleaning, then admission; cleaning precedes admission (precedence).
2. Crew disjunctive timelines; isolation clean assigned only to C_iso; pod cumulative Σ cleaning ≤ capP.
3. Admission within target windows with soft slack; staff shift bounds and breaks.

### Task/Objective:

Minimize weighted admission wait and overtime; secondary minimize isolation violations and late discharges.

## 2. Problem design
This section helps to formulate the problem in math terms

### Domain
Interval scheduling on resources: beds and cleaning crews; time-indexed pod cumulatives.

### Variable space
- Intervals: disc[d], clean[b], admit[a]
- Assignment: crew[c, b] ∈ {0,1}
- Slack variables wait[a] ≥ 0, overtime ≥ 0

### Constraints
- For each bed b: end(disc[b]) ≤ start(clean[b]) ≤ end(admit_of_b)
- NoOverlap({clean assigned to crew c}) ∀c; if b ∈ Iso then crew must be in C_iso
- Pod cumulative: Σ_{b:pod(b)=p} active(clean[b], t) ≤ capP[p]
- Admissions: start(admit[a]) within [a_a, b_a] plus wait[a]
- Shifts: end(clean) ≤ 19:00 + overtime

### Objective(s)
Lexicographic: minimize Σ w[a]·wait[a]; then minimize overtime and isolation violations.

### Relaxation opptions
Permit limited cross-training overrides with penalty; allow cleaning split into two sub-intervals with setup cost; allow small pod over-capacity with heavy penalty.

## 3. Extra

### Learning Connections

This problem integrates:
- NoOverlap/Precedence on bed turnover sequencing
- Cumulative pod resource and crew timelines
- Soft constraints for admission windows

### Industry Relevance

This problem is important because:
- Reduce ED boarding by faster bed availability
- Improve infection control with proper isolation cleaning
- Control overtime and staff utilization

### Extensions and Variations

- Add linen logistics coupling
- Multi-ward cross-coverage
- Stochastic discharge times with robust buffers

**Advanced Challenges:**
1. Real-time re-optimization with live discharges
2. Prioritized surgical admissions with fixed OR out-times
3. Integrate nurse staffing and bed turnover jointly

**Related Problems:**
- Nurse rostering; OR scheduling
- Interval scheduling with shared resources

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 32 beds, 3 crews, no isolation
- Intermediate: 64 beds, 6 crews, isolation rooms
- Advanced: 96 beds, 10 crews, multiple pods and shifts

**Implementation Hints:**
- Create bed and crew intervals first; add pod cumulatives and isolation constraints; then admissions.
- Use lexicographic objectives: wait first, then overtime; seed feasible solutions by assigning isolation-trained crews to Iso rooms upfront.
