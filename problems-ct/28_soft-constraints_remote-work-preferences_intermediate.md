# Remote Work Team Scheduling with Employee Preferences (Intermediate)

## Question Metadata
- **Problem Category**: Soft Constraints (Preference optimization with penalties)
- **Question Number**: SOFT-28
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master soft constraints and penalty-based optimization for preference handling
- **Related Topics**: Soft Constraints, Preference Modeling, Employee Satisfaction
- **Estimated Time**: 50 minutes
- **Tags**: soft-constraints, remote-work, employee-preferences, penalty-optimization, work-life-balance

---

## 1. Problem Framing

Remote work scheduling requires balancing business requirements with diverse employee preferences for work arrangements, meeting times, and collaboration patterns. The challenge is to create schedules that satisfy hard operational constraints while maximizing employee satisfaction through soft constraint optimization with preference penalties.

### Scenario: Global Software Development Team Coordination

A multinational software company needs to schedule 15 developers across different time zones for a 6-week sprint, balancing mandatory team meetings, project deadlines, and individual work preferences. Each developer has preferences for work hours, meeting frequency, collaboration partners, and work-from-home vs office days that should be honored when possible.

### Given Information:

**Development Team (15 developers across 4 time zones):**
- US-West (4): D1, D2, D3, D4
- US-East (4): D5, D6, D7, D8  
- Europe (4): D9, D10, D11, D12
- Asia (3): D13, D14, D15

**Hard Requirements (Must be satisfied):**
- Weekly team meetings: All developers, Tuesdays 10 AM PST
- Sprint planning: All developers, first Monday of each sprint
- Code review sessions: 3 developers minimum, daily
- Pair programming: 2 developers, minimum 10 hours/week per person
- Project deadlines: Feature completion by week 4, testing by week 6

**Employee Preferences (Soft constraints with penalties):**
```
Developer Preferences:
D1: Prefers morning meetings (-10 penalty/afternoon), max 3 meetings/week (-5/extra)
D2: Work-from-home Tuesdays/Thursdays (-15 penalty if office), pairs with D3 (+5 bonus)
D3: Avoids Monday meetings (-8 penalty), prefers async communication (-3/sync meeting)
D4: Flexible but wants consistent schedule (-12 penalty for changes)
D5: Prefers short meetings <1hr (-6 penalty/long meeting), pairs with European devs (+3)
D6: Work-from-home advocate (-20 penalty/office day), morning person (-8/afternoon)
D7: Avoids Friday meetings (-10 penalty), prefers 4-day weeks (-15/5th day)
D8: Collaboration focused (+5/pair session), dislikes large meetings (-4/meeting >5 people)
D9: Timezone consideration (-15 penalty/very early or late), pairs with D11 (+8)
D10: Meeting-light preference (-5/meeting), focuses on deep work (+3/uninterrupted 4hr blocks)
D11: Flexible schedule supporter (+2/flexible arrangements), avoids Mondays (-6)
D12: Prefers European collaboration (+4/EU pairs), short meeting advocate (-7/long meetings)
D13: Early bird (+5/morning), avoids weekend work (-25/weekend)
D14: Prefers async updates (-10/sync standup), minimal meeting schedule (-8/meeting)
D15: Collaboration enthusiast (+6/team activities), flexible timing (+2/accommodation)
```

### Constraints:

**Hard Constraints (Must be satisfied)**
1. **Mandatory Meetings**: All developers attend weekly team meetings and sprint planning
2. **Coverage Requirements**: Code review and pair programming minimums
3. **Project Deadlines**: Development milestones and delivery schedules

**Soft Constraints (Preference optimization)**
4. **Meeting Preferences**: Individual timing and frequency preferences
5. **Work Location**: Home vs office preferences with penalty costs
6. **Collaboration Preferences**: Preferred pairing partners and team interactions
7. **Schedule Stability**: Consistency preferences vs flexibility needs

### Task/Objective:

Create a 6-week schedule that satisfies all hard constraints while minimizing total preference penalty costs to maximize team satisfaction.

## 2. Problem design

### Domain

Developers D = {D1, D2, ..., D15}
Weeks W = {1, 2, 3, 4, 5, 6}
Days per week: {Monday, Tuesday, Wednesday, Thursday, Friday}
Time zones T = {US-West, US-East, Europe, Asia}

### Variable space

- `meeting_schedule[w][d][h]`: Set of developers in meeting at week w, day d, hour h
- `work_location[dev][w][d]` ∈ {Home, Office}: Work location for developer dev
- `pair_assignments[w]`: Pairs of developers for pair programming sessions
- `penalty_cost[dev]` ∈ ℝ⁺: Total penalty cost for developer dev's preferences

### Constraints

1. **Hard Constraint: Mandatory Meetings**:
   ```
   For each week w:
   meeting_schedule[w][Tuesday][10_AM_PST] = D  // All developers
   
   For sprint weeks {1, 4}:
   meeting_schedule[w][Monday][9_AM_PST] = D  // Sprint planning
   ```

2. **Hard Constraint: Coverage Requirements**:
   ```
   For each day d:
   |code_review_participants[d]| ≥ 3
   
   For each developer dev and week w:
   pair_programming_hours[dev][w] ≥ 10
   ```

3. **Soft Constraint: Meeting Preferences**:
   ```
   For developer D1 (morning preference):
   penalty_cost[D1] += 10 * count(afternoon_meetings[D1])
   penalty_cost[D1] += 5 * max(0, weekly_meetings[D1] - 3)
   
   For developer D3 (avoid Mondays):
   penalty_cost[D3] += 8 * count(monday_meetings[D3])
   ```

4. **Soft Constraint: Work Location Preferences**:
   ```
   For developer D2 (WFH Tues/Thurs):
   penalty_cost[D2] += 15 * count(office_days[D2] ∩ {Tuesday, Thursday})
   
   For developer D6 (WFH advocate):
   penalty_cost[D6] += 20 * count(office_days[D6])
   ```

5. **Soft Constraint: Collaboration Bonuses**:
   ```
   For preferred pairs (D2,D3), (D9,D11):
   penalty_cost[D2] -= 5 * pair_sessions[D2,D3]
   penalty_cost[D9] -= 8 * pair_sessions[D9,D11]
   ```

6. **Soft Constraint: Schedule Stability**:
   ```
   For developer D4 (consistency preference):
   penalty_cost[D4] += 12 * schedule_changes[D4]
   ```

### Objective(s)

Minimize total preference penalty cost:
```
minimize sum(penalty_cost[dev] for dev in D)
```

### Relaxation options

If infeasible:
1. Allow some mandatory meetings to be recorded for asynchronous attendance
2. Reduce pair programming requirement to 8 hours/week
3. Permit higher penalty costs for critical project phases
4. Allow flexible interpretation of "all developers" for some meetings

## 3. Extra

### Learning Connections

This problem integrates:
- **Soft Constraints**: Penalty-based optimization for preference handling
- **Multi-Objective Balancing**: Hard requirements vs employee satisfaction
- **Preference Modeling**: Individual utility functions and trade-off analysis

### Industry Relevance

Employee preference optimization problems are important because:
- **Talent Retention**: Flexible work arrangements reduce turnover by 40%
- **Productivity**: Satisfied employees show 13% higher productivity
- **Global Teams**: Remote work coordination affects 42% of US workforce

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Preferences**: Update preferences based on workload and personal changes
2. **Team Formation**: Optimize long-term team compositions based on collaboration success
3. **Cultural Considerations**: Include cultural work preferences across international teams

**Related Problems:**
- University course scheduling with professor preferences
- Healthcare shift scheduling with staff preferences  
- Conference program scheduling with speaker preferences

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 6 developers, 2 weeks, simple preference types
- **Intermediate**: 15 developers, 6 weeks, complex preference interactions (current)
- **Advanced**: 30+ developers, quarterly planning, dynamic preference learning

**Implementation Hints:**
- Model each preference type as separate soft constraint with associated penalty
- Use weighted sum approach initially, consider lexicographic optimization for fairness
- Group similar preferences to reduce constraint complexity
- Start with most important preferences and add detail incrementally

---
