# Emergency Response Multi-Agency Coordination (Intermediate)

## Question Metadata
- **Problem Category**: Channeling Constraints (Multiple model coordination)
- **Question Number**: CHANNEL-34
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master channeling constraints for connecting multiple problem views and models
- **Related Topics**: Channeling Constraints, Emergency Management, Multi-Agency Coordination
- **Estimated Time**: 50 minutes
- **Tags**: channeling-constraints, emergency-response, multi-agency, coordination, model-integration

---

## 1. Problem Framing

Emergency response requires coordination across multiple agencies with different perspectives on the same incident - resource allocation, geographic coverage, temporal scheduling, and command structure. The challenge is to maintain consistency between these different views using channeling constraints while optimizing overall response effectiveness and resource utilization.

### Scenario: Multi-Hazard Emergency Response Coordination

A regional emergency management system coordinates response to simultaneous incidents: wildfire, flooding, and chemical spill across 10 geographic zones. Four agencies (Fire, Police, Medical, Environmental) must coordinate using different organizational models while maintaining consistent resource allocation, geographic coverage, and timeline coordination through integrated planning.

### Given Information:

**Emergency Incidents:**
- Wildfire: Zones Z1, Z2, Z3 (High priority, 72-hour duration)
- Flooding: Zones Z4, Z5, Z6, Z7 (Medium priority, 48-hour duration)  
- Chemical Spill: Zones Z8, Z9, Z10 (Critical priority, 24-hour duration)

**Response Agencies:**
- Fire Department: 15 units (Fire trucks, Rescue vehicles, Hazmat teams)
- Police Department: 12 units (Patrol cars, SWAT, Traffic control)
- Medical Services: 8 units (Ambulances, Mobile hospitals, Paramedic teams)
- Environmental Agency: 5 units (Cleanup crews, Monitoring teams, Containment)

**Multiple Planning Views:**
1. **Resource View**: Which units are assigned to which incidents
2. **Geographic View**: Which agencies cover which zones
3. **Temporal View**: When agencies are active in each phase
4. **Command View**: Chain of command and coordination hierarchy

**Resource Capabilities Matrix:**
```
Incident Type    | Fire | Police | Medical | Environmental
Wildfire         | Lead | Support| Support | Monitor
Flooding         | Lead | Lead   | Support | Support  
Chemical Spill   | Support| Lead  | Lead    | Lead
```

### Constraints:

**Cross-Model Consistency (Channeling)**
1. **Resource-Geographic Channeling**: Unit assignments must match zone coverage
2. **Temporal-Resource Channeling**: Unit schedules must align with incident timelines  
3. **Command-Resource Channeling**: Leadership roles must reflect resource allocation

**Operational Requirements**
4. **Incident Coverage**: Each incident must have adequate agency representation
5. **Resource Capacity**: Agencies cannot exceed available unit counts
6. **Priority Response**: Critical incidents get precedence in resource allocation

### Task/Objective:

Coordinate emergency response across all agencies to maximize incident resolution effectiveness while maintaining consistency between different planning perspectives.

## 2. Problem design

### Domain

Incidents I = {Wildfire, Flooding, Chemical_Spill}
Agencies A = {Fire, Police, Medical, Environmental}
Zones Z = {Z1, Z2, ..., Z10}
Time periods T = {0-24h, 24-48h, 48-72h}
Units U = {F1-F15, P1-P12, M1-M8, E1-E5}

### Variable space

**Resource View Variables:**
- `unit_assignment[u][i]` ∈ {0, 1}: Whether unit u is assigned to incident i
- `agency_effort[a][i]` ∈ [0, 100]: Percentage of agency a's resources on incident i

**Geographic View Variables:**  
- `zone_coverage[a][z]` ∈ {0, 1}: Whether agency a covers zone z
- `zone_units[z]` ∈ [0, 40]: Total units deployed in zone z

**Temporal View Variables:**
- `phase_schedule[a][i][t]` ∈ {0, 1}: Whether agency a is active on incident i during period t
- `peak_resources[i][t]` ∈ [0, 40]: Maximum units assigned to incident i at time t

**Command View Variables:**
- `incident_lead[i]` ∈ A: Lead agency for incident i
- `support_agencies[i]`: Set of agencies supporting incident i

### Constraints

1. **Resource-Geographic Channeling**:
   ```
   For each zone z and agency a:
   zone_coverage[a][z] = 1 ↔ ∃unit u ∈ agency[a]: unit_assignment[u][incident[z]] = 1
   
   zone_units[z] = sum(unit_assignment[u][incident[z]] for u where location[u] = z)
   ```

2. **Temporal-Resource Channeling**:
   ```
   For each incident i, agency a, and time period t:
   phase_schedule[a][i][t] = 1 ↔ agency_effort[a][i] > 0 during period t
   
   peak_resources[i][t] = max(sum(unit_assignment[u][i] for u in agency[a]) 
                              for a where phase_schedule[a][i][t] = 1)
   ```

3. **Command-Resource Channeling**:
   ```
   For each incident i:
   incident_lead[i] = a ↔ agency_effort[a][i] = max(agency_effort[a'][i] for a' in A)
   
   a ∈ support_agencies[i] ↔ agency_effort[a][i] > 0 ∧ incident_lead[i] ≠ a
   ```

4. **Incident Coverage Requirements**:
   ```
   For Wildfire: incident_lead[Wildfire] = Fire ∧ |support_agencies[Wildfire]| ≥ 2
   For Flooding: incident_lead[Flooding] ∈ {Fire, Police} ∧ Medical ∈ support_agencies[Flooding]
   For Chemical: incident_lead[Chemical] = Environmental ∧ Police ∈ support_agencies[Chemical]
   ```

5. **Resource Capacity Constraints**:
   ```
   For each agency a:
   sum(agency_effort[a][i] for i in I) ≤ 100  // Total effort ≤ 100%
   
   For each unit u:
   sum(unit_assignment[u][i] for i in I) ≤ 1  // Unit assigned to at most one incident
   ```

6. **Priority-Based Allocation**:
   ```
   Critical priority (Chemical): min_units[Chemical] = 12
   High priority (Wildfire): min_units[Wildfire] = 10  
   Medium priority (Flooding): min_units[Flooding] = 8
   
   peak_resources[Chemical][t] ≥ peak_resources[Wildfire][t] ≥ peak_resources[Flooding][t]
   ```

### Objective(s)

Maximize weighted incident resolution effectiveness:
```
maximize sum(priority_weight[i] * resolution_effectiveness[i] for i in I)

where:
resolution_effectiveness[i] = coverage_score[i] + coordination_score[i] + timing_score[i]
priority_weight = {Chemical: 3, Wildfire: 2, Flooding: 1}
```

### Relaxation options

If infeasible:
1. Allow temporary agency effort over 100% with overtime costs
2. Permit units to split time between incidents (partial assignments)
3. Request mutual aid from neighboring jurisdictions
4. Allow priority incident requirements to be reduced by 20%

## 3. Extra

### Learning Connections

This problem integrates:
- **Channeling Constraints**: Maintaining consistency between multiple problem models
- **Multi-View Modeling**: Different perspectives on the same resource allocation problem
- **Constraint Integration**: Linking variables across different constraint models

### Industry Relevance

Emergency coordination problems are important because:
- **Life Safety**: Effective coordination can reduce emergency response times by 30-40%
- **Resource Efficiency**: Integrated planning prevents resource conflicts and duplication
- **Multi-Agency Operations**: 85% of major emergencies require multi-agency coordination

### Extensions and Variations

**Advanced Challenges:**
1. **Real-Time Coordination**: Dynamic re-planning as incidents evolve
2. **Communications Integration**: Include communication network constraints
3. **Citizen Evacuation**: Add population movement coordination to emergency response

**Related Problems:**
- Military joint operations planning
- Multi-contractor project coordination
- Hospital surge capacity coordination

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 2 incidents, 3 agencies, simple channeling between 2 views
- **Intermediate**: 3 incidents, 4 agencies, channeling across 4 views (current)
- **Advanced**: 6+ incidents, 8+ agencies, dynamic multi-view coordination

**Implementation Hints:**
- Model each view separately first, then add channeling constraints
- Use auxiliary variables to simplify complex channeling relationships
- Consider using element constraints within channeling for indirect relationships
- Test each channeling constraint independently to ensure correctness

---
