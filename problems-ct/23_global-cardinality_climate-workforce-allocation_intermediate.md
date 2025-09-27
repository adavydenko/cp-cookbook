# Climate Action Workforce Allocation and Skills Distribution (Intermediate)

## Question Metadata
- **Problem Category**: Global Cardinality (Distribution and quota constraints)
- **Question Number**: CARD-23
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master GlobalCardinality constraints for distribution problems and workforce allocation
- **Related Topics**: Global Cardinality, Workforce Planning, Skills Distribution
- **Estimated Time**: 45 minutes
- **Tags**: global-cardinality, workforce-allocation, climate-action, skills-distribution, quota-management

---

## 1. Problem Framing

Climate action initiatives require strategic workforce allocation across diverse green energy projects while ensuring balanced skill distribution and equitable opportunity access. The challenge is to assign workers to projects while maintaining specific skill quotas, geographic distribution requirements, and experience level balances across all climate initiatives.

### Scenario: Green New Deal Workforce Deployment

A federal climate action agency is deploying 200 skilled workers across 8 major green infrastructure projects nationwide. Each project requires specific skill mixes, and the agency must ensure equitable distribution of experience levels, geographic representation, and career development opportunities while meeting all project staffing requirements.

### Given Information:

**Green Infrastructure Projects:**
- P1: Solar Farm Installation (Texas) - 30 workers needed
- P2: Wind Turbine Manufacturing (Iowa) - 25 workers needed
- P3: Grid Modernization (California) - 35 workers needed
- P4: Electric Bus Fleet (New York) - 20 workers needed
- P5: Geothermal Development (Nevada) - 15 workers needed
- P6: Energy Storage Facility (Arizona) - 25 workers needed
- P7: Green Building Retrofit (Illinois) - 30 workers needed
- P8: Carbon Capture Research (Louisiana) - 20 workers needed

**Worker Pool Composition:**
- 200 total workers with diverse backgrounds
- Skill Categories: Electrical (60), Mechanical (50), Software (30), Construction (40), Research (20)
- Experience Levels: Senior (40), Mid-level (80), Junior (80)
- Geographic Preferences: West (70), Central (60), East (70)
- Union Status: Union (120), Non-union (80)

**Distribution Requirements:**
- Each project needs balanced experience levels
- Skill distribution must match project technical requirements
- Geographic preferences should be respected when possible
- Union representation requirements vary by state

### Constraints:

**Cardinality Distribution Constraints**
1. **Experience Level Quotas**: Each project must have 15-25% senior, 30-50% mid-level, 25-55% junior workers
2. **Skill Requirements**: Specific skill count requirements per project
3. **Geographic Balance**: Prefer local/regional worker assignments to reduce relocation

**Fairness and Equity Constraints**
4. **Union Representation**: Projects in union states require 70%+ union workers
5. **Career Development**: Junior workers must be paired with seniors (mentorship ratios)
6. **Opportunity Distribution**: No worker assigned to project duration > 18 months without rotation option

### Task/Objective:

Assign workers to projects to maximize skill-project matching while satisfying all distribution quotas and equity requirements.

## 2. Problem design

### Domain

Worker set W = {w1, w2, ..., w200}
Project set P = {P1, P2, P3, P4, P5, P6, P7, P8}
Skill categories K = {Electrical, Mechanical, Software, Construction, Research}
Experience levels E = {Senior, Mid-level, Junior}
Regions R = {West, Central, East}

### Variable space

- `assignment[w]` ∈ P ∪ {Unassigned}: Project assigned to worker w
- `project_skills[p][k]` ∈ [0, project_size[p]]: Count of workers with skill k on project p
- `project_experience[p][e]` ∈ [0, project_size[p]]: Count of workers with experience e on project p
- `project_region[p][r]` ∈ [0, project_size[p]]: Count of workers from region r on project p

### Constraints

1. **Project Staffing Requirements**:
   ```
   For each project p:
   global_cardinality(assignment, [(p, project_size[p])])
   ```

2. **Experience Level Distribution**:
   ```
   For each project p:
   global_cardinality([experience[w] for w where assignment[w] = p],
                      [(Senior, [0.15*size[p], 0.25*size[p]]),
                       (Mid-level, [0.30*size[p], 0.50*size[p]]), 
                       (Junior, [0.25*size[p], 0.55*size[p]])])
   ```

3. **Skill Requirements per Project**:
   ```
   P1 (Solar): Electrical[15-20], Construction[8-12]
   P2 (Wind): Mechanical[12-18], Electrical[5-10]
   P3 (Grid): Software[15-20], Electrical[10-15]
   P4 (Buses): Mechanical[8-12], Software[6-10]
   P5 (Geothermal): Research[5-8], Mechanical[6-10]
   P6 (Storage): Electrical[10-15], Software[8-12]
   P7 (Retrofit): Construction[15-20], Electrical[8-12]
   P8 (Carbon): Research[8-12], Software[6-10]
   
   For each project p and skill k:
   global_cardinality([skill[w] for w where assignment[w] = p],
                      [(k, [min_req[p][k], max_req[p][k]])])
   ```

4. **Union Representation Requirements**:
   ```
   For projects in union states {P1, P2, P7, P8}:
   count([w for w where assignment[w] = p and union_status[w] = Union]) ≥ 0.7 * project_size[p]
   ```

5. **Mentorship Requirements**:
   ```
   For each project p:
   count([w for w where assignment[w] = p and experience[w] = Junior]) ≤ 
   2 * count([w for w where assignment[w] = p and experience[w] = Senior])
   ```

### Objective(s)

Maximize assignment satisfaction score:
```
maximize sum(geographic_preference_bonus[w] + skill_match_bonus[w] + career_development_bonus[w] 
             for w in W where assignment[w] ≠ Unassigned)
```

### Relaxation options

If infeasible:
1. Relax experience level quotas by ±5%
2. Allow skill requirements to vary by ±2 workers
3. Reduce union representation requirement to 60%
4. Allow some workers to remain unassigned

## 3. Extra

### Learning Connections

This problem integrates:
- **Global Cardinality Constraints**: Multi-dimensional distribution requirements
- **Quota Management**: Hard and soft limits on categorical distributions
- **Fairness Constraints**: Equity considerations in workforce allocation

### Industry Relevance

Workforce allocation problems are important because:
- **Climate Goals**: Green energy transition requires 15+ million new jobs by 2030
- **Skills Development**: Proper mentorship ratios ensure knowledge transfer and career growth
- **Equity**: Fair geographic and demographic distribution prevents regional skill gaps

### Extensions and Variations

**Advanced Challenges:**
1. **Multi-Period Rotation**: Extend to quarterly worker rotation across projects
2. **Skills Development**: Include training programs that modify worker skill categories over time
3. **Dynamic Project Scaling**: Handle projects that grow/shrink based on funding and progress

**Related Problems:**
- Medical resident rotation scheduling
- Military personnel assignment
- Corporate team formation optimization

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 50 workers, 4 projects, 2 skill types
- **Intermediate**: 200 workers, 8 projects, 5 skill types (current)
- **Advanced**: 500+ workers, 15+ projects, complex multi-period constraints

**Implementation Hints:**
- Use separate global_cardinality constraints for each distribution requirement
- Model skill and experience as separate attributes with independent cardinality constraints
- Consider preprocessing to identify infeasible cardinality combinations
- Use lexicographic optimization: first satisfy hard quotas, then optimize preferences

---
