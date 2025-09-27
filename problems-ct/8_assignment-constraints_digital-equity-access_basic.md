### Problem 8: Digital Equity Internet Access Point Assignment

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Assignment constraints, coverage problems, fairness constraints

**🌍 Contemporary Context**: The digital divide has become a critical social equity issue, with over 20% of rural Americans lacking reliable broadband access. Community internet access points and public Wi-Fi initiatives are essential for ensuring equal access to education, healthcare, and economic opportunities, particularly highlighted during remote learning and telehealth expansion.

**🔍 Problem Scenario**: A municipality is establishing 4 public internet access points to serve 7 underserved neighborhoods. Each access point has limited capacity and coverage range, and the city wants to ensure equitable access while maximizing coverage. Some neighborhoods have critical needs (schools, senior centers) that must be prioritized in the assignment.

**⚙️ Decision Variables**: 
- `assigned_to[i]` ∈ {1, 2, 3, 4}: which access point serves neighborhood i (where i = 1..7)
- `is_covered[i]` ∈ {0, 1}: whether neighborhood i receives adequate service
- Domain represents the 4 available access points

**📋 Constraints**: 
- Each access point can serve at most 2 neighborhoods (capacity constraint)
- Critical neighborhoods 2 and 5 (school districts) must be covered: is_covered[2] = 1, is_covered[5] = 1
- If neighborhood is assigned to an access point, it must be covered: assigned_to[i] ≠ ∅ → is_covered[i] = 1
- Geographic constraint: neighborhoods 1, 2, 3 can only be served by access points 1, 2
- Geographic constraint: neighborhoods 4, 5, 6, 7 can only be served by access points 2, 3, 4
- At least 5 neighborhoods must be covered: ∑(is_covered[i]) ≥ 5
- **Key CP Techniques**: Use assignment constraints with capacity limits, logical implications for coverage

**🎯 Objective**: Maximize total neighborhoods covered: maximize ∑(is_covered[i])

**📊 Sample Instance**: 
- 7 neighborhoods, 4 access points, max 2 neighborhoods per access point
- Critical coverage: neighborhoods 2, 5 must be covered
- Geographic zones: N1,N2,N3 ↔ AP1,AP2 and N4,N5,N6,N7 ↔ AP2,AP3,AP4
- Minimum coverage: at least 5 of 7 neighborhoods
- Goal: maximize total coverage

**🤔 Discussion Questions**:
1. How would you model different bandwidth requirements for various neighborhood types?
2. What constraints would handle redundant coverage for critical areas?
3. How could you incorporate cost differences between access point locations?
