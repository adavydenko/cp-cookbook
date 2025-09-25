# Urban Air Quality Sensor Placement (Basic)

## Question Metadata
- **Problem Category**: Graph/Set Cover
- **Question Number**: GRP-018
- **Difficulty Level**: Basic
- **Learning Objective**: Model coverage maximization with budget and equity constraints
- **Related Topics**: Set Cover, Table/Element, GCC, Soft Constraints
- **Estimated Time**: 40 minutes
- **Taga**: [smart-city, sensors, coverage]

---

## 1. Problem Framing

A city wants to place 30 low-cost air quality sensors to cover as many neighborhoods as possible within budget and ensure equitable distribution.

### Scenario: Coverage with cost and fairness

### Given Information:

**[Data/Parameters Section]**
- Candidate locations L with cost cost[l]
- Neighborhoods N; coverage matrix cover[l,n] ∈ {0,1}
- Districts D(n) mapping; min sensors per district minD[d]
- Budget B

### Constraints:

**[Constraint Categories]**
1. **Coverage**: A neighborhood is covered if any chosen location covers it
2. **Budget**: Σ cost[l]·y[l] ≤ B
3. **GCC**: Per-district selection y[l] counts ≥ minD[d]

### Task/Objective:

Maximize covered neighborhoods; secondary objective minimize cost.

## 2. Problem design

### Domain
Binary selection of locations; induced coverage indicators.

### Variable space
- y[l] ∈ {0,1}: select location l
- c[n] ∈ {0,1}: coverage of neighborhood n

### Constraints
- c[n] ≤ Σ_l cover[l,n]·y[l]; c[n] ∈ {0,1}
- Budget and GCC per district

### Objective(s)
Maximize Σ c[n] − ε·Σ cost[l]·y[l].

### Relaxation opptions
Allow small budget exceedance with penalty; allow weighted coverage for vulnerable zones.

## 3. Extra

### Learning Connections
- **Set Cover** formulation
- **GCC** fairness constraints
- **Soft Constraints** for budget/priority

### Industry Relevance
- **Public Health**: Pollution monitoring
- **Equity**: Coverage in all districts
- **Cost**: Budget-limited planning

### Extensions and Variations
- Sensor reliability scenarios
- Redundant coverage requirements
- Mobile sensor redeployment

**Advanced Challenges:**
1. Multi-period placements
2. Maintenance crew routing linkage
3. Calibration interference constraints

**Related Problems:**
- Facility location
- Maximum coverage

## 4. Implementation Notes

**Tools and Technologies:**
- **Recommended**: MiniZinc set cover
- **Alternative**: OR-Tools CP-SAT
- **Extensions**: Equity weights

**Difficulty Scaling:**
- **Beginner**: 15 candidates
- **Intermediate**: 30 candidates
- **Advanced**: 80 candidates
