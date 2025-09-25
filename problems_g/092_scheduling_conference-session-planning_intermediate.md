# Conference Session Planning with Tracks, Rooms, and Speaker Conflicts (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-092
- **Difficulty Level**: Intermediate
- **Learning Objective**: Schedule conference talks across tracks and rooms with speaker, audience, and equipment constraints
- **Related Topics**: NoOverlap, Cumulative, Table, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [conference, sessions, scheduling, rooms]

---

## 1. Problem Framing

A conference runs multiple tracks in parallel across rooms and time slots. Talks have durations, preferred tracks, speaker availability, and equipment needs. Rooms have capacities and equipment; some talks require specific layouts or streaming. Avoid overlap for talks by the same speaker; spread similar topics; minimize attendee conflicts for highly related talks. The goal is to assign talks to room–slot pairs maximizing preferences and minimizing conflicts while respecting capacities and logistics.

### Scenario: Two-day event with parallel tracks

There are 6 tracks, 12 rooms, and 8 slots per day. 140 talks each 30–60 minutes with speaker availability windows. Keynotes must be in the largest room at specific slots. Equipment requests include AV/streaming and whiteboards. Avoid scheduling highly related talks simultaneously.

### Given Information:

**Data/Parameters Section**
- Talks T with duration dur[t], preferred track trk[t], availability window [ear[t], late[t]], speaker spk[t], equipment req eq[t], popularity pop[t]
- Rooms R with capacity cap[r], equipment eqr[r]
- Slots H per day; keynotes K with fixed slots
- Similarity sim[t,u]∈[0,1] (higher means similar audience)

### Constraints:

**Constraint Categories**
1. Room–Slot NoOverlap: at most one talk per room–slot; a talk occupies consecutive slots matching dur
2. Speaker Conflicts: each speaker appears in at most one talk at any overlapping time; respect speaker availability windows
3. Equipment/Capacity: eq[t] ⊆ eqr[r]; cap[r] ≥ expected attendance (approx. from pop)
4. Keynotes: scheduled in designated room–slots

### Task/Objective:

Maximize weighted sum of preferences (track fit, room fit) and minimize audience conflict cost Σ sim[t,u] for talks scheduled concurrently; secondary minimize unassigned talks.

## 2. Problem design

### Domain
Assignment of talk intervals to room–slot positions with resource and preference constraints.

### Variable space
- x[t,r,h]∈{0,1}: talk t starts at slot h in room r
- y[t]∈{0,1}: talk scheduled; start[t]

### Constraints
- Σ_{r,h} x[t,r,h] = y[t]
- NoOverlap per room across occupied slots of talks
- Speaker availability and non-overlap: enforce via NoOverlap across talks sharing spk
- Equipment/capacity tables bind feasible x
- Keynote placement fixed

### Objective(s)
Minimize Σ concurrent_conflicts + α·unassigned + β·track_mismatch − γ·room_fit.

### Relaxation opptions
Allow small capacity overruns with penalties; allow shifting keynote adjunct sessions; allow soft availability flexibility.

## 3. Extra

### Learning Connections
- NoOverlap with multi-slot intervals
- Soft conflicts via similarity penalties
- Equipment/capacity feasibility tables

### Industry Relevance
- Better attendee experience and logistics
- Increased session attendance
- Efficient room utilization

### Extensions and Variations
- Session chairs and volunteer rosters
- Multi-day speaker travel times
- Poster sessions with different layout

**Advanced Challenges:**
1. Live-stream bandwidth constraints as cumulatives
2. Cross-track theme blocks with adjacency
3. Robust schedules under cancellations

**Related Problems:**
- Exam timetabling
- Meeting room allocation

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 60 talks, 6 rooms, 1 day
- Intermediate: 140 talks, 12 rooms, 2 days
- Advanced: 300 talks, 20 rooms, streaming constraints

**Implementation Hints:**
- Pre-filter (talk, room) by equipment/capacity; use start slot + duration to expand occupied slots.
- Build speaker NoOverlap by grouping talks per speaker and enforcing disjunctions on time.
- Penalize concurrent similar talks using pairwise terms on overlapping intervals; approximate with slot-level conflicts.
