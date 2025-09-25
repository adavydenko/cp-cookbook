# Meeting Room Allocation with Equipment and Priority (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-091
- **Difficulty Level**: Intermediate
- **Learning Objective**: Allocate meetings to rooms and times with equipment, priority, and fairness
- **Related Topics**: NoOverlap, Cumulative, Table, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [meetings, rooms, scheduling, equipment]

---

## 1. Problem Framing

A company must assign meetings to rooms across a week. Meetings request time slots, durations, capacities, and equipment (VC, whiteboard). Rooms have capacities, equipment, and location. Conflicts arise when overlapping meetings seek the same room or when preferred slots collide. Some meetings are high priority and should be guaranteed; others can be flexibly shifted within a window. The objective is to assign rooms and times meeting constraints while minimizing moves and overtime and maximizing satisfaction of preferences.

### Scenario: Weekly calendar with flexible windows

There are 120 meetings over 5 days, each requesting a 30–120 minute slot and an acceptable window of start times. Ten rooms with varying capacities and equipment; two rooms are VC-capable. Some meetings span multiple days (recurring). Buffer times (5–10 minutes) required between adjacent meetings in the same room.

### Given Information:

**Data/Parameters Section**
- Meetings M with duration dur[m], preferred start s0[m], window [ear[m], late[m]], attendees att[m], equipment req req[m], priority pri[m]
- Rooms R with capacity cap[r], equipment eq[r], location loc[r]
- Time slots H (e.g., 15‑min grid); buffer buf[r]

### Constraints:

**Constraint Categories**
1. Room NoOverlap: meetings in the same room must not overlap; enforce buffers between back‑to‑back meetings
2. Capacity/Equipment: cap[r] ≥ att[m]; req[m] ⊆ eq[r]
3. Time Windows: start[m] within [ear[m], late[m]]; recurring meetings aligned per recurrence rule
4. Location/Travel (optional): for attendees with multiple meetings, enforce minimum travel time between rooms

### Task/Objective:

Maximize priority‑weighted placement satisfaction (preferred times/rooms) while minimizing shifts from s0[m], buffer violations, and unmet requests.

## 2. Problem design

### Domain
Discrete time assignment of intervals to rooms with resource and preference constraints.

### Variable space
- x[m,r,h]∈{0,1} meeting m starts at time h in room r; start[m]
- y[m]∈{0,1} scheduled indicator; dev[m] tardiness/deviation cost

### Constraints
- For each m: Σ_{r,h} x[m,r,h] = y[m]; start[m]=Σ h·x[m,·,h]
- NoOverlap per room with buffers on intervals [start, start+dur)
- Capacity/equipment tables bind x[m,r,h]
- Time window: ear[m] ≤ start[m] ≤ late[m]

### Objective(s)
Minimize Σ (α·dev[m] + β·room_change + γ·buffer_violation) − Σ pri[m]·y[m].

### Relaxation opptions
Allow limited buffer shortfalls with penalties; allow unscheduled low‑priority meetings; allow slight window extension with cost.

## 3. Extra

### Learning Connections
- NoOverlap with transition buffers
- Table constraints for equipment matching
- Soft windows and priorities

### Industry Relevance
- Efficient room usage and higher satisfaction
- Reduced scheduling conflicts
- Supports hybrid work with VC priorities

### Extensions and Variations
- Multi‑day recurring meeting alignment
- Cross‑site time zones
- Automatic rescheduling under changes

**Advanced Challenges:**
1. Attendee conflict resolution across meetings
2. Fairness (per team allocation quotient)
3. Robust scheduling under late changes

**Related Problems:**
- Classroom allocation
- Exam session timetabling

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 40 meetings, 5 rooms
- Intermediate: 120 meetings, 10 rooms
- Advanced: 300 meetings, 20 rooms, multi‑site

**Implementation Hints:**
- Build per‑room NoOverlap with transition times as buffers; pre‑filter room candidates by capacity/equipment.
- Use time windows and soft deviations from preferred start; weight priorities to guarantee critical meetings first.
- Resolve attendee conflicts via auxiliary NoOverlap on their personal calendars.
