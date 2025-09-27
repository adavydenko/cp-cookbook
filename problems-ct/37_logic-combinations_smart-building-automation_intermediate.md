# Smart Building Automation with Complex Logic Combinations (Intermediate)

## Question Metadata
- **Problem Category**: Logic Combinations (Complex logical constraint modeling)
- **Question Number**: LOGIC-37
- **Difficulty Level**: Intermediate
- **Learning Objective**: Master complex logical combinations and boolean constraint modeling
- **Related Topics**: Boolean Logic, Smart Buildings, Automation Systems
- **Estimated Time**: 50 minutes
- **Tags**: logic-combinations, smart-buildings, automation, boolean-constraints, complex-logic

---

## 1. Problem Framing

Smart building automation requires sophisticated logical control systems that combine multiple sensor inputs, occupancy patterns, energy constraints, and safety requirements using complex boolean logic. The challenge is to model intricate logical relationships between building systems while optimizing for energy efficiency, occupant comfort, and operational safety.

### Scenario: Intelligent Office Building Energy Management System

A 20-floor smart office building uses an integrated automation system controlling HVAC, lighting, security, and elevator systems. The system must coordinate hundreds of sensors and actuators using complex logical rules that consider occupancy patterns, energy prices, weather conditions, security states, and equipment maintenance schedules while ensuring optimal building performance.

### Given Information:

**Building Systems:**
- HVAC Zones: 40 zones (2 per floor × 20 floors)
- Lighting Circuits: 80 circuits (4 per floor × 20 floors)  
- Security Sensors: 60 motion/access sensors
- Elevator Banks: 4 elevator groups
- Energy Systems: Solar panels, battery storage, grid connection

**Sensor Inputs:**
- Occupancy: Motion sensors, badge readers, calendar integration
- Environmental: Temperature, humidity, CO2, light levels
- Energy: Solar generation, battery state, grid prices
- Safety: Fire alarms, emergency systems, equipment status

**Control Logic Requirements:**
```
HVAC Logic:
- Zone active IF (occupied OR scheduled_occupancy) AND NOT (maintenance_mode OR fire_alarm)
- Temperature setpoint = comfort_temp IF occupied ELSE setback_temp
- Fan speed = HIGH IF (CO2 > threshold OR temp_deviation > 3°F) ELSE LOW

Lighting Logic:  
- Lights ON IF (occupied AND daylight < threshold) OR security_mode
- Dimming level = function(daylight_level, occupancy_type, time_of_day)
- Emergency lighting = ON IF fire_alarm OR power_failure

Security Logic:
- Armed IF (after_hours AND no_occupancy) OR explicit_security_command
- Access_granted IF (valid_badge AND authorized_zone AND NOT lockdown)
- Alarm = motion_detected AND armed AND NOT maintenance_override

Energy Logic:
- Battery_charge IF solar_generation > building_load AND battery < 80%
- Grid_purchase IF (building_load > solar_generation + battery_output) AND grid_price < peak_rate
- Load_shedding IF grid_price > critical_rate OR grid_emergency
```

### Constraints:

**Safety and Compliance Logic**
1. **Emergency Override**: Fire safety systems override all other logic
2. **Equipment Protection**: Prevent system conflicts that could damage equipment
3. **Energy Limits**: Respect electrical capacity and battery limitations

**Operational Logic Combinations**
4. **Multi-System Coordination**: HVAC, lighting, and security must coordinate
5. **Occupancy-Based Control**: Complex occupancy detection from multiple sensors
6. **Time-Based Logic**: Different rules for business hours vs after-hours

### Task/Objective:

Design building automation logic to minimize energy consumption while ensuring occupant comfort, safety compliance, and system reliability using complex logical constraint combinations.

## 2. Problem design

### Domain

HVAC zones H = {H1, H2, ..., H40}
Lighting circuits L = {L1, L2, ..., L80}
Security sensors S = {S1, S2, ..., S60}
Time periods T = {Business_Hours, After_Hours, Weekend, Holiday}
System states = {Active, Standby, Maintenance, Emergency}

### Variable space

- `hvac_active[h][t]` ∈ {0, 1}: HVAC zone h active during period t
- `lights_on[l][t]` ∈ {0, 1}: Lighting circuit l on during period t
- `security_armed[s][t]` ∈ {0, 1}: Security sensor s armed during period t
- `occupancy_detected[z][t]` ∈ {0, 1}: Occupancy in zone z during period t
- `energy_mode[t]` ∈ {Efficient, Standard, Peak_Shaving}: Energy operation mode

### Constraints

1. **HVAC Logic Combinations**:
   ```
   For each HVAC zone h and time period t:
   hvac_active[h][t] ↔ ((occupancy_detected[zone[h]][t] ∨ scheduled_occupancy[h][t]) ∧ 
                        ¬maintenance_mode[h][t] ∧ ¬fire_alarm[t])
   
   Temperature control logic:
   (hvac_active[h][t] ∧ occupancy_detected[zone[h]][t]) → comfort_setpoint[h][t]
   (hvac_active[h][t] ∧ ¬occupancy_detected[zone[h]][t]) → setback_setpoint[h][t]
   
   Fan speed logic:
   high_fan[h][t] ↔ ((co2_level[h][t] > co2_threshold) ∨ 
                     (temp_deviation[h][t] > 3))
   ```

2. **Lighting Logic Combinations**:
   ```
   For each lighting circuit l and time period t:
   lights_on[l][t] ↔ ((occupancy_detected[zone[l]][t] ∧ daylight_level[l][t] < daylight_threshold) ∨
                      security_mode[t] ∨ emergency_lighting_required[t])
   
   Dimming control logic:
   dim_level[l][t] = function(daylight_level[l][t], occupancy_type[zone[l]][t], time_of_day[t])
   
   Emergency lighting override:
   (fire_alarm[t] ∨ power_failure[t]) → emergency_lighting[l][t]
   ```

3. **Security Logic Combinations**:
   ```
   For each security sensor s and time period t:
   security_armed[s][t] ↔ ((t ∈ {After_Hours, Weekend, Holiday} ∧ 
                           ¬occupancy_detected[zone[s]][t]) ∨
                          explicit_security_command[s][t])
   
   Access control logic:
   access_granted[entrance][t] ↔ (valid_badge[entrance][t] ∧ 
                                 authorized_zone[badge_holder][zone[entrance]] ∧
                                 ¬lockdown_mode[t])
   
   Alarm activation logic:
   alarm_active[s][t] ↔ (motion_detected[s][t] ∧ security_armed[s][t] ∧ 
                        ¬maintenance_override[s][t])
   ```

4. **Energy System Logic Combinations**:
   ```
   Battery charging logic:
   battery_charge[t] ↔ (solar_generation[t] > building_load[t] ∧ 
                       battery_level[t] < 80 ∧ ¬grid_emergency[t])
   
   Grid purchase logic:
   grid_purchase[t] ↔ ((building_load[t] > (solar_generation[t] + battery_output[t])) ∧
                      (grid_price[t] < peak_rate ∨ battery_level[t] < 20))
   
   Load shedding logic:
   load_shedding[t] ↔ (grid_price[t] > critical_rate ∨ grid_emergency[t] ∨
                      (building_load[t] > electrical_capacity ∧ battery_level[t] < 10))
   ```

5. **Multi-System Coordination Logic**:
   ```
   Energy mode coordination:
   (energy_mode[t] = Peak_Shaving) → (∑hvac_active[h][t] ≤ 0.7 * total_hvac_zones ∧
                                     ∑lights_on[l][t] ≤ 0.8 * total_lighting_circuits)
   
   Equipment conflict prevention:
   (maintenance_mode[system][t] ∧ maintenance_mode[dependent_system][t]) → 
   emergency_backup[dependent_system][t]
   
   Fire safety override:
   fire_alarm[t] → (∀h: hvac_active[h][t] = fire_mode_hvac[h] ∧
                   ∀l: lights_on[l][t] = emergency_lighting[l] ∧
                   ∀s: security_armed[s][t] = 0)
   ```

### Objective(s)

Minimize total building operational cost:
```
minimize sum(energy_cost[t] + comfort_penalty[t] + maintenance_cost[t] for t in T)

where:
energy_cost[t] = hvac_energy[t] + lighting_energy[t] + other_systems[t]
comfort_penalty[t] = sum(occupant_discomfort[z][t] for z in zones)
maintenance_cost[t] = sum(equipment_wear[system][t] for system in building_systems)
```

### Relaxation options

If infeasible:
1. Allow temporary comfort violations during peak energy price periods
2. Permit manual override of automated systems during conflicts
3. Relax security requirements during maintenance windows
4. Allow battery usage below 10% in emergency situations

## 3. Extra

### Learning Connections

This problem integrates:
- **Boolean Logic**: Complex AND, OR, NOT combinations in constraint modeling
- **Conditional Logic**: If-then relationships between sensors and actuators
- **System Integration**: Coordinating multiple subsystems with logical dependencies

### Industry Relevance

Smart building logic problems are important because:
- **Energy Efficiency**: Intelligent control can reduce building energy consumption by 30-50%
- **Operational Cost**: Automated systems reduce maintenance and operational expenses
- **Occupant Satisfaction**: Proper logic ensures comfort while maintaining efficiency

### Extensions and Variations

**Advanced Challenges:**
1. **Machine Learning Integration**: Adaptive logic based on occupancy pattern learning
2. **Predictive Control**: Anticipatory system activation based on weather and schedule forecasts
3. **Fault Detection**: Logic systems that identify and respond to equipment failures

**Related Problems:**
- Industrial process control with safety interlocks
- Transportation signal coordination with complex timing logic
- Data center automation with thermal and power management

## 4. Implementation Notes

**Difficulty Scaling:**
- **Beginner**: Single system (HVAC only), simple boolean logic, 5 zones
- **Intermediate**: Multiple systems, complex logic combinations, 40+ zones (current)
- **Advanced**: Building-wide integration, predictive logic, fault tolerance

**Implementation Hints:**
- Start with individual system logic before combining systems
- Use truth tables to verify complex boolean expressions
- Model safety overrides as highest priority constraints
- Consider using auxiliary boolean variables to simplify complex expressions

---
