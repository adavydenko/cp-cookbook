# Student's Guide: Constraint Programming Problem Collection

## How to Use This Collection

This guide will help you navigate the **206 constraint programming problems** in this collection and use them effectively for learning CP concepts, completing assignments, and preparing for exams.

## Problem Collections Overview

### **General Problems (problems_g/)** - 126 Problems
Traditional CP problems covering all major constraint families:
- **Scheduling**: Exam timetabling, telemedicine, aircraft maintenance
- **Assignment**: Secret santa, course allocation, portfolio optimization  
- **Routing**: TSP variants, drone delivery, school bus routing
- **Packing**: Palletization, container loading, seat allocation
- **Logic**: Sudoku, cryptarithmetic, puzzle generation

### **Contemporary Problems (problems-ct/)** - 80 Problems
Modern problems addressing current global challenges:
- **Pandemic Response**: COVID testing, vaccine distribution, telemedicine
- **Climate Action**: Renewable energy, workforce allocation, infrastructure
- **Digital Transformation**: Cybersecurity, remote work, smart cities
- **Supply Chain**: Semiconductor allocation, food security, logistics
- **Research Frontier**: Quantum computing, AI, consciousness, space exploration (10 problems)

## Enhanced Learning Resources

This collection includes comprehensive educational materials to support your learning:

### **📚 Core Documentation**
- **[Building Blocks Guide](docs/building-blocks/README.md)**: Essential CP patterns and modeling techniques
- **[Basic Concepts](docs/building-blocks/basic-concepts.md)**: Foundation concepts with manual vs framework comparison
- **[Advanced Techniques](docs/advanced-techniques/README.md)**: Dynamic CP, large-scale optimization
- **[Common Patterns](docs/patterns/README.md)**: Reusable modeling patterns and templates
- **[Practical Examples](docs/examples/README.md)**: Complete implementations with detailed explanations

### **🔍 Why Use CP Frameworks?**
**Essential Reading**: The [Basic Concepts Guide](docs/building-blocks/basic-concepts.md) includes a powerful demonstration comparing manual backtracking with CP frameworks:

- **Manual Sudoku Solver**: 80+ lines of explicit constraint checking, basic search
- **CP Framework Version**: 20 clean lines with automatic optimization
- **Key Insight**: Frameworks handle complexity so you can focus on problem modeling

**💡 Start Here**: Read this comparison first to understand why CP frameworks are essential!

## Learning Paths by Skill Level

### **Beginner Path** (First 6 weeks)
**Goal**: Master basic CSP concepts and simple constraint families

**Week 1-2: Basic CSP Concepts**
- `problems-ct/1_basic-csp_covid-testing-centers_basic.md` (30 min)
- `problems-ct/2_variable-domains_vaccine-distribution_basic.md` (35 min)
- `problems-ct/3_alldifferent_remote-work-assignment_basic.md` (40 min)

**Week 3-4: Simple Scheduling**
- `problems_g/002_scheduling_telemedicine-timezones_basic.md` (45 min)
- `problems-ct/7_basic-scheduling_smart-waste-collection_basic.md` (40 min)

**Week 5-6: Assignment Problems**
- `problems_g/113_assignment_secret-santa-no-repeats_basic.md` (40 min)
- `problems-ct/8_assignment-constraints_digital-equity-access_basic.md` (35 min)

### **Intermediate Path** (Weeks 7-12)
**Goal**: Master core constraint families and optimization

**Week 7-8: Advanced Scheduling**
- `problems_g/003_scheduling_exam-timetabling_intermediate.md` (60 min)
- `problems-ct/11_cumulative_hospital-resource-scheduling_intermediate.md` (50 min)

**Week 9-10: Routing and Sequencing**
- `problems_g/099_routing_tsp-time-windows-consolidation_intermediate.md` (75 min)
- `problems-ct/15_routing_vaccine-cold-chain-delivery_intermediate.md` (60 min)

**Week 11-12: Multi-Objective Optimization**
- `problems-ct/19_multi-objective_smart-traffic-optimization_intermediate.md` (65 min)
- `problems-ct/23_global-cardinality_climate-workforce-allocation_intermediate.md` (45 min)

### **Advanced Path** (Weeks 13-16)
**Goal**: Tackle complex real-world problems

**Week 13-14: Complex Integration**
- `problems-ct/40_complex-domains_integrated-healthcare-systems_intermediate.md` (70 min)
- `problems-ct/41_complex-integration_smart-city-infrastructure_advanced.md` (90 min)

**Week 15-16: Research Applications**
- `problems-ct/45_real-time_emergency-services-coordination_advanced.md` (90 min)
- `problems-ct/57_energy_grid-resilience-renewable-integration_advanced.md` (85 min)
- `problems-ct/71_quantum-enhanced_hybrid-quantum-classical-optimization_research.md` (120 min)

**Research Frontier (Graduate Level):**
- `problems-ct/72_ai-native_neural-constraint-solving_research.md` (130 min)
- `problems-ct/76_consciousness_cognitive-architecture-optimization_research.md` (140 min)
- `problems-ct/80_universal-constraint-frameworks_meta-constraint-programming_research.md` (150 min)

## How to Approach Each Problem

Each problem is structured in **three parts that serve as intermediate results** for problem-solving:

### **Part 1: Problem Framing** - Problem Formulation
**What it contains**: Real-world scenario, given information, constraints, objectives
**Intermediate Result**: Complete problem understanding
**What you can do**: Start modeling immediately after reading this section

### **Part 2: Problem Design** - Mathematical Foundation  
**What it contains**: Domain definition, variable space, constraint formulations, objectives
**Intermediate Result**: Complete mathematical model ready for implementation
**What you can do**: Start coding immediately after this section

### **Part 3: Extra Parts and Hints** - Extension and Implementation Guidance
**What it contains**: Learning connections, industry relevance, extensions, implementation notes
**Intermediate Result**: Implementation roadmap and extension possibilities
**What you can do**: Implement solutions and explore variations

## Step-by-Step Problem-Solving Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    STUDENT LEARNING WORKFLOW                     │
└─────────────────────────────────────────────────────────────────┘

Step 1: Problem Formulation (Part 1) - 10-15 minutes
┌─────────────────────────────────────────────────────────────────┐
│  📖 Read Scenario  →  🎯 Identify Goals  →  📋 Note Constraints │
│                                                               │
│  ✅ Intermediate Result: Complete Problem Understanding       │
│  🚀 Next: Start modeling without additional information       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 2: Mathematical Design (Part 2) - 15-20 minutes
┌─────────────────────────────────────────────────────────────────┐
│  🔢 Review Variables  →  📐 Study Domains  →  ⚖️ Check Constraints │
│                                                               │
│  ✅ Intermediate Result: Complete Mathematical Model         │
│  🚀 Next: Start implementation immediately                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 3: Choose Your Tools
┌─────────────────────────────────────────────────────────────────┐
│  🟢 Beginners: MiniZinc    🟡 Intermediate: OR-Tools    🔴 Advanced: Gecode │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 4: Implementation (Part 3) - 20-60 minutes
┌─────────────────────────────────────────────────────────────────┐
│  💡 Use Hints  →  💻 Code  →  🧪 Test  →  🔄 Extend            │
│                                                               │
│  ✅ Intermediate Result: Working Solution with Extensions    │
│  🚀 Next: Tackle related problems independently              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 5: Reflect and Learn - 15-30 minutes
┌─────────────────────────────────────────────────────────────────┐
│  ✅ Check Feasibility  →  📊 Analyze Results  →  🔗 Connect Concepts │
└─────────────────────────────────────────────────────────────────┘
```

### **Step 1: Problem Formulation (Part 1)**
- **Read the scenario**: Understand the real-world context
- **Identify the goal**: What are you trying to achieve?
- **Note the constraints**: What limitations must be satisfied?
- **Intermediate Result**: Complete problem understanding
- **Next Step**: You can start modeling without additional information

### **Step 2: Mathematical Design (Part 2)**
- **Review variables**: What decisions need to be made?
- **Understand domains**: What values can variables take?
- **Study constraints**: What relationships must be satisfied?
- **Check objectives**: What are you optimizing?
- **Intermediate Result**: Complete mathematical model
- **Next Step**: You can start implementation immediately

### **Step 3: Choose Your Tools**
- **Beginners**: Start with MiniZinc (easiest to learn)
- **Intermediate**: Try OR-Tools CP-SAT (good Python integration)
- **Advanced**: Explore Gecode or Choco (high performance)

### **Step 4: Implementation and Extension (Part 3)**
- **Use implementation hints**: Guide your coding approach
- **Model the problem**: Translate constraints to code
- **Set parameters**: Use the provided data
- **Run the solver**: Get a solution
- **Explore extensions**: Try variations and modifications
- **Intermediate Result**: Working solution with extensions

### **Step 5: Reflect and Learn**
- **Check feasibility**: Does the solution make sense?
- **Analyze results**: Interpret the solution
- **Connect concepts**: How does this relate to other problems?
- **Explore variations**: What if constraints change?

## Study Strategies by Course Type

### **For Homework Assignments**

**Time Management:**
- **Basic problems**: 30-45 minutes each
- **Intermediate problems**: 60-90 minutes each  
- **Advanced problems**: 2-3 hours each

**Problem Selection:**
- Choose problems matching your current topic
- Start with easier problems to build confidence
- Use "Estimated Time" to plan your schedule

**Study Process Using Intermediate Results:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    HOMEWORK STUDY PROCESS                       │
└─────────────────────────────────────────────────────────────────┘

Part 1: Problem Formulation (10-15 min)
┌─────────────────────────────────────────────────────────────────┐
│  📖 Read Scenario  →  🎯 Identify Goals  →  📋 Note Constraints │
│                                                               │
│  ✅ Intermediate Result: Complete Problem Understanding       │
│  ❓ Check: Can you explain the problem in your own words?     │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Part 2: Mathematical Design (15-20 min)
┌─────────────────────────────────────────────────────────────────┐
│  🔢 Review Variables  →  📐 Study Domains  →  ⚖️ Check Constraints │
│                                                               │
│  ✅ Intermediate Result: Complete Mathematical Model         │
│  ❓ Check: Can you identify all variables and constraints?   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Part 3: Implementation (20-60 min)
┌─────────────────────────────────────────────────────────────────┐
│  💡 Use Hints  →  💻 Code  →  🧪 Test  →  ✅ Verify            │
│                                                               │
│  ✅ Intermediate Result: Working Solution                    │
│  ❓ Check: Does your solution make sense?                     │
└─────────────────────────────────────────────────────────────────┘
```

**Benefits of This Approach:**
- **Clear milestones**: You know exactly what to achieve at each step
- **Flexible learning**: You can stop and resume at any intermediate result
- **Self-assessment**: You can evaluate your understanding at each stage
- **Efficient learning**: You don't waste time on unnecessary steps

### **For Exam Preparation**

**Problem Categories to Review:**
- **Scheduling**: `problems_g/002, 003, 071, 077`
- **Assignment**: `problems_g/113, 123`, `problems-ct/8, 14`
- **Routing**: `problems_g/099`, `problems-ct/15, 24`
- **Optimization**: `problems-ct/19, 42`, `problems_g/100`

**Study Techniques:**
- **Practice modeling**: Focus on constraint formulation
- **Time yourself**: Use estimated times as benchmarks
- **Review solutions**: Understand why constraints are needed
- **Connect concepts**: See how different constraint families work together

### **For Final Projects**

**Project Selection:**
- Choose advanced problems-ct/ problems for contemporary relevance
- Consider problems that interest you personally
- Look for problems with "Advanced" difficulty level

**Project Process:**
1. **Week 1**: Understand the problem and literature
2. **Week 2**: Develop initial model and test with small instances
3. **Week 3**: Implement full model and solve
4. **Week 4**: Analyze results and write report

**Example Projects:**
- Climate workforce allocation (`problems-ct/23`)
- Emergency services coordination (`problems-ct/45`)
- Grid resilience optimization (`problems-ct/57`)

## Tool Selection Guide

### **MiniZinc** (Recommended for Beginners)
**Pros:**
- Clear, readable syntax
- Excellent documentation
- Good for learning concepts
- Free and cross-platform

**Best for:**
- Learning constraint modeling
- Basic to intermediate problems
- Understanding CP concepts

### **OR-Tools CP-SAT** (Good for Intermediate)
**Pros:**
- Python integration
- High performance
- Good for scheduling
- Industry standard

**Best for:**
- Complex scheduling problems
- Python-based projects
- Performance-critical applications

### **Gecode** (Advanced Users)
**Pros:**
- High performance
- Advanced features
- Research-level capabilities

**Best for:**
- Advanced research projects
- High-performance requirements
- Custom constraint development

## Common Challenges and Solutions

### **Challenge 1: "I don't understand the problem"**
**Solutions:**
- Read the "Real-World Scenario" section carefully
- Look up unfamiliar terms in the problem description
- Start with the "Given Information" to understand the data
- Use the "Learning Connections" to see how concepts relate

### **Challenge 2: "I can't model the constraints"**
**Solutions:**
- Break complex constraints into simpler parts
- Use the "Constraints" section as a checklist
- Start with basic constraints, then add complexity
- Look at similar problems for modeling patterns

### **Challenge 3: "My solution doesn't make sense"**
**Solutions:**
- Check that all constraints are satisfied
- Verify that the objective function is correct
- Test with small, simple instances first
- Use the "Discussion Questions" to validate your approach

### **Challenge 4: "The problem is too hard"**
**Solutions:**
- Use "Difficulty Scaling" to start with simpler versions
- Focus on one constraint family at a time
- Ask for help from instructors or classmates
- Practice with easier problems first

## Problem Categories and Learning Objectives

### **Scheduling Problems**
**Learning Objectives:**
- Understand time-based constraints
- Master NoOverlap and Cumulative constraints
- Learn about resource allocation

**Key Problems:**
- `problems_g/002` (telemedicine scheduling)
- `problems_g/003` (exam timetabling)
- `problems-ct/11` (hospital resources)

### **Assignment Problems**
**Learning Objectives:**
- Master AllDifferent constraints
- Understand matching and allocation
- Learn about preference modeling

**Key Problems:**
- `problems_g/113` (secret santa)
- `problems-ct/8` (digital equity)
- `problems-ct/14` (cybersecurity response)

### **Routing Problems**
**Learning Objectives:**
- Understand Circuit and Path constraints
- Master vehicle routing concepts
- Learn about time windows and capacity

**Key Problems:**
- `problems_g/099` (TSP with time windows)
- `problems-ct/15` (vaccine delivery)
- `problems-ct/24` (drone delivery)

### **Optimization Problems**
**Learning Objectives:**
- Understand objective functions
- Master multi-objective optimization
- Learn about soft constraints

**Key Problems:**
- `problems-ct/19` (smart traffic)
- `problems-ct/42` (green supply chain)
- `problems_g/100` (multi-objective optimization)

## Assessment and Self-Evaluation

### **Skill Level Assessment**

**Beginner Level:**
- Can model basic CSP problems
- Understands variable domains and simple constraints
- Can implement basic scheduling problems

**Intermediate Level:**
- Masters major constraint families (Cumulative, NoOverlap, Circuit)
- Can handle multi-objective optimization
- Understands soft constraints and preferences

**Advanced Level:**
- Can model complex real-world problems
- Understands advanced constraint techniques
- Can integrate multiple constraint families

### **Progress Tracking**

**Weekly Goals:**
- **Week 1-3**: Complete 2-3 basic problems per week
- **Week 4-8**: Complete 1-2 intermediate problems per week
- **Week 9-12**: Complete 1 advanced problem per week
- **Week 13-16**: Complete 1 research-level problem per week

**Monthly Reviews:**
- **Month 1**: Basic constraint modeling
- **Month 2**: Core constraint families
- **Month 3**: Advanced techniques
- **Month 4**: Contemporary applications

## Getting Help and Resources

### **When to Ask for Help**
- After spending 2x the estimated time on a problem
- When you can't understand the constraint formulation
- When your solution doesn't make sense
- When you're stuck on implementation

### **Where to Get Help**
- **Instructors**: Office hours, email, discussion forums
- **Classmates**: Study groups, peer tutoring
- **Online Resources**: Documentation, tutorials, forums
- **Problem Hints**: Use "Implementation Hints" section

### **How to Ask for Help**
- **Be specific**: Describe exactly where you're stuck
- **Show your work**: Include your current model/code
- **Explain your approach**: What have you tried?
- **Ask targeted questions**: Don't just say "I don't understand"

## Success Tips

### **General Study Tips**
- **Start early**: Don't wait until the last minute
- **Practice regularly**: Consistent practice is better than cramming
- **Understand concepts**: Focus on modeling, not just solving
- **Connect problems**: See how different problems relate

### **Problem-Solving Tips**
- **Read carefully**: Understand the problem before starting
- **Start simple**: Begin with basic constraints, then add complexity
- **Test frequently**: Verify your model with small instances
- **Document your work**: Keep notes on your approach and solutions

### **Tool Usage Tips**
- **Choose one tool**: Master one tool before trying others
- **Read documentation**: Understand the tool's capabilities
- **Practice examples**: Work through tutorial problems
- **Ask for help**: Don't struggle alone with tool issues

This guide provides a comprehensive framework for using the constraint programming problem collection effectively for learning, completing assignments, and preparing for exams. The key is to start with basic problems, build your skills gradually, and practice regularly with problems that match your current level and learning objectives.
