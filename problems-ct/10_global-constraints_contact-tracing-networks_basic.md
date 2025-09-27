### Problem 10: Pandemic Contact Tracing Network Analysis

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Introduction to global constraints, graph-based constraints, connectivity concepts

**🌍 Contemporary Context**: Effective contact tracing remains crucial for pandemic response and public health protection. Digital contact tracing systems must efficiently identify potential exposure networks while maintaining privacy and accuracy. Advanced constraint programming techniques help optimize contact investigation resource allocation and identify critical transmission paths.

**🔍 Problem Scenario**: A public health department needs to analyze a contact network of 8 individuals to determine investigation priorities after a confirmed COVID-19 case. The system must identify connected groups, assign investigation teams, and ensure comprehensive coverage while respecting resource constraints and privacy protocols.

**⚙️ Decision Variables**: 
- `investigation_team[i]` ∈ {1, 2, 3}: which team investigates person i (where i = 1..8)
- `priority_level[i]` ∈ {1, 2, 3}: investigation priority for person i (1=Low, 2=Medium, 3=High)
- `contact_graph[i][j]` ∈ {0, 1}: whether person i had direct contact with person j (given data)

**📋 Constraints**: 
- Each investigation team handles exactly 2-3 people: 2 ≤ count(investigation_team, t) ≤ 3 for t ∈ {1,2,3}
- Connected individuals should be investigated by same team when possible: contact_graph[i][j] = 1 → |investigation_team[i] - investigation_team[j]| ≤ 1
- At least one high-priority case per team: count_per_team(priority_level, 3) ≥ 1 for each team
- Index case (person 1) must be high priority: priority_level[1] = 3
- Direct contacts of high-priority cases must be at least medium priority: contact_graph[i][j] = 1 ∧ priority_level[i] = 3 → priority_level[j] ≥ 2
- **Key CP Techniques**: Use global cardinality constraints for team sizing, element constraints for graph relationships, conditional constraints for priority propagation

**🎯 Objective**: Find any feasible assignment that ensures comprehensive contact investigation coverage

**📊 Sample Instance**: 
- 8 people in contact network, 3 investigation teams
- Contact graph with 10 direct contact relationships
- Team capacity: 2-3 people each
- Priority propagation: high-priority contacts require medium+ priority
- Index case (person 1) starts as high priority

**🤔 Discussion Questions**:
1. How would you model time-based contact windows (e.g., contacts within 48 hours)?
2. What constraints would handle investigation capacity limits over multiple days?
3. How could you extend this to model probabilistic transmission risks?
