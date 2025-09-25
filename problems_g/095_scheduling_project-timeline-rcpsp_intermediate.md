# Project Timeline Optimization (RCPSP) with Resource Calendars (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-095
- **Difficulty Level**: Intermediate
- **Learning Objective**: Optimize a precedence-constrained project with renewable resources and calendars
- **Related Topics**: Precedence, NoOverlap, Cumulative, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [project, rcpsp, timeline, resources]

---

## 1. Problem Framing

A product launch project consists of activities with durations, precedence relations, and resource demands (designers, engineers, test rigs). Resources are renewable with limited daily availability and off‑days. Some tasks can be crashed (shortened) at extra cost. The goal is to find a start time for each activity to minimize makespan and cost while respecting resource calendars, precedence, and optional milestones.

### Scenario: 60‑day plan with crashing options

There are 45 activities across design, build, test, and marketing. Resources include 6 designers (Mon–Fri), 10 engineers (Mon–Sat), and 2 test rigs (24/7). Critical reviews on day 20 and 40 must be preceded by specific activities. Some tasks offer 10–30% crashing at linear cost.

### Given Information:

**Data/Parameters Section**
- Activities A with duration dur[a], predecessors Pred[a]
- Resource set R with availability cap[r,day] and calendars (working days)
- Demands dem[a,r]; optional crash[a] with cost per time unit saved
- Milestones M with precedence on subsets and latest dates L[m]

### Constraints:

**Constraint Categories**
1. Precedence: start[b] ≥ end[a] for all a∈Pred[b]
2. Cumulative: for each day d, Σ_{a active on d} dem[a,r] ≤ cap[r,d]
3. Calendars: activities occur only on resource working days; non‑working periods extend durations
4. Milestones (soft): milestone finish ≤ L[m] with slack

### Task/Objective:

Minimize α·makespan + β·crash_cost + γ·Σ milestone_slack subject to feasibility.

## 2. Problem design

### Domain
Time‑indexed or interval scheduling with renewable resources and calendars; optional duration compression.

### Variable space
- Interval I[a] with start[a], end[a]
- Binary crash mode z[a,k] with adjusted duration dur'[a]
- Resource usage profiles per day

### Constraints
- Precedence on intervals
- Cumulative per resource per day; map intervals to day buckets
- Crash: dur'[a] = dur[a] − Σ_k z[a,k]·Δ[a,k]; crash_cost = Σ_k z[a,k]·cost[a,k]
- Milestones: end of milestone set ≤ L[m] + slack[m]

### Objective(s)
Minimize α·makespan + β·crash_cost + γ·Σ slack[m].

### Relaxation opptions
Allow small cumulative overruns with heavy penalties; allow milestone shifts with graded costs; allow resource borrowing between teams with cost.

## 3. Extra

### Learning Connections
- RCPSP modeling using cumulatives
- Calendars and non‑working days
- Multi‑objective trade‑offs between time and cost

### Industry Relevance
- Realistic project planning under resource limits
- What‑if analysis with crashing
- Milestone‑driven delivery

### Extensions and Variations
- Multiple modes per activity (multi‑mode RCPSP)
- Stochastic durations with buffers
- Skill substitution and learning curves

**Advanced Challenges:**
1. Robust plan under uncertainty
2. Portfolio‑level resource sharing
3. Rolling‑wave re‑planning

**Related Problems:**
- Job shop with calendars
- Multi‑project scheduling

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 15 activities, 2 resources, no calendars
- Intermediate: 45 activities, 3 resources, calendars, crashing
- Advanced: 120 activities, multi‑mode, milestones

**Implementation Hints:**
- Discretize to daily buckets and use cumulatives; or use interval variables with step functions for resources.
- Encode crashing as optional duration reductions with linear costs; prune dominated crash combinations.
- Use lexicographic solve: first minimize makespan, then cost; or weighted objective with sensitivity checks.
