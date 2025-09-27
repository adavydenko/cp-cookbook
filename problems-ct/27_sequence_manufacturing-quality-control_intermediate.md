# Manufacturing Quality Control Sequence Optimization (Intermediate)

## Question Metadata
- **Problem Category**: Sequence Constraints (Sub-sequence pattern control)
- **Question Number**: SEQ-27
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master sequence constraints for quality control and pattern prevention
- **Related Topics**: Sequence Constraints, Quality Control, Pattern Avoidance
- **Estimated Time**: 45 minutes
- **Tags**: sequence-constraints, quality-control, manufacturing, pattern-avoidance, production-planning

---

## 1. Problem Framing

Manufacturing quality control requires careful sequencing of production batches and quality inspection processes to prevent defective patterns while maintaining efficiency. The challenge is to schedule production sequences that avoid problematic sub-sequences while ensuring adequate quality sampling and maintaining production throughput targets.

### Scenario: Automotive Parts Production Quality Assurance

An automotive parts manufacturer produces critical safety components requiring stringent quality control. The production line must sequence different part types and inspection procedures to prevent quality issues that could arise from specific production patterns, while ensuring compliance with automotive safety standards and maintaining production efficiency.

### Given Information:

**Production Sequence (20-day planning horizon):**
- Part Types: Engine (E), Brake (B), Transmission (T), Suspension (S), Electrical (L)
- Inspection Types: Basic (1), Detailed (2), Stress-Test (3), Full-Audit (4)
- Quality Levels: Standard (A), Enhanced (H), Critical (C)

**Production Requirements:**
- Daily production capacity: 1 part type + 1 inspection level + 1 quality level
- Monthly targets: 6 Engine, 5 Brake, 4 Transmission, 3 Suspension, 2 Electrical parts
- Quality distribution: 60% Standard, 30% Enhanced, 10% Critical

**Prohibited Sequences (Safety Requirements):**
- No more than 2 consecutive Basic inspections (prevents quality drift)
- Engine parts cannot be followed immediately by Brake parts (contamination risk)
- Critical quality level requires Detailed (2) or higher inspection
- No more than 3 consecutive parts of same type (process variability)
- Stress-Test (3) cannot be followed by Basic (1) inspection (equipment recalibration)

**Required Patterns:**
- At least 1 Full-Audit (4) every 5 days
- Critical (C) parts must be preceded by Enhanced (H) or Critical (C) within 2 days
- Every 7-day period must include at least 1 of each part type
- Suspension parts require Stress-Test (3) or Full-Audit (4) inspection

### Constraints:

**Sequence Pattern Constraints**
1. **Forbidden Sub-sequences**: Prevent specific problematic production patterns
2. **Required Patterns**: Ensure mandatory quality and variety sequences
3. **Capacity Limits**: Respect daily production and inspection capabilities

**Quality Assurance Constraints**  
4. **Inspection Matching**: Quality levels must match inspection capabilities
5. **Contamination Prevention**: Avoid part type sequences that risk cross-contamination
6. **Audit Frequency**: Maintain required audit intervals for safety compliance

### Task/Objective:

Design a 20-day production sequence that maximizes quality assurance coverage while meeting all pattern constraints and production targets.

## 2. Problem design

### Domain

Days D = {1, 2, ..., 20}
Part types P = {Engine, Brake, Transmission, Suspension, Electrical}
Inspection levels I = {Basic, Detailed, Stress-Test, Full-Audit}
Quality levels Q = {Standard, Enhanced, Critical}

### Variable space

- `part_sequence[d]` ∈ P: Part type produced on day d
- `inspection_sequence[d]` ∈ I: Inspection type on day d
- `quality_sequence[d]` ∈ Q: Quality level on day d
- `combined_sequence[d]`: Tuple (part_sequence[d], inspection_sequence[d], quality_sequence[d])

### Constraints

1. **Forbidden Sub-sequence Constraints**:
   ```
   sequence(inspection_sequence, {Basic}, 1, 2)  // Max 2 consecutive Basic inspections
   
   sequence(part_sequence, {Engine, Brake}, 0, 0)  // Engine cannot precede Brake directly
   
   sequence(part_sequence, P, 1, 3)  // Max 3 consecutive same part type
   
   sequence(inspection_sequence, {Stress-Test, Basic}, 0, 0)  // Stress-Test cannot precede Basic
   ```

2. **Required Pattern Constraints**:
   ```
   For every 5-day window starting at day d:
   among(inspection_sequence[d:d+4], {Full-Audit}, 1, 5)  // At least 1 Full-Audit per 5 days
   
   For every 7-day window:
   global_cardinality(part_sequence[d:d+6], [(p, [1,7]) for p in P])  // All part types present
   ```

3. **Quality-Inspection Matching**:
   ```
   For each day d:
   (quality_sequence[d] = Critical) → (inspection_sequence[d] ∈ {Detailed, Stress-Test, Full-Audit})
   
   (part_sequence[d] = Suspension) → (inspection_sequence[d] ∈ {Stress-Test, Full-Audit})
   ```

4. **Critical Quality Preparation**:
   ```
   For each day d where quality_sequence[d] = Critical:
   ∃d' ∈ [max(1,d-2), d-1] : quality_sequence[d'] ∈ {Enhanced, Critical}
   ```

5. **Production Targets (20-day period)**:
   ```
   global_cardinality(part_sequence, [(Engine, [6,6]), (Brake, [5,5]), 
                                     (Transmission, [4,4]), (Suspension, [3,3]), 
                                     (Electrical, [2,2])])
   
   global_cardinality(quality_sequence, [(Standard, [12,12]), (Enhanced, [6,6]), (Critical, [2,2])])
   ```

### Objective(s)

Maximize quality coverage score:
```
maximize sum(quality_weight[quality_sequence[d]] * inspection_weight[inspection_sequence[d]] 
             for d in D)

where:
quality_weight = {Standard: 1, Enhanced: 2, Critical: 4}
inspection_weight = {Basic: 1, Detailed: 2, Stress-Test: 3, Full-Audit: 4}
```

### Relaxation options

If infeasible:
1. Allow 3 consecutive Basic inspections in non-critical periods
2. Extend Full-Audit requirement to every 6 days
3. Allow Engine-Brake sequence with Enhanced quality level
4. Reduce 7-day variety requirement to 4 out of 5 part types

## 3. Extra

### Learning Connections

This problem integrates:
- **Sequence Constraints**: Control of forbidden and required sub-sequences
- **Pattern Recognition**: Complex multi-attribute sequence validation
- **Quality Assurance**: Systematic approach to defect prevention through sequencing

### Industry Relevance

Manufacturing sequence planning problems are important because:
- **Product Safety**: Automotive recalls cost manufacturers $1.2B annually due to quality issues
- **Process Control**: Proper sequencing reduces defect rates by up to 35%
- **Compliance**: ISO 9001 and automotive standards require documented quality sequences

### Extensions and Variations

**Advanced Challenges:**
1. **Stochastic Quality**: Include probabilistic defect models based on sequence patterns
2. **Multi-Line Coordination**: Extend to multiple parallel production lines with shared resources
3. **Adaptive Sequencing**: Adjust patterns based on real-time quality feedback

**Related Problems:**
- Pharmaceutical batch scheduling with contamination control
- Food production with allergen management sequences
- Electronics assembly with static discharge prevention

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: 3 part types, 10 days, simple forbidden patterns
- **Intermediate**: 5 part types, 20 days, complex multi-attribute sequences (current)
- **Advanced**: 10+ part types, multi-month planning, dynamic pattern learning

**Implementation Hints:**
- Model each sequence type (part, inspection, quality) separately then combine
- Use sliding window constraints for periodic requirements
- Consider using automata to represent complex forbidden patterns
- Start with hard constraints (safety) before optimizing quality metrics

---
