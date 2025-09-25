# Follow‑the‑Sun Scheduling with Handover Windows (Intermediate)

## Question Metadata
- **Problem Category**: Scheduling
- **Question Number**: SCH-058
- **Difficulty Level**: Intermediate
- **Learning Objective**: Build a 24×7 schedule across regions with handover overlaps, skills, and fairness
- **Related Topics**: Cumulative, NoOverlap, Precedence, GCC, Soft Constraints
- **Estimated Time**: 70 minutes
- **Taga**: [support, follow-the-sun, scheduling, timezones]

---

## 1. Problem Framing

A global operations team runs a 24×7 service using follow‑the‑sun staffing across APAC, EMEA, and AMER. Each hour has skill‑based coverage requirements (L1/L2, language), and regional shift rules differ by labor law. Daily, teams must perform structured handovers with mandatory overlaps between regions. Staff have maximum weekly hours, rest requirements, and rotation fairness targets (e.g., equal share of weekend and night work). The goal is to produce a weekly roster meeting all requirements while minimizing overtime, handover gaps, and unfair rotations.

### Scenario: Weekly roster with structured handovers

There are 42 analysts across three regions. APAC works 08:00–22:00 local, EMEA 07:00–23:00, AMER 07:00–24:00; off‑hours are covered by adjacent regions. Handover windows: APAC→EMEA (30–60 min), EMEA→AMER (30–60), AMER→APAC (30–60) on each day. Skill coverage per hour includes at least one L2 and language coverage for top markets. Rest between shifts must be ≥ 11 hours; max 5 consecutive working days; weekend nights rotated fairly.

### Given Information:

**Data/Parameters Section**
- Regions R={APAC, EMEA, AMER}; local calendars and working windows
- Staff S with skills skill[s]⊆{L1,L2}, languages lang[s], region home[s]
- Hours H=1..168 (weekly); required coverage req[h,k] for skill/language k
- Handover windows W pairwise between regions with required overlap length ∈[30,60]
- Labor rules: minRest=11h; maxConsecDays=5; weeklyHoursCap per staff
- Fairness targets: weekend_nights_target per staff and region rotation target

### Constraints:

**Constraint Categories**
1. Coverage: for each hour h and requirement k, Σ_{s assigned at h with k} ≥ req[h,k]
2. Handover Overlap: for each day, ensure intervals covering APAC→EMEA, EMEA→AMER, AMER→APAC with length in [30,60]; model overlap within active regional shifts
3. Labor Rules: No staff has two overlapping shifts (NoOverlap); rest between consecutive shifts ≥ 11h; weekly hours ≤ cap
4. Fairness/GCC: distribution of weekend nights and region rotations within tolerance around targets

### Task/Objective:

Minimize overtime and handover gaps; secondary minimize fairness deviations and skill over‑coverage slack.

## 2. Problem design

### Domain
Discrete weekly time; assignment of staff to hour‑blocks or shift intervals; cumulative skill coverage per hour; overlap intervals for handovers.

### Variable space
- x[s,h]∈{0,1}: staff s assigned at hour h
- shift[s,d] interval variables for daily shifts; start/end in local time mapped to UTC
- overlap[r1→r2,d] interval with length in [30,60]
- hours[s] total assigned; fairness counters fn[s]

### Constraints
- Coverage: Σ_{s: has k} x[s,h] ≥ req[h,k] for all h,k
- Consistency: x[s,h] active iff h∈shift[s,d] for some day d
- NoOverlap on shifts per staff; rest: start[next] − end[current] ≥ 11h
- Handover: overlap[r1→r2,d] must lie within active shifts for r1 and r2 and have length bounds
- Weekly hours cap: hours[s]=Σ_h x[s,h] ≤ cap[s]
- Fairness: |fn[s] − target[s]| ≤ dev[s] with Σ dev minimized

### Objective(s)
Lexicographic: (1) minimize Σ overtime[s] + Σ handover_gap[d]; (2) minimize Σ dev[s]; (3) minimize Σ skill_overcoverage[h].

### Relaxation opptions
Allow small handover shortfalls with heavy penalties; allow ±1h weekly cap slack with penalty; allow limited deviation on fairness counters.

## 3. Extra

### Learning Connections
- Cumulative coverage for multi‑skill requirements
- NoOverlap/Precedence with explicit overlap modeling
- GCC/fairness counters for rotation balance

### Industry Relevance
- Improves service continuity across time zones
- Reduces operational risk at handovers
- Meets labor compliance and fairness expectations

### Extensions and Variations
- Add on‑call with response SLAs
- Cross‑training sessions as shift interruptions
- Forecast‑driven dynamic coverage targets

**Advanced Challenges:**
1. Daylight saving transitions and calendar exceptions
2. Robust rostering under absence scenarios
3. Multi‑objective equity across regions and roles

**Related Problems:**
- Nurse rostering
- Call center staffing

## 4. Implementation Notes

**Difficulty Scaling:**
- Beginner: 18 staff, 96 hours, single language
- Intermediate: 42 staff, 168 hours, skills+languages
- Advanced: 80 staff, multiple overlap windows and dynamic targets

**Implementation Hints:**
- Build coverage with hour‑level cumulatives, then lift to shift intervals to enforce rest and handovers.
- Represent handovers as required overlaps between region shift sets; use interval variables and length constraints.
- Add fairness via counts of weekend/night hours per staff with deviation variables and lexicographic optimization.
