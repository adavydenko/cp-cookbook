# Hospital Shift Scheduling with Work Pattern Constraints (Intermediate)

## Question Metadata
- **Problem Category**: Stretch Constraints (Run-length and pattern constraints)
- **Question Number**: STRETCH-26
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master stretch constraints for work pattern regulation and fatigue management
- **Related Topics**: Stretch Constraints, Shift Scheduling, Work-Life Balance
- **Estimated Time**: 50 minutes
- **Tags**: stretch-constraints, hospital-scheduling, work-patterns, fatigue-management, healthcare-workforce

---

## 1. Problem Framing

Hospital scheduling requires careful management of work patterns to prevent staff fatigue while ensuring adequate coverage. The challenge is to create shift schedules that limit consecutive work periods, ensure adequate rest between shifts, and maintain proper skill coverage while accommodating staff preferences and regulatory requirements.

### Scenario: ICU Nursing Schedule Optimization During COVID Surge

A hospital ICU is experiencing increased patient loads and needs to optimize nursing schedules over a 14-day period. The schedule must balance intensive care coverage requirements with nurse well-being, limiting consecutive work stretches while ensuring experienced nurses are available during critical periods.

### Given Information:

**Nursing Staff (12 nurses):**
- Senior Nurses (4): N1, N2, N3, N4 - Can work any shift, mentor junior staff
- Mid-level Nurses (5): N5, N6, N7, N8, N9 - Flexible scheduling, patient care focus  
- Junior Nurses (3): N10, N11, N12 - Need supervision, limited to day/evening shifts

**Shift Structure (per day):**
- Day Shift (D): 7 AM - 7 PM (12 hours)
- Night Shift (N): 7 PM - 7 AM (12 hours)
- On-call (C): Available for emergencies (4-hour commitment)
- Off (O): Not scheduled

**Staffing Requirements (14-day period):**
- Minimum per shift: 3 nurses (at least 1 senior)
- Maximum per shift: 5 nurses
- Night shifts require at least 1 senior nurse
- Weekends need enhanced coverage (4+ nurses per shift)

**Work Pattern Regulations:**
- Maximum consecutive work days: 4
- Minimum rest period between shifts: 12 hours  
- Maximum night shifts per 14 days: 6 per nurse
- No nurse should work more than 3 consecutive night shifts
- Junior nurses cannot work consecutive night shifts (when allowed)

### Constraints:

**Stretch Pattern Constraints**
1. **Work Stretch Limits**: No more than 4 consecutive work days (D, N, or C)
2. **Night Shift Patterns**: Maximum 3 consecutive night shifts
3. **Rest Requirements**: At least 1 day off after 3+ consecutive work days

**Coverage and Quality Constraints**
4. **Minimum Staffing**: Each shift must have adequate coverage
5. **Senior Supervision**: Night shifts and weekends require senior nurse presence
6. **Skill Balance**: Mix of experience levels on each shift

### Task/Objective:

Create a 14-day schedule that minimizes schedule disruption while ensuring safe work patterns and adequate patient care coverage.

## 2. Problem design

### Domain

Nurse set N = {N1, N2, ..., N12}
Days D = {1, 2, ..., 14}
Shift types S = {Day, Night, OnCall, Off}
Experience levels E = {Senior, Mid, Junior}

### Variable space

- `schedule[n][d]` ∈ S: Shift assigned to nurse n on day d
- `work_stretch[n][d]` ∈ [0, 14]: Length of current work stretch for nurse n ending on day d
- `night_stretch[n][d]` ∈ [0, 14]: Length of current night shift stretch for nurse n ending on day d
- `total_coverage[d][s]` ∈ [0, 12]: Number of nurses on shift s on day d

### Constraints

1. **Work Stretch Constraints**:
   ```
   For each nurse n:
   stretch(schedule[n], {Day, Night, OnCall}, [1, 4])
   
   This ensures work stretches are between 1-4 consecutive days
   ```

2. **Night Shift Stretch Limits**:
   ```
   For each nurse n:
   stretch(schedule[n], {Night}, [1, 3])
   
   Maximum 3 consecutive night shifts
   ```

3. **Mandatory Rest Periods**:
   ```
   For each nurse n and day d:
   (work_stretch[n][d] ≥ 3) → (schedule[n][d+1] = Off)
   
   Rest required after 3+ consecutive work days
   ```

4. **Coverage Requirements**:
   ```
   For each day d and shift s ∈ {Day, Night}:
   3 ≤ sum(1 for n where schedule[n][d] = s) ≤ 5
   
   For weekend days (d ∈ {6,7,13,14}):
   sum(1 for n where schedule[n][d] ∈ {Day, Night}) ≥ 4
   ```

5. **Senior Nurse Requirements**:
   ```
   For each day d and night shift:
   sum(1 for n ∈ {N1,N2,N3,N4} where schedule[n][d] = Night) ≥ 1
   ```

6. **Junior Nurse Restrictions**:
   ```
   For junior nurses n ∈ {N10, N11, N12}:
   - schedule[n][d] ∈ {Day, OnCall, Off}  (no night shifts on consecutive days)
   - night_stretch[n][d] ≤ 1  (no consecutive night shifts)
   ```

7. **Maximum Night Shift Limits**:
   ```
   For each nurse n:
   sum(1 for d where schedule[n][d] = Night) ≤ 6
   ```

### Objective(s)

Minimize schedule disruption and fatigue indicators:
```
minimize (total_stretch_violations + coverage_shortfalls + preference_mismatches)

where:
- stretch_violations = violations of maximum consecutive work patterns
- coverage_shortfalls = instances below minimum staffing
- preference_mismatches = assignments against nurse preferences
```

### Relaxation options

If infeasible:
1. Allow work stretches up to 5 days in emergencies
2. Permit 4 consecutive night shifts for senior nurses
3. Reduce weekend coverage requirement to 3 nurses per shift
4. Allow junior nurses 1 consecutive night shift per week

## 3. Extra

### Learning Connections

This problem integrates:
- **Stretch Constraints**: Control of consecutive work patterns and run lengths
- **Pattern Recognition**: Complex work-rest cycle management
- **Multi-Objective Balancing**: Staff well-being vs operational requirements

### Industry Relevance

Hospital scheduling problems are important because:
- **Patient Safety**: Nurse fatigue is linked to 25% increase in medical errors
- **Staff Retention**: Proper work-life balance reduces turnover by up to 40%
- **Regulatory Compliance**: Labor laws require specific rest periods and work limits

### Extensions and Variations

**Advanced Challenges:**
1. **Multi-Unit Coordination**: Extend scheduling across multiple hospital departments
2. **Skills-Based Matching**: Include specialized certifications and patient acuity requirements
3. **Preference Optimization**: Weight nurse preferences with seniority and performance metrics

**Related Problems:**
- Airline pilot scheduling with flight time regulations
- Manufacturing shift scheduling with equipment expertise
- Emergency services staffing with specialized response teams

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 nurses, 7 days, simple stretch limits
- **Intermediate**: 12 nurses, 14 days, complex pattern constraints (current)
- **Advanced**: 25+ nurses, monthly scheduling, multiple departments

**Implementation Hints:**
- Use stretch constraints to model consecutive work patterns directly
- Model different types of stretches (work vs night shifts) separately  
- Consider using sliding time windows for complex rest requirements
- Start with coverage constraints and add pattern restrictions incrementally

---
