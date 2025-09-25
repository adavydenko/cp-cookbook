# Cybersecurity Incident Response Playbook Selection (Intermediate)

## Question Metadata
- **Problem Category**: Logic/SAT
- **Question Number**: LOG-015
- **Difficulty Level**: Intermediate
- **Learning Objective**: Encode playbook selection with reified logical constraints and resources
- **Related Topics**: SAT/Reified, Table, Precedence, Cumulative
- **Estimated Time**: 60 minutes
- **Taga**: [cybersecurity, incident-response, logic]

---

## 1. Problem Framing

A SOC must select and schedule actions in response to a phishing campaign across 4 business units. Actions include isolation, password resets, endpoint scans, and user notifications.

### Scenario: Logical feasibility with resource and time constraints

### Given Information:

**[Data/Parameters Section]**
- Actions A with duration dur[a], required roles role[a]
- Precedence: isolate → reset → scan → notify
- Shared resources: analysts per hour cap
- Business units U=4; some actions optional per unit

### Constraints:

**[Constraint Categories]**
1. **Reified**: If action chosen for unit u, then its prerequisites must occur
2. **Cumulative**: Analyst-hours per time unit ≤ cap
3. **Precedence/NoOverlap**: Ordering and non-overlap on exclusive resources

### Task/Objective:

Maximize mitigated risk and timeliness; output chosen actions and start times.

## 2. Problem design

### Domain
Binary selection with temporal scheduling.

### Variable space
- y[u,a] ∈ {0,1}
- I[u,a] intervals with length dur[a]

### Constraints
- y[u,notify] ⇒ y[u,scan] ⇒ y[u,reset] ⇒ y[u,isolate]
- NoOverlap on exclusive tools; cumulative on analysts
- SLAs: finish within T SLA per unit

### Objective(s)
Maximize Σ risk_reduction[u,a]·y[u,a] − penalties for SLA breaches.

### Relaxation opptions
Allow deferring low-risk units with penalty; allow parallel scans with extra license cost.

## 3. Extra

### Learning Connections
- **Reified** logical modeling
- **Cumulative** resource constraints
- **Precedence/NoOverlap** scheduling

### Industry Relevance
- **Risk**: Faster containment
- **Cost**: Efficient use of analysts
- **Compliance**: Meet SLAs

### Extensions and Variations
- Threat intel-driven priorities
- License-limited tools
- Multi-incident concurrency

**Advanced Challenges:**
1. Cross-unit dependencies
2. Uncertain incident growth
3. Budget caps

**Related Problems:**
- Project portfolio scheduling
- AND/OR planning

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: CP-SAT with reified precedences
- **Alternative**: MiniZinc with booleans and intervals
- **Extensions**: Scenario-based robustness

**Difficulty Scaling:**
- **Beginner**: 1 unit, 6 actions
- **Intermediate**: 4 units, 10 actions
- **Advanced**: 8 units, 16 actions
