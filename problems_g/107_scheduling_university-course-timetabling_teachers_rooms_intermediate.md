# University Course Timetabling with Teachers, Rooms, and Curricula (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-107
- **Difficulty Level**: Intermediate
- **Learning Objective**: Build a weekly course timetable assigning sections to time slots and rooms with teacher and curriculum constraints
- **Related Topics**: NoOverlap, Cumulative, Table, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [university, timetabling, rooms, teachers]

---

## 1. Problem Framing

A university must schedule course sections over a weekly grid of time slots and rooms. Each section has a teacher, duration pattern (e.g., 2×90 or 3×60), enrollment, and curriculum (year/program). Rooms have capacities and features (lab/computer). Teachers have availability windows; curricula should avoid overlaps between courses required for the same cohort. Some programs request compactness (avoid single isolated classes per day). The objective is to assign sections to room–slot patterns meeting all constraints and maximizing preferences.

### Scenario: 5-day week, 8 daily slots

There are 350 sections from 120 courses, 80 teachers, and 65 rooms. Patterns: 2×90 (Mon/Wed), 3×60 (Mon/Wed/Fri), or 1×180 (evening). Labs require specific rooms. Avoid conflicts for each curriculum/year and teacher. Prefer compact schedules (few gaps) and balanced room utilization.

### Given Information:

**Data/Parameters Section**
- Sections S with duration pattern patt[s], teacher t[s], enrollment n[s], curriculum cur[s], features req[s]
- Rooms R with capacity cap[r], features feat[r]
- Time slots H over the week; teacher availability avail[t,h]
- Curriculum conflict sets Conf[cur] listing sections that cannot overlap

### Constraints:

**Constraint Categories**
1. Room–Slot NoOverlap: at most one section per room–slot; respect multi-slot patterns
2. Teacher NoOverlap/Availability: each teacher teaches at most one section per slot; only in available slots
3. Capacity/Features: cap[r] ≥ n[s]; req[s] ⊆ feat[r]
4. Curriculum Conflicts: sections in Conf[cur] do not overlap; compactness (soft) minimizes student gaps

### Task/Objective:

Minimize unscheduled sections and soft penalties for compactness and preferences; maximize room utilization fairness across buildings.

## 2. Problem design

### Domain
Weekly discrete time slots with multi-slot patterns; resource assignment (rooms, teachers) and cohort conflict constraints.

### Variable space
- x[s,r,h]∈{0,1} start decision; occ[s,h'] derived for all slots covered by patt[s]
- y[s]∈{0,1} scheduled indicator; start[s]

### Constraints
- Σ_{r,h} x[s,r,h] = y[s]; expand occupancy per pattern
- NoOverlap per room across occupied slots
- Teacher NoOverlap and availability: Σ_{s: t[s]=t} occ[s,h] ≤ 1 and occ only if avail
- Capacity/features tables bind feasible (s,r)
- Curriculum conflicts: for each cur, Σ_{s∈Conf[cur]} occ[s,h] ≤ 1

### Objective(s)
Minimize M·Σ(1−y[s]) + α·student_gap_penalties + β·room_balance + γ·teacher_pref_violations.

### Relaxation opptions
Allow slight capacity overflow with penalties; allow moving a section to distance building with transport penalty; allow split patterns (rare) with high penalty.

## 3. Extra

### Learning Connections
- Multi-slot NoOverlap modeling
- Table constraints for feasibility
- Soft compactness measures

### Industry Relevance
- Core academic planning problem
- Balances resources, pedagogy, and logistics
- Supports scenario reruns under changes

### Extensions and Variations
- Jointly schedule exams and courses
- Student-specific timetable personalization
- Room cleaning buffers

**Advanced Challenges:**
1. Teacher co-teaching synchronization
2. Block scheduling for first-years
3. Robust timetables under sickness/absences

**Related Problems:**
- Exam timetabling
- Meeting room allocation

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 80 sections, 25 rooms, single pattern
- Intermediate: 350 sections, 65 rooms, mixed patterns
- Advanced: 800 sections, 120 rooms, multi-campus

**Implementation Hints:**
- Pre-compute feasible (s,r) pairs by capacity/features; pre-build pattern expansion for slots.
- Use binary occ[s,h] = Σ_r Σ_{h' starting s} cover[patt,s,h,h']·x[s,r,h'] to enforce all overlaps.
- Construct curriculum compactness penalties by counting gaps in each cohort’s per-day timeline.
