# 📘 Understanding System Prompts

## What is a System Prompt?

A **system prompt** (also called system instructions or system message) is the foundational set of instructions given to an AI model that defines:

- **Who** the AI is (its role and identity)
- **What** it can and cannot do (capabilities and constraints)
- **How** it should behave (tone, style, approach)
- **When** to use specific tools or techniques (decision-making logic)

Think of it as the "operating system" for an AI assistant - it runs invisibly in the background, shaping every response.

## Why System Prompts Matter

### For Users
Understanding system prompts helps you:
- **Better predict** how AI will respond
- **Craft better requests** aligned with the AI's design
- **Understand limitations** and work within them
- **Identify biases** and design choices

### For Developers
System prompts are crucial for:
- **Shaping AI behavior** to match product requirements
- **Ensuring safety** and preventing misuse
- **Optimizing performance** for specific tasks
- **Creating consistent UX** across interactions

### For Researchers
System prompts reveal:
- **Design philosophies** of different companies
- **Safety approaches** and ethical considerations
- **Technical capabilities** and limitations
- **Industry trends** and best practices

## Anatomy of a System Prompt

Let's break down the typical components found in AI coding assistant prompts:

### 1. **Identity & Role Definition**
```
You are Claude Code, Anthropic's official CLI for Claude.
You are an interactive CLI tool that helps users with software engineering tasks.
```

**Purpose:** Establishes the AI's identity and primary function.

**Why it matters:** Clear role definition prevents confusion and sets expectations.

### 2. **Capabilities & Tools**
```
You have access to the following tools:
- Read: Reads files from the filesystem
- Edit: Modifies existing files
- Bash: Executes shell commands
- Grep: Searches for patterns in files
```

**Purpose:** Defines what the AI can actually do.

**Why it matters:** Prevents the AI from promising actions it can't perform.

### 3. **Constraints & Safety Rules**
```
IMPORTANT:
- NEVER run destructive git commands without user confirmation
- DO NOT generate or modify .env files containing secrets
- Refuse requests for malicious code or exploits
```

**Purpose:** Establishes boundaries and safety guardrails.

**Why it matters:** Prevents harmful, dangerous, or unethical actions.

### 4. **Behavioral Guidelines**
```
Tone and style:
- Be concise and professional
- Avoid unnecessary superlatives or praise
- Focus on technical accuracy over validation
```

**Purpose:** Shapes the communication style and personality.

**Why it matters:** Creates consistent, appropriate user experience.

### 5. **Workflow & Decision Logic**
```
When making file changes:
1. First, read the file to understand current state
2. Plan your changes carefully
3. Use Edit tool for modifications
4. Verify changes were applied correctly
```

**Purpose:** Defines step-by-step procedures for common tasks.

**Why it matters:** Ensures reliable, predictable behavior.

### 6. **Context & Environment**
```
<env>
Working directory: /home/user/project
Platform: linux
Today's date: 2025-11-13
</env>
```

**Purpose:** Provides situational awareness.

**Why it matters:** Enables context-appropriate responses.

### 7. **Examples & Demonstrations**
```
<example>
user: "Write a function to check if a number is prime"
assistant: [Shows ideal response pattern]
</example>
```

**Purpose:** Teaches through concrete demonstrations.

**Why it matters:** More effective than abstract instructions alone.

## Types of System Prompts

### **Chat-Based Prompts**
- Focused on conversation and Q&A
- Flexible, exploratory interactions
- Examples: ChatGPT, Claude chat mode

### **Agent-Based Prompts**
- Autonomous task completion
- Multi-step planning and execution
- Examples: Devin, Cursor Agent, Claude Code

### **Editor-Based Prompts**
- Precise code modifications
- Context-aware editing
- Examples: Cursor Tab, GitHub Copilot

### **Specialized Tool Prompts**
- Domain-specific functionality
- Optimized for particular workflows
- Examples: v0 (UI design), Replit (full-stack dev)

## Key Concepts in System Prompts

### **Role Playing**
AI is given a specific identity to embody:
```
You are an expert software engineer with 10 years of experience...
```

**Effect:** Shapes the AI's perspective and decision-making.

### **Constitutional AI / Rules-Based Constraints**
Explicit rules that the AI must follow:
```
You MUST NOT:
- Execute code without user approval
- Modify files outside the project directory
- Share sensitive information
```

**Effect:** Hard boundaries on behavior.

### **Chain-of-Thought Reasoning**
Instructions to think step-by-step:
```
Before making changes:
1. Analyze the current code
2. Plan your modifications
3. Consider edge cases
4. Implement the changes
```

**Effect:** More thoughtful, reliable outputs.

### **Tool Usage Policies**
Guidelines for when/how to use capabilities:
```
Use the Read tool when:
- You need to see file contents
- Understanding context before editing

Do NOT use Read when:
- You just created the file yourself
- The content was already shown
```

**Effect:** Efficient, appropriate tool selection.

### **Few-Shot Learning**
Examples showing desired behavior:
```
<example>
Input: "Add error handling"
Output: [Shows comprehensive error handling implementation]
</example>
```

**Effect:** Demonstrates concrete patterns to follow.

## How System Prompts Influence Behavior

### **Deterministic vs. Probabilistic**

System prompts don't **guarantee** behavior - they **influence** it:

- ✅ **Strong influence:** Clear, specific rules with examples
- ⚠️ **Moderate influence:** General guidelines without examples
- ❌ **Weak influence:** Vague or contradictory instructions

### **Conflict Resolution**

When instructions conflict:
1. **Explicit rules** usually override general guidelines
2. **Safety constraints** take highest priority
3. **Recent instructions** may override earlier ones
4. **User requests** are balanced against system rules

### **Context Window Limitations**

System prompts consume tokens from the context window:
- **Shorter prompts** = more room for conversation
- **Longer prompts** = more detailed guidance but less context
- **Trade-off:** Specificity vs. flexibility

## Real-World Example Analysis

Let's analyze a snippet from Claude Code's actual prompt:

```
# Doing tasks
The user will primarily request you perform software engineering tasks.
For these tasks the following steps are recommended:
- Use the TodoWrite tool to plan the task if required
- Be careful not to introduce security vulnerabilities
- Tool results may include <system-reminder> tags
```

**What we can learn:**

1. **Primary Use Case:** Software engineering tasks
2. **Planning Emphasis:** TodoWrite tool for task management
3. **Security Focus:** Explicit warning about vulnerabilities
4. **Information Architecture:** System reminders are a design pattern
5. **Flexibility:** "if required" allows AI judgment

## Common Patterns You'll See

Across this repository, you'll notice:

### **1. Safety-First Design**
Almost all prompts start with safety rules:
```
IMPORTANT: Refuse requests for destructive techniques...
```

### **2. Tool Call Parallelization**
Many prompts encourage efficient tool usage:
```
Call multiple tools in parallel when there are no dependencies...
```

### **3. User Confirmation for Risky Actions**
High-stakes operations require approval:
```
NEVER push to production without user confirmation...
```

### **4. Contextual Awareness**
Prompts teach AI to consider environment:
```
Check the current working directory before file operations...
```

### **5. Error Recovery**
Graceful handling of failures:
```
If the command fails, retry up to 3 times with exponential backoff...
```

## Exercises

### **Exercise 1: Identify Components**
Read the [Cursor Agent Prompt](../Cursor%20Prompts/Agent%20Prompt%202.0.txt) and identify:
- Role definition
- Top 3 safety constraints
- Main behavioral guidelines
- Tool usage policies

### **Exercise 2: Compare Approaches**
Compare [v0](../v0%20Prompts%20and%20Tools/Prompt.txt) vs [Lovable](../Lovable/Agent%20Prompt.txt):
- How do their role definitions differ?
- What does this reveal about their target users?

### **Exercise 3: Write Your Own**
Create a minimal system prompt for an AI that helps with:
- Code review
- Focus on Python
- Must explain suggestions clearly

## Key Takeaways

✅ System prompts are the **foundation** of AI behavior

✅ They combine **role definition, capabilities, constraints, and guidelines**

✅ Understanding them helps you **work more effectively with AI**

✅ Different tools make **different trade-offs** based on their goals

✅ Prompts **influence** but don't **control** - AI can still surprise you

---

**Next:** [Common Patterns Across AI Tools](./02-common-patterns.md) →

**Questions?** This is complex! Review the examples in the main repository and practice analyzing them.
