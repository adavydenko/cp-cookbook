# Instructor's Guide: Constraint Programming Problem Collection

## Overview for Educators

This collection contains **206 carefully crafted constraint programming problems** designed for teaching CP concepts from basic to advanced levels. The problems are organized into two complementary collections:

- **General Problems (problems_g/)**: 126 traditional CP problems covering all major constraint families
- **Contemporary Problems (problems-ct/)**: 80 modern problems addressing current global challenges, including 10 cutting-edge research problems

### **Enhanced Documentation Suite**
The collection includes comprehensive educational materials:
- **[Building Blocks Guide](docs/building-blocks/README.md)**: Essential CP patterns with manual vs framework comparison
- **[Advanced Techniques](docs/advanced-techniques/README.md)**: Dynamic CP, large-scale optimization, cutting-edge methods
- **[Implementation Patterns](docs/patterns/README.md)**: Common modeling patterns and solution strategies
- **[Mathematical Foundations](docs/mathematical-foundations/README.md)**: Theoretical background and formal methods
- **[Practical Examples](docs/examples/README.md)**: Complete implementations including manual backtracking demonstration

## Problem Structure and Teaching Value

Each problem follows a consistent three-part pedagogical structure that serves as **intermediate results** for problem-solving:

### 1. **Problem Framing** - Problem Formulation
**Purpose**: Define the problem in general terms and set the context
**Intermediate Result**: Complete problem understanding and motivation
**Contains**:
- **Real-world scenario** that motivates the problem
- **Given information** with concrete data and parameters
- **Constraints** clearly categorized by type
- **Learning objectives** explicitly stated

**Teaching Value**: Students can start problem-solving immediately after reading this section. They have enough information to begin modeling.

### 2. **Problem Design** - Mathematical Foundation
**Purpose**: Describe the problem from a mathematical point of view
**Intermediate Result**: Complete mathematical model ready for implementation
**Contains**:
- **Domain definition** in mathematical terms
- **Variable space** with clear domain specifications
- **Constraint formulations** with mathematical precision
- **Objective functions** for optimization problems
- **Relaxation options** for infeasible instances

**Teaching Value**: Students can start coding immediately after this section. All mathematical foundations are provided.

### 3. **Extra Parts and Hints** - Extension and Implementation Guidance
**Purpose**: Show how the problem could be extended and how to start solving it
**Intermediate Result**: Implementation roadmap and extension possibilities
**Contains**:
- **Learning Connections**: Constraint families and CP techniques demonstrated
- **Industry Relevance**: Practical applications and real-world value
- **Extensions and Variations**: How to modify and extend the problem
- **Implementation Notes**: Tool recommendations and implementation hints

**Teaching Value**: Students can implement solutions and explore variations using this guidance.

## Teaching with Intermediate Results

### **Problem-Solving Workflow Using Intermediate Results**

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROBLEM-SOLVING WORKFLOW                     │
└─────────────────────────────────────────────────────────────────┘

Step 1: Problem Formulation (Section 1)
┌─────────────────────────────────────────────────────────────────┐
│  📖 Read Scenario    →  🎯 Identify Goals    →  📋 List Constraints │
│                                                               │
│  Intermediate Result: Complete Problem Understanding          │
│  ✅ Students can start modeling without additional info      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 2: Mathematical Design (Section 2)
┌─────────────────────────────────────────────────────────────────┐
│  🔢 Review Variables  →  📐 Study Domains  →  ⚖️ Check Constraints │
│                                                               │
│  Intermediate Result: Complete Mathematical Model             │
│  ✅ Students can start implementation immediately            │
└─────────────────────────────────────────────────────────────────┘
                              ↓
Step 3: Implementation and Extension (Section 3)
┌─────────────────────────────────────────────────────────────────┐
│  💻 Use Hints  →  🔧 Implement  →  🧪 Test  →  🔄 Extend        │
│                                                               │
│  Intermediate Result: Working Solution with Extensions        │
│  ✅ Students can tackle related problems independently        │
└─────────────────────────────────────────────────────────────────┘
```

**Step 1: Problem Formulation (Section 1)**
- Students read and understand the real-world scenario
- They identify key constraints and objectives
- **Intermediate Result**: Complete problem understanding
- **Next Step**: Students can start modeling without additional information

**Step 2: Mathematical Design (Section 2)**
- Students review the mathematical formulation
- They understand variable domains and constraint relationships
- **Intermediate Result**: Complete mathematical model
- **Next Step**: Students can start implementation immediately

**Step 3: Implementation and Extension (Section 3)**
- Students use implementation hints to guide their coding
- They explore extensions and variations
- **Intermediate Result**: Working solution with extensions
- **Next Step**: Students can tackle related problems independently

### **Pedagogical Benefits of Intermediate Results**

**For Students**:
- **Clear Milestones**: Each section represents a concrete achievement
- **Flexible Learning**: Can stop and resume at any intermediate result
- **Self-Assessment**: Can evaluate their understanding at each stage
- **Independent Learning**: Can proceed without constant instructor guidance

**For Instructors**:
- **Assessment Points**: Can evaluate student progress at each stage
- **Flexible Teaching**: Can focus on specific sections based on class needs
- **Differentiated Learning**: Can assign different sections to different students
- **Progress Tracking**: Can monitor student advancement through intermediate results

## Course Design Recommendations

### **Introductory CP Course (12 weeks, 3 hours/week)**

**Weeks 1-3: Foundation Concepts**
- Start with `problems-ct/1-5` (basic CSP problems)
- Focus on: Variable domains, basic constraints, feasibility vs. optimization
- Key problems: COVID testing centers, vaccine distribution, remote work assignment

**Weeks 4-6: Core Constraint Families**
- Scheduling: `problems_g/002` (telemedicine), `problems_g/003` (exam timetabling)
- Assignment: `problems_g/113` (secret santa), `problems-ct/8` (digital equity)
- Routing: `problems-ct/5` (supply chain), `problems-ct/15` (vaccine delivery)

**Weeks 7-9: Advanced Techniques**
- Cumulative constraints: `problems-ct/11` (hospital resources)
- Global constraints: `problems-ct/23` (workforce allocation)
- Multi-objective: `problems-ct/19` (smart traffic)

**Weeks 10-12: Contemporary Applications**
- Climate action: `problems-ct/23` (workforce), `problems-ct/17` (renewable energy)
- Pandemic response: `problems-ct/38` (preparedness cycles)
- Digital transformation: `problems-ct/45` (emergency services)
- Advanced applications: `problems-ct/57-58` (energy, food security)

### **Advanced CP Course (12 weeks, 3 hours/week)**

**Weeks 1-4: Complex Scheduling**
- `problems_g/071` (aircraft maintenance)
- `problems-ct/11` (hospital resources)
- `problems-ct/13` (climate infrastructure)

**Weeks 5-8: Multi-Domain Integration**
- `problems-ct/40` (healthcare systems)
- `problems-ct/41` (smart city infrastructure)
- `problems_g/100` (multi-objective optimization)

**Weeks 9-12: Research Applications**
- `problems-ct/50-58` (cutting-edge applications)
- `problems-ct/71-80` (research frontier problems)
- `problems_g/050` (rail freight)
- `problems_g/047` (offshore wind maintenance)

## Assessment Strategies

### **Homework Assignments**
- **Basic Level**: 1-2 problems per week (30-45 minutes each)
- **Intermediate Level**: 1 problem per week (60-90 minutes)
- **Advanced Level**: 1 problem every 2 weeks (2-3 hours)

### **Midterm Examinations**
- **Format**: 2-3 related problems from same category
- **Time**: 2-3 hours
- **Focus**: Problem modeling and constraint formulation
- **Example**: Combine scheduling problems with capacity constraints

### **Final Projects**
- **Duration**: 4-6 weeks
- **Scope**: Advanced problems-ct/ problems
- **Deliverables**: Model implementation, solution analysis, extensions
- **Examples**: Climate workforce allocation, emergency services coordination

### **Grading Rubrics**

**Problem Modeling (40%)**
- Correct variable definitions
- Accurate constraint formulation
- Appropriate objective function

**Implementation (30%)**
- Working code/solver input
- Correct parameter values
- Reasonable solution quality

**Analysis (20%)**
- Solution interpretation
- Constraint impact analysis
- Discussion of results

**Presentation (10%)**
- Clear problem explanation
- Logical solution presentation
- Professional communication

## Teaching Tips and Best Practices

### **Using Intermediate Results in Teaching**

**Problem Introduction (Section 1)**
1. **Start with the scenario**: Use the "Real-World Scenario" to motivate students
2. **Highlight learning objectives**: Make the educational goals explicit
3. **Connect to previous concepts**: Use "Learning Connections" to show progression
4. **Assess understanding**: Check if students can identify key constraints and objectives

### **Framework Value Demonstration**
**Use the Manual Implementation Example**: The [Basic Concepts Guide](docs/building-blocks/basic-concepts.md) includes a powerful comparison between manual backtracking and CP frameworks using Sudoku:

1. **Show the manual solver first**: Let students see the 80+ lines of explicit constraint checking
2. **Demonstrate the CP framework version**: Compare with the clean, 20-line OR-Tools implementation
3. **Highlight the benefits**: Automatic constraint propagation, optimized search, clean modeling
4. **Motivate framework adoption**: Students immediately understand why CP frameworks exist

This demonstration is particularly effective for:
- **First lectures**: Motivating the entire course
- **Tool introduction**: Justifying framework complexity
- **Advanced classes**: Appreciating built-in optimizations

**Mathematical Modeling (Section 2)**
1. **Guide constraint identification**: Help students categorize constraints
2. **Review mathematical formulation**: Ensure students understand variable domains
3. **Validate understanding**: Check if students can explain the mathematical model
4. **Prepare for implementation**: Confirm students are ready to start coding

**Implementation and Extension (Section 3)**
1. **Encourage tool exploration**: Let students try different solvers
2. **Facilitate discussion**: Use "Discussion Questions" for group work
3. **Guide extensions**: Help students explore variations and modifications
4. **Connect to applications**: Use "Industry Relevance" to show practical value

### **Assessment Using Intermediate Results**

**Formative Assessment Points**:
- **After Section 1**: Can students explain the problem in their own words?
- **After Section 2**: Can students identify variables and constraints correctly?
- **After Section 3**: Can students implement a working solution?

**Summative Assessment**:
- **Problem Formulation**: Evaluate understanding of real-world scenarios
- **Mathematical Modeling**: Assess constraint formulation skills
- **Implementation**: Test coding and problem-solving abilities
- **Extension**: Evaluate creativity and advanced understanding

### **Differentiated Learning with Intermediate Results**

```
┌─────────────────────────────────────────────────────────────────┐
│                    DIFFERENTIATED LEARNING PATHS                   │
└─────────────────────────────────────────────────────────────────┘

Struggling Students                    Advanced Students
┌─────────────────────────┐            ┌─────────────────────────┐
│  📖 Focus on Section 1  │            │  ⚡ Quick Sections 1-2  │
│  📚 Extra Examples      │            │  🔬 Focus on Section 3  │
│  🎯 Build Confidence     │            │  📊 Research Tasks      │
└─────────────────────────┘            └─────────────────────────┘
              │                                    │
              └──────────────┬─────────────────────┘
                             │
                    Mixed-Ability Classes
                    ┌─────────────────────────┐
                    │  🔄 Flexible Paths      │
                    │  ⏱️ Self-Paced Learning │
                    │  🆘 Support at Each Step│
                    └─────────────────────────┘
```

**For Struggling Students**:
- Focus on Section 1 until problem understanding is complete
- Provide additional examples and explanations
- Use simpler problems to build confidence

**For Advanced Students**:
- Move quickly through Sections 1-2
- Focus on Section 3 extensions and variations
- Assign additional research and implementation tasks

**For Mixed-Ability Classes**:
- Use intermediate results to create flexible learning paths
- Allow students to progress at their own pace
- Provide additional support at each intermediate result

## Tool Recommendations for Teaching

### **For Introductory Courses**
- **MiniZinc**: Best for learning CP concepts
  - Clear, readable syntax
  - Excellent documentation
  - Good for constraint modeling
  - Free and cross-platform

### **For Intermediate Courses**
- **OR-Tools CP-SAT**: Good balance of features
  - Python integration
  - High performance
  - Good for scheduling problems
  - Industry standard

### **For Advanced Courses**
- **Gecode**: High-performance solving
  - Advanced constraint modeling
  - Research-level features
  - Custom constraint development

## Problem Selection Guidelines

### **By Learning Objective**
- **Basic CSP**: `problems-ct/1-5`
- **Scheduling**: `problems_g/002, 003, 071, 077`
- **Assignment**: `problems_g/113, 123`, `problems-ct/8, 14`
- **Routing**: `problems_g/099`, `problems-ct/15, 24`
- **Multi-objective**: `problems-ct/19, 42`, `problems_g/100`
- **Research Frontier**: `problems-ct/71-80` (quantum, AI, consciousness, space)

### **By Difficulty Level**
- **Basic (30-45 min)**: Foundation concepts, simple constraints
- **Intermediate (45-75 min)**: Complex constraints, optimization
- **Advanced (60-120 min)**: Multi-domain, real-world complexity

### **By Contemporary Relevance**
- **Pandemic Response**: `problems-ct/1, 6, 38, 43`
- **Climate Action**: `problems-ct/17, 23, 57, 62`
- **Digital Transformation**: `problems-ct/8, 14, 45, 75`
- **Supply Chain**: `problems-ct/5, 15, 22, 35, 68`
- **Research Frontier**: `problems-ct/71-80` (quantum, AI, consciousness, space)

## Common Teaching Challenges and Solutions

### **Challenge 1: Students struggle with constraint modeling**
**Solution**: Start with simple problems, emphasize constraint categorization, use visual aids

### **Challenge 2: Tool selection overwhelms students**
**Solution**: Standardize on one tool initially, introduce alternatives gradually

### **Challenge 3: Students focus on solutions rather than modeling**
**Solution**: Emphasize constraint formulation, use "Implementation Hints" sparingly

### **Challenge 4: Advanced problems seem too complex**
**Solution**: Break into smaller components, use "Difficulty Scaling" options

## Extension Activities

### **Problem Variations**
- Modify constraints to explore different scenarios
- Change objective functions to study trade-offs
- Scale problem size to test performance

### **Research Projects**
- Extend problems with additional constraints
- Compare different modeling approaches
- Analyze solution quality and performance

### **Industry Connections**
- Invite practitioners to discuss real applications
- Use problems as case studies for guest lectures
- Connect to current events and contemporary challenges

## Assessment Tools

### **Problem Difficulty Assessment**
- **Basic**: Can model simple CSP problems
- **Intermediate**: Can handle complex constraint families
- **Advanced**: Can tackle multi-domain real-world problems

### **Learning Progress Tracking**
- **Week 1-3**: Basic constraint modeling
- **Week 4-6**: Core constraint families
- **Week 7-9**: Advanced techniques
- **Week 10-12**: Contemporary applications

### **Skill Evaluation**
- **Modeling**: Variable definition, constraint formulation
- **Implementation**: Tool usage, parameter setting
- **Analysis**: Solution interpretation, trade-off analysis
- **Communication**: Problem explanation, result presentation

This guide provides a comprehensive framework for using the constraint programming problem collection effectively in educational settings, ensuring students develop both theoretical understanding and practical skills in constraint programming.
