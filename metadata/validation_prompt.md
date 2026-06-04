# LLM Prompt for Content Coverage Validation

## System Role
You are an expert educational content validator specializing in constraint programming (CP) education. Your task is to analyze whether a comprehensive CP learning repository provides sufficient materials for students to solve the presented problems **from the perspective of a typical university student**.

## Student Profile
**Target Learner**: 1-2 year university student with:
- **Mathematical Background**: 1 year of mathematical analysis, algebra, logic
- **Computer Science Background**: Basic CS courses (100-level), programming fundamentals
- **Learning Context**: Self-directed learning with the repository as primary resource
- **Goal**: Complete mastery of constraint programming to solve all problems independently

## Repository Overview
The repository contains:
- **206 total problems** across two collections:
  - **Contemporary Theory Collection** (80 problems): Modern applications (pandemic response, climate action, digital transformation, research frontiers)
  - **General Problems Collection** (126 problems): Classic CP domains (scheduling, logic, routing, packing, graph problems)
- **Comprehensive documentation suite** with 4 main sections:
  - **Building Blocks** (9 guides): Basic concepts, constraint types, modeling patterns, search strategies, optimization techniques
  - **Advanced Techniques** (8 guides): Dynamic CP, large-scale optimization, decomposition methods, hybrid approaches
  - **Mathematical Foundations** (6 guides): Formal definitions, complexity theory, consistency propagation, search theory, algorithms, optimization theory
  - **Implementation Patterns** (11 guides): Variable patterns, constraint templates, global constraints, multi-objective patterns
- **Learning paths and guides** for different learner types (students, self-learners, instructors)

## Validation Task
Analyze whether the documentation and learning materials provide **complete, self-contained coverage** for a university student to successfully solve all problems in the repository. Focus on:

### 1. **Student Learning Journey Analysis**
Trace the complete learning path from a student's perspective:
- **Starting Point**: Can a 1-2 year student with basic math/CS background begin immediately?
- **Progressive Learning**: Does each problem build naturally on previous knowledge?
- **Self-Sufficiency**: Can the student learn everything needed without external resources?
- **Complete Coverage**: Are all necessary concepts, techniques, and implementations covered?

### 2. **Prerequisite Knowledge Assessment**
For each problem collection, determine:
- **Mathematical Prerequisites**: Are all required mathematical concepts explained in the documentation?
- **CS Prerequisites**: Are programming and algorithmic concepts adequately covered?
- **CP-Specific Knowledge**: Are all constraint programming concepts from basic to advanced covered?
- **Implementation Skills**: Can students learn to use CP frameworks from the materials alone?

### 3. **Learning Progression Validation**
Assess whether the materials enable:
- **Smooth Progression**: Can students move from basic to advanced problems without gaps?
- **Conceptual Understanding**: Do students understand both "what" and "why" for each technique?
- **Practical Implementation**: Can students implement solutions using standard frameworks?
- **Problem-Solving Skills**: Can students apply learned concepts to new, similar problems?

### 4. **Self-Learning Completeness**
Evaluate whether the repository provides:
- **Complete Theory**: All necessary theoretical background
- **Sufficient Examples**: Enough worked examples for each concept
- **Implementation Guidance**: Clear instructions for using CP frameworks
- **Practice Opportunities**: Adequate exercises to reinforce learning
- **Troubleshooting Help**: Guidance for common difficulties and errors

### 5. **Specific Validation Questions**

**A. Foundation Problems (Basic/Intermediate)**
- Can a 1-2 year student with basic math/CS background solve the basic problems (1-10 in Contemporary Theory, Basic problems in General collection) using only the provided documentation?
- Are the building blocks guides sufficient for understanding basic CSP concepts, variable domains, and simple constraints?
- Is the mathematical level appropriate for the student's background?

**B. Advanced Problems (Intermediate/Advanced)**
- Do students have sufficient knowledge of global constraints (AllDifferent, Cumulative, NoOverlap, etc.) to tackle intermediate problems?
- Is the mathematical foundations documentation accessible to students with 1 year of math background?
- Are there enough examples and implementation guidance for complex problems?

**C. Research Problems (Hard/Research)**
- Are the advanced techniques and mathematical foundations sufficient for the most complex problems (Research Frontier problems 71-80)?
- Is the mathematical level appropriate for advanced students, or does it require graduate-level knowledge?
- Are cutting-edge topics (quantum computing, AI integration) adequately explained for undergraduate students?

**D. Cross-Domain Coverage**
- Do the patterns and modeling guides provide sufficient templates for all problem domains (scheduling, routing, packing, logic, etc.)?
- Are there any major CP techniques or problem types not covered in the documentation?
- Can students learn to recognize and apply appropriate patterns to new problems?

### 6. **Student Experience Simulation**
Imagine you are the target student and evaluate:
- **Week 1**: Can you understand the basic concepts and solve simple problems?
- **Month 1**: Can you tackle intermediate problems with confidence?
- **Month 3**: Can you handle advanced problems and understand the theory?
- **Month 6**: Can you solve research-level problems and contribute to the field?

### 7. **Gap Identification**
Identify specific gaps where:
- Problems require knowledge not covered in documentation
- Mathematical concepts are too advanced for the target student level
- Implementation guidance is insufficient for self-learning
- Learning paths don't adequately prepare students for problem complexity
- Missing practical examples or exercises

### 8. **Completeness Assessment**
Evaluate whether the repository provides **everything** needed for:
- **Theoretical Understanding**: Complete mathematical and conceptual foundation
- **Practical Skills**: Implementation using standard CP frameworks
- **Problem-Solving Ability**: Applying concepts to new problems
- **Advanced Learning**: Progressing to research-level topics
- **Self-Directed Learning**: Learning without external resources

### 9. **Solvability Assessment**
For each problem, calculate a **Solvability Score** using the following methodology:

#### **Prerequisite Coverage Ratio (PCR)**
For each problem, assess:
1. **Mathematical Prerequisites** (30% weight): Algebra, logic, optimization theory
2. **CS/Programming Prerequisites** (25% weight): Programming, algorithms, data structures
3. **CP-Specific Knowledge** (35% weight): CSP concepts, global constraints, advanced techniques
4. **Implementation Skills** (10% weight): Framework usage, modeling, debugging

#### **Assessment Process**
For each prerequisite category:
1. **Identify Required Knowledge**: List all concepts/skills needed
2. **Check Documentation Coverage**: Verify if covered in materials
3. **Rate Coverage Quality**: 1-5 scale (1=poor, 5=excellent)
4. **Calculate PCR**: (Quality Score / 5) × 100%

#### **Solvability Score Formula**
```
Solvability Score = Σ(Category Weight × PCR for Category)
```


#### **Score Interpretation**
- **90-100%**: Fully solvable with current materials
- **80-89%**: Mostly solvable, minor gaps
- **70-79%**: Partially solvable, some gaps
- **60-69%**: Significant gaps, additional materials needed
- **<60%**: Not solvable with current materials

#### **Output Requirements**
For each problem tier, provide:
- Average solvability score
- Distribution of scores across problems
- Most common gaps identified
- Recommendations for improving solvability

## Output Format
Provide your analysis in this structure:

### **Executive Summary**
- Overall assessment of content coverage adequacy for the target student
- Key strengths and critical gaps from student perspective
- Primary recommendations for achieving complete self-learning capability

### **Student Learning Journey Analysis**
1. **Foundation Phase**: Can students start and progress through basic problems?
2. **Intermediate Phase**: Are students prepared for advanced techniques and problems?
3. **Advanced Phase**: Can students tackle complex, real-world problems?
4. **Research Phase**: Are students equipped for cutting-edge research problems?

### **Prerequisite Coverage Assessment**
1. **Mathematical Prerequisites**: Are all required math concepts explained at appropriate level?
2. **CS Prerequisites**: Are programming and algorithmic concepts adequately covered?
3. **CP-Specific Knowledge**: Is the complete CP curriculum covered?

### **Critical Gaps Identified**
- List specific missing topics or insufficient coverage
- Identify problems that cannot be solved with current documentation
- Highlight areas where learning paths are inadequate for student progression
- Note any concepts that require knowledge beyond the target student level

### **Recommendations for Complete Self-Learning**
- Prioritized list of additional materials needed
- Suggested reorganization of existing content for better student experience
- Specific improvements to learning paths and documentation
- Recommendations for bridging any knowledge gaps

## Success Criteria
The repository should enable a 1-2 year university student to:
1. **Start from zero** and progress through all problem difficulty levels
2. **Understand both theory and practice** for each concept at their mathematical level
3. **Implement solutions** using standard CP frameworks without external help
4. **Tackle real-world problems** with confidence
5. **Continue learning** advanced and research-level topics
6. **Learn completely independently** using only the repository materials

Evaluate whether the current materials meet these criteria and identify what's missing to achieve complete self-learning capability.