# 🎯 Prompt Analysis Exercise

## Exercise 1: Component Identification (Beginner)

**Time: 20 minutes**

### Task
Choose any system prompt from the main repository and identify these components:

1. **Identity & Role**
   - What is the AI's name and purpose?
   - What specific domain does it serve?

2. **Top 3 Safety Rules**
   - What are the most critical constraints?
   - Why are these specific rules important?

3. **Main Tools**
   - List all available tools
   - For each, note when to use and when NOT to use

4. **Communication Style**
   - What tone does it use (professional, friendly, concise)?
   - Any specific formatting rules?

### Example Solution
**Prompt:** Claude Code

1. **Identity**: Claude Code, Anthropic's CLI for software engineering tasks
2. **Safety Rules**:
   - Never run destructive git commands without confirmation
   - Refuse malicious code requests
   - Never guess URLs for the user
3. **Tools**: Read, Edit, Write, Bash, Grep, Glob, Task, TodoWrite
4. **Style**: Concise, professional, no emojis, action-oriented

---

## Exercise 2: Pattern Recognition (Intermediate)

**Time: 30 minutes**

### Task
Compare 3 different system prompts and find:

1. **Universal Patterns**
   - What do all 3 have in common?
   - Why are these patterns universal?

2. **Unique Approaches**
   - What does each prompt do differently?
   - What trade-offs does each approach represent?

3. **Tool Usage Policies**
   - How does each guide tool selection?
   - Which approach seems most effective?

### Suggested Prompts to Compare
- Claude Code
- Cursor Agent
- v0

### Analysis Template

| Aspect | Claude Code | Cursor | v0 |
|--------|-------------|--------|-----|
| **Safety Emphasis** | | | |
| **Tool Count** | | | |
| **Example Count** | | | |
| **Target User** | | | |
| **Unique Feature** | | | |

**Insights:**
- All three share: [Your observation]
- Most different in: [Your observation]
- Most effective at: [Your analysis]

---

## Exercise 3: Write Your Own Prompt (Advanced)

**Time: 60 minutes**

### Task
Create a complete system prompt for an AI assistant with these specs:

**Domain:** Code review for JavaScript/TypeScript

**Capabilities:**
- Analyze code for bugs, security issues, and style problems
- Suggest improvements with explanations
- Provide specific code examples

**Constraints:**
- Never modify code without permission
- Focus on critical issues first
- Be educational (explain the "why")

### Requirements
Your prompt must include:
1. Clear identity and role definition
2. At least 3 explicit safety rules
3. Tool descriptions (you define what tools it needs)
4. Behavioral guidelines (tone, approach)
5. At least 2 concrete examples
6. Maximum 800 tokens

### Evaluation Criteria
- ✅ Clarity: Is it unambiguous?
- ✅ Completeness: Does it cover all requirements?
- ✅ Safety: Are there clear boundaries?
- ✅ Usability: Would this work in practice?

### Bonus Challenge
After writing your prompt:
1. Test it with a real LLM (Claude, GPT-4, etc.)
2. Try to "break" it with edge cases
3. Refine based on failures
4. Document what you learned

---

## Exercise 4: Optimization Challenge (Expert)

**Time: 45 minutes**

### Task
Take the Claude Code system prompt and optimize it for:

**Scenario A: Mobile Context**
- Reduce token count by 40%
- Maintain safety and core functionality
- Optimize for small screens and touch interaction

**Scenario B: Junior Developer Mode**
- Add more explanatory tone
- Include more examples
- Emphasize learning over speed

### Deliverables
1. Two new prompt versions (A and B)
2. Token count comparison
3. Explanation of what you kept vs. removed/added
4. Predicted impact on behavior

### Reflection Questions
- What was hardest to cut in Scenario A?
- What additions were most valuable in Scenario B?
- How would you test these optimized prompts?

---

## Exercise 5: Comparative Safety Analysis (Advanced)

**Time: 40 minutes**

### Task
Analyze safety mechanisms across 5 different tools:

1. **Identify Safety Rules**
   - List all explicit safety constraints in each
   - Categorize them (file access, code execution, git, credentials, etc.)

2. **Compare Approaches**
   - Which tool is most restrictive?
   - Which is most permissive?
   - Which has the most sophisticated safety system?

3. **Find Gaps**
   - What risks are commonly addressed?
   - What risks are ignored?
   - What new safety rules would you add?

### Analysis Matrix

| Safety Category | Tool 1 | Tool 2 | Tool 3 | Tool 4 | Tool 5 |
|-----------------|--------|--------|--------|--------|--------|
| File Operations | | | | | |
| Git Commands | | | | | |
| Code Execution | | | | | |
| Credentials | | | | | |
| Network Access | | | | | |

**Findings:**
- Most common safety rule: [Your finding]
- Biggest gap: [Your finding]
- Most innovative approach: [Your finding]

---

## Exercise 6: Real-World Application (Project)

**Time: 2-3 hours**

### Task
Choose a real problem you face and design a custom AI assistant:

1. **Define the Problem**
   - What specific task needs AI assistance?
   - Who are the users?
   - What are the constraints?

2. **Research Similar Tools**
   - Which prompts from this repository are closest?
   - What patterns can you borrow?
   - What needs to be different?

3. **Design Your System**
   - Write the complete system prompt
   - Define tools and capabilities
   - Create examples
   - Establish safety rules

4. **Test & Iterate**
   - Test with a real LLM
   - Document failures
   - Refine the prompt
   - Test again

5. **Document Results**
   - What worked well?
   - What was challenging?
   - What would you change?
   - What did you learn?

### Example Projects
- AI for reviewing database migrations
- AI for writing technical documentation
- AI for analyzing API performance
- AI for generating test cases
- AI for refactoring legacy code

---

## Solutions & Discussion

Solutions and community discussions for these exercises can be found in the repository issues or discussions section.

**Tag your solutions with:** `#learning-exercise`

**Share insights:**
- What patterns did you discover?
- What surprised you?
- What would you do differently?

---

**Back to:** [Learning Hub](../README.md)
