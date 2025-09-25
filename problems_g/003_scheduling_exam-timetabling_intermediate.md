# University Exam Timetabling (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-003
- **Difficulty Level**: Intermediate
- **Learning Objective**: Build a timetabling model with room capacities and student conflicts
- **Related Topics**: Graph Coloring, NoOverlap, AllDifferent, GCC, Soft Constraints
- **Estimated Time**: 60 minutes
- **Taga**: [timetabling, university, rooms, conflicts]

---

## 1. Problem Framing

A university must schedule 40 exams over a 5-day period with 6 rooms. Students enrolled in multiple courses create conflict constraints.

### Scenario: Conflict-free exams with limited rooms

### Given Information:

**[Data/Parameters Section]**
- Exams E = {1..40}; duration dur[e] ∈ {90,120,180}
- Rooms R = {r1..r6}; capacity cap[r]
- Days × Slots: 5 days × {AM, PM}
- Conflict graph G=(E, A): edge if shared students > 0
- Enrollment size size[e]

### Constraints:

**[Constraint Categories]**
1. **Conflicts**: Adjacent exams for same student forbidden (graph coloring)
2. **Capacity**: Σ_{e in room r at slot} size[e] ≤ cap[r]
3. **NoOverlap**: Each room hosts ≤ 1 exam per slot; each exam assigned exactly one slot and room

### Task/Objective:

Minimize student exam spread penalties and late-day usage.

## 2. Problem design

### Domain
Slots, rooms, and exam-to-slot/room assignments.

### Variable space
- s[e] ∈ Slots; r[e] ∈ R; y[e,slot,room] ∈ {0,1}

### Constraints
- AllDifferent on exams within same room-slot
- Table/edge constraints to avoid conflicts
- Capacity via cumulative per room-slot

### Objective(s)
Minimize Σ penalties for students having >2 exams/day and for late PM slots.

### Relaxation opptions
Allow overflow to evening slot with penalty; split large exams across two rooms with invigilator constraints.

## 3. Extra

### Learning Connections
- **Graph Coloring**: Conflict avoidance
- **Cumulative**: Room capacities
- **Soft Constraints**: Student-friendly schedules

### Industry Relevance
- **Scalability**: Large institutions can scale to thousands of students
- **Fairness**: Avoids exam bunching
- **Resource Use**: Efficient room usage

### Extensions and Variations
- Invigilator rostering integration
- Special accommodations time extensions
- Multi-campus rooms

**Advanced Challenges:**
1. Multi-objective: spread vs. capacity slack
2. Robustness under last-minute room outages
3. Rolling rescheduling after conflicts

**Related Problems:**
- Course timetabling
- Nurse rostering

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc (alldifferent, cumulative)
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: GCC for per-day exam counts

**Difficulty Scaling:**
- **Beginner**: 12 exams, 3 rooms
- **Intermediate**: 40 exams, 6 rooms
- **Advanced**: 120 exams, 20 rooms
