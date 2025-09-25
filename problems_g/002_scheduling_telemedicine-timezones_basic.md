# Telemedicine Appointments Across Time Zones (Basic)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-002
- **Difficulty Level**: Basic
- **Learning Objective**: Model appointment slots with availability, precedence, and time-zone alignment
- **Related Topics**: Interval Variables, NoOverlap, Element, Table, Reification
- **Estimated Time**: 45 minutes
- **Taga**: [telemedicine, timezone, scheduling, healthcare]

---

## 1. Problem Framing

A telemedicine platform schedules 20 patient consultations with 6 clinicians across 3 time zones. Each visit requires a 30-minute slot, clinician specialty, and a translator when languages differ.

### Scenario: Cross-time-zone appointment booking

Align patient local times with clinician working windows and translator availability.

### Given Information:

**[Data/Parameters Section]**
- Patients P = {p1..p20}, local windows winP[p]
- Clinicians C = {c1..c6}, specialties spec[c], work windows winC[c]
- Translators T = {t1..t3}, languages lang[t], windows winT[t]
- Slots: 09:00–17:00 in each clinician time zone
- Duration: dur = 30 minutes

### Constraints:

**[Constraint Categories]**
1. **NoOverlap**: Per clinician and translator resource calendars
2. **Element/Table**: Language match (patient→clinician or patient→translator)
3. **Time-zone Alignment**: Map between local and UTC via element offsets

### Task/Objective:

Maximize the number of scheduled visits; secondary objective minimize patient local-time inconvenience.

## 2. Problem design

### Domain
Intervals for appointments; binary assignment to clinician and translator.

### Variable space
- I[p] interval: start[p], length=dur
- a[p,c] ∈ {0,1}, b[p,t] ∈ {0,1}
- o[p] ∈ {0,1}: scheduled or not

### Constraints
- For all c: NoOverlap({I[p] | a[p,c]=1})
- For all t: NoOverlap({I[p] | b[p,t]=1})
- Language: table(patient_lang[p], spec[c], lang[t]) enabling either direct or with translator
- Windows: start[p] within winP[p] ∧ mapped within winC[c], winT[t] when used

### Objective(s)
Lexicographic: maximize Σ o[p], then minimize Σ inconvenience[p].

### Relaxation opptions
Allow 5-minute early/late tolerance via soft reified window violations.

## 3. Extra

### Learning Connections
- **NoOverlap**: Resource calendars
- **Element/Table**: Language feasibility
- **Reified**: Optional translator activation

### Industry Relevance
- **Access**: Expands healthcare reach
- **Efficiency**: Utilizes limited specialists
- **Equity**: Supports multilingual care

### Extensions and Variations
- Variable durations (15–60 minutes)
- Priority patients with SLAs
- Group sessions

**Advanced Challenges:**
1. Multi-clinician procedures
2. Buffer times between visits
3. Stochastic no-shows

**Related Problems:**
- Operating room scheduling
- Call center rostering

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: OR-Tools CP-SAT (interval vars)
- **Alternative**: MiniZinc with calendar constraints
- **Extensions**: Piecewise penalties for off-hours

**Difficulty Scaling:**
- **Beginner**: 10 patients, 3 clinicians
- **Intermediate**: 20 patients, 6 clinicians
- **Advanced**: 50 patients, 12 clinicians
