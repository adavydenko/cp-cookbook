# Cybersecurity Incident Response Team Assignment (Intermediate)

## Question Metadata
- **Problem Category**: Assignment (Bipartite matching with constraints)
- **Question Number**: ASSIGN-14
- **Difficulty Level**: Intermediate  
- **Learning Objective**: Master assignment problems with matching constraints and preferences
- **Related Topics**: Bipartite Matching, Assignment Problems, Cybersecurity Operations
- **Estimated Time**: 45 minutes
- **Tags**: assignment, matching, cybersecurity, incident-response, skill-matching

---

## 1. Problem Framing

Cybersecurity incident response requires rapid assignment of specialized analysts to security incidents based on skill sets, availability, and incident severity. The challenge is to optimally match analysts to incidents while balancing workload, expertise requirements, and response time objectives.

### Scenario: Enterprise SOC Incident Response Coordination

A Security Operations Center (SOC) is managing 8 concurrent cybersecurity incidents that require immediate attention from 6 available security analysts. Each incident has different severity levels, required skill sets, and estimated resolution times. Analysts have varying expertise areas, current workload, and availability windows that must be considered for optimal assignment.

### Given Information:

**Security Incidents:**
- I1: Phishing Campaign (Severity: High, Skills: Email Security, Duration: 4h)
- I2: Malware Detection (Severity: Critical, Skills: Malware Analysis, Duration: 6h)  
- I3: Data Breach Investigation (Severity: Critical, Skills: Digital Forensics, Duration: 8h)
- I4: DDoS Attack (Severity: Medium, Skills: Network Security, Duration: 3h)
- I5: Insider Threat Alert (Severity: High, Skills: Behavioral Analysis, Duration: 5h)
- I6: Vulnerability Exploitation (Severity: High, Skills: Penetration Testing, Duration: 4h)
- I7: Cloud Security Breach (Severity: Medium, Skills: Cloud Security, Duration: 3h)
- I8: Mobile Device Compromise (Severity: Low, Skills: Mobile Security, Duration: 2h)

**Security Analysts:**
- A1: Senior Analyst (Skills: Email Security, Digital Forensics; Max Load: 8h)
- A2: Malware Specialist (Skills: Malware Analysis, Network Security; Max Load: 6h)
- A3: Forensics Expert (Skills: Digital Forensics, Behavioral Analysis; Max Load: 10h)
- A4: Network Specialist (Skills: Network Security, Penetration Testing; Max Load: 6h)
- A5: Cloud Expert (Skills: Cloud Security, Mobile Security; Max Load: 8h)
- A6: Junior Analyst (Skills: Email Security, Mobile Security; Max Load: 4h)

### Constraints:

**Assignment Constraints**
1. **Skill Matching**: Each incident must be assigned to an analyst with required skills
2. **Workload Limits**: No analyst can exceed their maximum workload capacity
3. **Critical Priority**: Critical incidents (I2, I3) must be assigned to senior analysts (A1, A3)

**Coverage Constraints**  
4. **Complete Assignment**: Every incident must be assigned to exactly one analyst
5. **Analyst Utilization**: Each analyst can handle multiple incidents within their capacity
6. **Load Balancing**: Workload should be distributed as evenly as possible

### Task/Objective:

Assign incidents to analysts to minimize total response time while ensuring all skill requirements and capacity constraints are satisfied.

## 2. Problem design

### Domain

Incident set I = {I1, I2, I3, I4, I5, I6, I7, I8}
Analyst set A = {A1, A2, A3, A4, A5, A6}
Skill set S = {Email Security, Malware Analysis, Digital Forensics, Network Security, Behavioral Analysis, Penetration Testing, Cloud Security, Mobile Security}

### Variable space

- `assignment[i]` ∈ A: Analyst assigned to incident i
- `total_load[a]` ∈ [0, max_load[a]]: Total workload for analyst a
- `response_time[i]` ∈ [1, 24]: Hours to resolve incident i

### Constraints

1. **Skill Matching Constraints**:
   ```
   For each incident i with required skill s:
   assignment[i] = a → a has skill s
   ```

2. **Capacity Constraints**:
   ```
   For each analyst a:
   sum(duration[i] for i where assignment[i] = a) ≤ max_load[a]
   ```

3. **Priority Constraints**:
   ```
   assignment[I2] ∈ {A1, A3}  // Critical incidents to senior analysts
   assignment[I3] ∈ {A1, A3}
   ```

4. **Complete Assignment**:
   ```
   For each incident i:
   assignment[i] ∈ A  // Every incident assigned
   ```

5. **Load Calculation**:
   ```
   For each analyst a:
   total_load[a] = sum(duration[i] for i where assignment[i] = a)
   ```

### Objective(s)

Minimize weighted response time:
```
minimize sum(severity_weight[i] * duration[i] for i in I)
where severity_weight = {Critical: 3, High: 2, Medium: 1.5, Low: 1}
```

### Relaxation options

If infeasible:
1. Allow analysts to work overtime (increase max_load by 25%)
2. Relax skill requirements for Low severity incidents
3. Allow incident splitting between multiple analysts
4. Bring in external consultants with flexible skills

## 3. Extra

### Learning Connections

This problem integrates:
- **Assignment Problems**: One-to-one and one-to-many mappings
- **Constraint Satisfaction**: Skill matching and capacity constraints  
- **Optimization**: Weighted objective functions with priorities

### Industry Relevance

Cybersecurity assignment problems are important because:
- **Incident Response Time**: Faster response reduces damage and recovery costs
- **Skill Utilization**: Proper matching ensures effective incident resolution
- **Resource Optimization**: Balanced workload prevents analyst burnout and maintains quality

### Extensions and Variations

**Advanced Challenges:**
1. **Dynamic Incident Arrival**: Handle new incidents arriving during ongoing response
2. **Multi-Shift Scheduling**: Extend assignment across 24/7 operations with shift changes
3. **Training Requirements**: Include skill development constraints for junior analysts

**Related Problems:**
- Medical staff scheduling in hospitals
- Technical support ticket assignment
- Project team formation optimization

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 4 incidents, 3 analysts, simple skill matching
- **Intermediate**: 8 incidents, 6 analysts, capacity and priority constraints (current)
- **Advanced**: 15+ incidents, 10+ analysts, dynamic arrivals, multiple shifts

**Implementation Hints:**
- Create skill compatibility matrix first to identify feasible assignments
- Use global cardinality constraints to model analyst capacity limits
- Consider using weighted bipartite matching algorithms for efficiency
- Start with critical incidents and work down by priority

---
