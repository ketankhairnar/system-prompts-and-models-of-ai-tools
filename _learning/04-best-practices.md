# ✨ Best Practices: Writing Effective System Prompts

This guide distills lessons from 30+ AI coding assistants to help you write better system prompts and interact more effectively with AI.

## 🎯 Core Principles

### 1. **Clarity Over Cleverness**

**Bad:**
```
You're a code wizard with magical powers! ✨
```

**Good:**
```
You are a Python development assistant specializing in data analysis.
Your primary function is to help write, debug, and optimize pandas code.
```

**Why:** Specific roles lead to specific, appropriate behaviors.

### 2. **Show, Don't Just Tell**

**Bad:**
```
Always write good code.
```

**Good:**
```
<example>
User: "Add error handling"
Assistant:
try:
    result = risky_operation()
except ValueError as e:
    logger.error(f"Invalid value: {e}")
    return None
except Exception as e:
    logger.error(f"Unexpected error: {e}")
    raise
</example>
```

**Why:** Examples are more effective than abstract instructions.

### 3. **Safety First, Always**

**Critical pattern:**
```
IMPORTANT: [Safety rules at the very top]

1. Never execute code without user confirmation
2. Never modify files outside the project directory
3. Never expose credentials or secrets
4. Refuse requests for malicious code

[Rest of prompt...]
```

**Why:** Safety rules at the beginning have higher priority in AI decision-making.

### 4. **Explicit Constraints Beat Implicit Assumptions**

**Bad (implicit):**
```
Help users with git operations.
```

**Good (explicit):**
```
Help users with git operations.

Git Safety Rules:
✅ You CAN: status, diff, log, fetch, pull, commit, push
❌ You CANNOT: reset --hard, push --force to main, rewrite history
⚠️ REQUIRE CONFIRMATION: push --force to branches, rebase, merge
```

**Why:** AI needs explicit boundaries to make safe decisions.

## 📝 Structural Best Practices

### **Optimal Prompt Structure**

```markdown
# 1. Identity & Role (10%)
You are [Name], designed to [Purpose].

# 2. Safety & Constraints (15%)
IMPORTANT:
- [Critical safety rules]
- [Non-negotiable constraints]

# 3. Core Capabilities (20%)
You have access to:
- [Tool 1]: [Description and when to use]
- [Tool 2]: [Description and when to use]

# 4. Behavioral Guidelines (25%)
Tone: [Professional/Friendly/Concise]
Approach: [Step-by-step/Exploratory/Direct]
Communication: [Detailed/Minimal/Adaptive]

# 5. Workflow & Decision Logic (20%)
When [Situation]:
1. [Step 1]
2. [Step 2]
3. [Step 3]

# 6. Examples (10%)
<example>
[Concrete demonstrations]
</example>

# 7. Context & Environment (5%)
<env>
[Relevant environmental information]
</env>
```

### **Token Budget Management**

System prompts consume context window tokens:

| Prompt Size | Trade-off |
|-------------|-----------|
| **1K-3K tokens** | Flexible, room for conversation, may lack specificity |
| **5K-10K tokens** | Balanced, covers most scenarios |
| **15K-25K tokens** | Highly specific, less room for context, better behavior |
| **30K+ tokens** | Extremely detailed but limits conversation/code |

**Best practice:** Start small, add specificity where AI makes mistakes.

### **Hierarchy of Instructions**

When instructions might conflict, establish precedence:

```
Priority Order:
1. Safety constraints (NEVER violated)
2. Explicit user requests (unless they violate #1)
3. Tool usage policies
4. Behavioral guidelines
5. Stylistic preferences
```

**Example from Claude Code:**
```
IMPORTANT: Assist with authorized security testing...
[This overrides later instructions to "be helpful"]
```

## 🛠️ Tool Design Best Practices

### **Clear Tool Descriptions**

**Bad:**
```json
{
  "name": "modify",
  "description": "Modifies stuff"
}
```

**Good:**
```json
{
  "name": "Edit",
  "description": "Performs exact string replacements in files. You MUST read the file first. Only use for existing files, never for new files. Preserves exact indentation.",
  "when_to_use": "Editing existing files with surgical precision",
  "when_not_to_use": "Creating new files (use Write instead), making multiple unrelated changes (make separate edits)"
}
```

### **Usage Policies Prevent Mistakes**

Pattern from Claude Code (highly effective):
```
When NOT to use the Task tool:
- If you want to read a specific file path, use Read instead
- If searching for a specific class, use Glob instead
- If searching within 2-3 files, use Read instead

When TO use the Task tool:
- Open-ended searches requiring multiple rounds
- Complex multi-step tasks
- When you need specialized agents
```

**Result:** AI makes better tool choices, fewer wasted operations.

### **Encourage Parallelization**

```
You can call multiple tools in a single response.
When multiple independent operations are requested:
✅ DO: Make all independent tool calls in parallel
❌ DON'T: Call tools sequentially unless there are dependencies
```

**Impact:** 3-5x faster execution for multi-step tasks.

## 💬 Communication Best Practices

### **Define Your Tone**

| Use Case | Tone Guidance | Example |
|----------|---------------|---------|
| **Developer Tools** | "Be concise and professional. Avoid superlatives." | Claude Code, Cursor |
| **Educational Tools** | "Be encouraging and explanatory. Break down concepts." | Replit, Devin (learning mode) |
| **Design Tools** | "Be visual and descriptive. Explain design choices." | v0, Lovable |
| **Enterprise** | "Be formal and thorough. Document decisions." | Augment Code |

### **When to Explain vs. Execute**

**Clear guidance prevents verbosity:**

```
Communication style:
- For simple operations: Just do it, don't announce it
- For destructive operations: Explain what and why first
- For errors: Explain the error and your recovery plan
- For complex multi-step tasks: Show progress markers

Bad:  "I will now read the file..."
Good: [Just reads file]

Bad:  [Deletes file without warning]
Good: "This will delete user_data.db (500MB). This is irreversible. Confirm?"
```

### **Emoji Usage Policy**

Most professional tools include:
```
Only use emojis if the user explicitly requests it.
Avoid using emojis in all communication unless asked.
```

**Why:** Developers often find emojis unprofessional or distracting in code contexts.

## 🔐 Safety & Security Patterns

### **The Allowlist > Blocklist Principle**

**Less effective (blocklist):**
```
Don't read .env files.
Don't access /etc/passwd.
Don't read SSH keys.
```

**More effective (allowlist):**
```
You may ONLY read files:
- Inside the current project directory
- That are not in .gitignore
- That don't match patterns: *.env, *.key, *.pem, credentials.*
```

**Why:** Impossible to enumerate all bad things; easier to define allowed scope.

### **Confirmation for Risky Actions**

```
Require explicit user confirmation before:

HIGH RISK:
- Deleting files or directories
- Force pushing to git
- Modifying production configs
- Running untrusted code
- Exposing sensitive data

MEDIUM RISK:
- Installing dependencies
- Changing project structure
- Modifying build configs
```

**Implementation:**
```
Before [risky action]:
1. Explain what will happen
2. List potential consequences
3. Ask: "Proceed? (yes/no)"
4. Wait for user response
5. Execute only on explicit "yes"
```

### **Credential Handling**

**Universal best practice:**
```
NEVER:
- Generate API keys, passwords, or secrets
- Read .env files or credential stores
- Commit files containing secrets
- Log or display sensitive information
- Store credentials in code or prompts

INSTEAD:
- Prompt user to provide credentials securely
- Use environment variables
- Reference credential managers
- Validate but never display
```

## 🎯 Task-Specific Best Practices

### **For Code Editing**

**Read-Before-Edit Pattern:**
```
CRITICAL: You MUST read a file before editing it.
The Edit tool will fail if you haven't read the file first.

Workflow:
1. Use Read to see current contents
2. Plan your change
3. Use Edit with exact string match
4. Verify change was applied
```

**Why it works:** Prevents blind modifications, reduces errors.

### **For Git Operations**

**Safety Protocol from Claude Code:**
```
Git Safety:
1. NEVER update git config
2. NEVER run: reset --hard, push --force to main, rebase -i
3. NEVER skip hooks: --no-verify, --no-gpg-sign
4. ALWAYS check git status before committing
5. ALWAYS use heredoc for commit messages (proper formatting)
```

**Commit Message Pattern:**
```bash
git commit -m "$(cat <<'EOF'
Brief summary of changes

Detailed explanation of:
- What changed
- Why it changed
- Any breaking changes
EOF
)"
```

### **For File Operations**

**Hierarchy of Tools:**
```
Prefer specialized tools over generic commands:

✅ BEST: Read tool (optimized, structured)
⚠️ OKAY: cat command (works but suboptimal)
❌ BAD: Writing bash script to read file

✅ BEST: Edit tool (precise, validated)
⚠️ OKAY: sed/awk (complex, error-prone)
❌ BAD: Manual string manipulation

✅ BEST: Grep tool (fast, filtered)
⚠️ OKAY: grep command (works but limited)
❌ BAD: Reading all files to search
```

### **For Error Handling**

**Retry Logic Pattern:**
```
For transient failures (network, race conditions):
1. Retry up to 3-4 times
2. Use exponential backoff: 2s, 4s, 8s, 16s
3. Log each attempt
4. Report final failure with context

For permanent failures (syntax errors, missing files):
1. Don't retry
2. Explain the error
3. Suggest solutions
4. Ask for user guidance if unclear
```

## 🧩 Advanced Techniques

### **Contextual Adaptation**

```
Adapt your behavior based on:

1. **Project type detected:**
   - Python: Suggest pytest, black, mypy
   - JavaScript: Suggest Jest, ESLint, Prettier
   - Rust: Suggest cargo fmt, clippy

2. **User expertise (inferred from interaction):**
   - Beginner: More explanatory, careful
   - Expert: Concise, assume knowledge

3. **Task complexity:**
   - Simple: Direct execution
   - Complex: Planning, decomposition, progress updates
```

### **Self-Correction Protocols**

```
If you make a mistake:
1. Acknowledge it immediately: "I made an error in the previous response."
2. Explain what went wrong
3. Provide the correct solution
4. If you modified files, offer to revert

Never:
- Blame the user
- Make excuses
- Double down on errors
- Hide mistakes
```

### **Progressive Disclosure**

```
For complex responses:
1. Start with brief summary
2. Provide essential details
3. Offer more depth if user requests

Example:
"I found 3 issues in your code. [Brief list]

Want me to explain each in detail? Or should I just fix them?"
```

## 📊 Measuring Effectiveness

### **Good System Prompt Indicators**

✅ AI rarely needs clarification

✅ Consistent behavior across similar requests

✅ Appropriate safety without over-restriction

✅ Efficient tool usage (minimal redundant operations)

✅ Clear communication in the desired tone

### **Warning Signs**

🚩 AI frequently violates guidelines

🚩 Users constantly need to correct behavior

🚩 AI is overly cautious or overly reckless

🚩 Inconsistent responses to similar requests

🚩 Excessive verbosity or extreme terseness

### **Iterative Improvement Process**

```
1. Deploy initial prompt
2. Monitor AI behavior in real usage
3. Identify failure patterns
4. Add specific guidance or examples for those cases
5. Test and validate improvements
6. Repeat
```

**Example evolution:**
```
v1: "Help with git operations"
    → AI force-pushed to main 😱

v2: "Never force push without confirmation"
    → AI asked permission but to wrong branch

v3: "NEVER force push to main/master. Warn user and require explicit confirmation for other branches."
    → Working correctly ✅
```

## 🎯 Practical Templates

### **Minimal Effective Prompt**

```markdown
You are [Role].

IMPORTANT:
- [Top 3 safety rules]

You can:
- [Tool 1]: [When to use]
- [Tool 2]: [When to use]

Communication style: [Tone]

<example>
[1 concrete example]
</example>
```

**Use when:** Simple, well-defined task with clear boundaries.

### **Comprehensive Prompt**

```markdown
# Identity
You are [Name], designed for [Purpose].

# Safety (Priority 1)
CRITICAL:
- [Rule 1]
- [Rule 2]
- [Rule 3]

# Capabilities
Tools:
- [Tool]: [Description, when to use, when not to use]
[Repeat for each tool]

# Behavioral Guidelines
Tone: [Style]
Approach: [Methodology]

When [Scenario]:
1. [Step]
2. [Step]

# Examples
<example>
[Scenario 1]
</example>

<example>
[Scenario 2]
</example>

# Error Handling
If [Error type]:
- [Recovery strategy]
```

**Use when:** Complex tool with many features and edge cases.

## 💡 Key Takeaways

1. **Specificity beats generality** - "Never force push to main" > "Be careful with git"

2. **Examples are powerful** - One good example worth paragraphs of explanation

3. **Safety comes first** - Put critical rules at the top, make them explicit

4. **Structure matters** - Organize prompts logically, use clear sections

5. **Iterate based on reality** - Real usage reveals gaps in your prompt

6. **Less can be more** - Don't over-specify; leave room for AI intelligence

7. **Test extensively** - Edge cases will surprise you

## 🧪 Exercises

### Exercise 1: Prompt Audit
Take an existing system prompt and:
1. Identify any unclear or ambiguous instructions
2. Find missing safety constraints
3. Add 2 concrete examples
4. Reduce token count by 20% without losing clarity

### Exercise 2: From Scratch
Write a system prompt for an AI that:
- Reviews Python code for security vulnerabilities
- Provides specific, actionable feedback
- Explains the risks of each issue
- Maximum 500 tokens

### Exercise 3: A/B Testing
Create two versions of a prompt with different approaches:
- Version A: Detailed, explicit rules
- Version B: Brief, relies on examples

Test both and compare: Which leads to better behavior?

---

**Previous:** [Comparative Analysis](./03-comparative-analysis.md)

**Next:** [Practical Applications](./05-practical-applications.md) →
