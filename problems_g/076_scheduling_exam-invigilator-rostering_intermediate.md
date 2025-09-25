# Exam Invigilator Rostering with Skills and Rest Rules (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-076
- **Difficulty Level**: Intermediate
- **Learning Objective**: Build invigilator schedules across exam sessions with skills, rest, and fairness
- **Related Topics**: NoOverlap, Cumulative, GCC, Precedence, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [exams, invigilation, rostering, fairness]

---

## 1. Problem Framing

Universities must assign qualified invigilators to exam sessions across multiple rooms while respecting rest rules, conflict-of-interest policies, and workload fairness. Some sessions require senior invigilators, special accommodations support, or language skills. Invigilators have limited daily hours and cannot supervise exams of their own departments. The goal is to cover all exam rooms per session with qualified staff, minimize overtime and conflicts, and distribute work fairly over the exam period.

### Scenario: Three-week exam block with morning/afternoon sessions

There are 14 days, each with two sessions (AM/PM). There are 60 rooms per session with varying capacities. The pool has 220 invigilators: 40 senior, 30 accommodations-trained, and mixed language capabilities. Each room needs 1 lead (senior for large rooms) and 1–2 assistants depending on capacity. Invigilators should not work more than one session per day, need 12 hours rest between days, and target 6–8 sessions total.

### Given Information:

**Data/Parameters Section**
- Sessions T with date, slot∈{AM,PM}
- Rooms R_t per session t with required staff reqLead[r], reqAssist[r]
- Invigilators I with skills: senior[i], accom[i], langs[i], dept[i]
- Conflicts: teacherDept[r] prohibits invigilators with same dept
- Work limits: max per day=1 session; total target sessions tgt[i]∈[6,8]

### Constraints:

**Constraint Categories**
1. Coverage: for each room r in session t, assign exactly reqLead and reqAssist qualified invigilators
2. Qualification/Table: a lead must be senior if room is large; rooms needing accommodations require at least one accom-trained invigilator; language match where required
3. NoOverlap/Rest: an invigilator cannot be assigned to multiple rooms in the same session or two sessions in one day; 12h rest between consecutive working days
4. Conflict-of-Interest: dept[i] ≠ teacherDept[r]
5. Fairness/GCC: total sessions per invigilator near tgt[i]; deviations penalized

### Task/Objective:

Minimize uncovered demand penalties, overtime, skill-mismatch penalties, and fairness deviations; secondary balance workload across days.

## 2. Problem design

### Domain
Session-room assignment of invigilators with skill filtering and per-day rest constraints; global fairness counts over the horizon.

### Variable space
- x[i,r,t]∈{0,1}: invigilator i assigned to room r at session t
- lead[i,r,t]∈{0,1} for lead roles; assist[i,r,t] for assistants
- load[i] total assigned sessions; dev[i]≥0 deviation from target

### Constraints
- Coverage: Σ_i lead[i,r,t] = reqLead[r]; Σ_i assist[i,r,t] = reqAssist[r]
- Role binding: lead[i,r,t] + assist[i,r,t] ≤ x[i,r,t]
- Skills: lead requires senior where flagged; accommodations/lang constraints enforced via table on x
- NoOverlap: Σ_{r} x[i,r,t] ≤ 1; Σ_{t in same day} Σ_r x[i,r,t] ≤ 1
- Fairness: load[i] = Σ_{t,r} x[i,r,t]; |load[i] − tgt[i]| ≤ dev[i]
- Conflicts: x[i,r,t]=0 if dept[i]=teacherDept[r]

### Objective(s)
Minimize M·Σ uncovered[r,t] + α·Σ dev[i] + β·Σ skill_mismatch + γ·Σ day_imbalance.

### Relaxation opptions
Allow limited uncovered assistants with high penalty; allow soft senior requirement in medium rooms; permit small deviations from 12h rest if sessions are non-consecutive days.

## 3. Extra

### Learning Connections
- GCC for fairness distribution
- NoOverlap and per-day capacity constraints
- Skill and conflict-of-interest filtering via table constraints

### Industry Relevance
- Ensures exam integrity and student accommodations
- Avoids staff burnout with fair loads
- Reduces administrative rework

### Extensions and Variations
- Add invigilator preferences and availability windows
- Multi-campus travel times between rooms
- Emergency reserve pool activation

**Advanced Challenges:**
1. Stochastic no-shows and last-minute changes
2. Multi-room monitoring by mobile leads
3. Seniority-based bidding rounds

**Related Problems:**
- Nurse rostering
- Course timetabling (room assignment)

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 4 days, 20 rooms, 60 invigilators
- Intermediate: 14 days, 60 rooms/session, 220 invigilators
- Advanced: 21 days, mixed campuses, travel times

**Implementation Hints:**
- Pre-filter candidates per room by department and skills; create separate variables for lead vs assistant.
- Build per-day NoOverlap constraints to enforce one session/day; track fairness via load and deviation variables.
- Seed with greedy coverage of large rooms by seniors, then fill assistants; iterate to reduce deviations.
