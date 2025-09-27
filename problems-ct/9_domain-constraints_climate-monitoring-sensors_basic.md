### Problem 9: Climate Monitoring Sensor Network Configuration

**🎯 Learning Tier**: Foundation

**📚 Primary Learning Objectives**: Domain constraints, variable relationships, constraint propagation basics

**🌍 Contemporary Context**: Climate change monitoring requires comprehensive sensor networks to track environmental conditions for early warning systems. Recent extreme weather events highlight the critical need for strategic sensor placement to monitor air quality, temperature, humidity, and other climate indicators for public health and emergency preparedness.

**🔍 Problem Scenario**: An environmental agency is configuring a network of 5 climate monitoring sensors across a region. Each sensor can be set to monitor different parameters with varying sensitivity levels and power consumption. The configuration must balance comprehensive monitoring coverage with power constraints and data transmission requirements.

**⚙️ Decision Variables**: 
- `sensor_type[i]` ∈ {1, 2, 3}: type of monitoring for sensor i (1=Air Quality, 2=Weather, 3=Comprehensive)
- `sensitivity[i]` ∈ {1, 2, 3, 4, 5}: sensitivity level for sensor i (1=Low, 5=High)
- `power_mode[i]` ∈ {1, 2, 3}: power consumption mode (1=Eco, 2=Standard, 3=High Performance)

**📋 Constraints**: 
- At least 2 sensors must monitor air quality: count(sensor_type, 1) + count(sensor_type, 3) ≥ 2
- At least 1 sensor must provide comprehensive monitoring: count(sensor_type, 3) ≥ 1
- High sensitivity (4-5) requires standard or high performance power: sensitivity[i] ≥ 4 → power_mode[i] ≥ 2
- Comprehensive sensors must have at least medium sensitivity: sensor_type[i] = 3 → sensitivity[i] ≥ 3
- Total power consumption must not exceed budget: ∑(power_consumption[i]) ≤ 15
- At least one sensor must be in eco mode for backup: count(power_mode, 1) ≥ 1
- **Key CP Techniques**: Use domain constraints, counting constraints, logical implications, and arithmetic constraints

**🎯 Objective**: Find any feasible configuration that meets monitoring requirements within power budget

**📊 Sample Instance**: 
- 5 sensors, each with type ∈ {1,2,3}, sensitivity ∈ {1,2,3,4,5}, power_mode ∈ {1,2,3}
- Power consumption by mode: Eco=1, Standard=3, High=5 units
- Monitoring requirements: ≥2 air quality, ≥1 comprehensive
- Power budget: total ≤ 15 units
- Performance requirements: high sensitivity needs standard+ power

**🤔 Discussion Questions**:
1. How would you model redundancy requirements for critical monitoring areas?
2. What constraints would handle seasonal configuration changes?
3. How could you incorporate data transmission bandwidth limitations?
