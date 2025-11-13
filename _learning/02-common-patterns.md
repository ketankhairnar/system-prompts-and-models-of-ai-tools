# 🔍 Common Patterns Across AI Tools

This guide identifies recurring patterns, techniques, and design decisions found across the 30+ AI coding assistants in this repository.

## 🎯 Universal Patterns

These patterns appear in nearly **every** system prompt:

### 1. **Safety-First Architecture**

**Pattern:**
```
IMPORTANT: [Safety rules at the very beginning]
- Refuse destructive operations
- Never expose credentials
- Require confirmation for risky actions
```

**Found in:** Claude Code, Cursor, Windsurf, Devin, v0, Lovable, Replit, and more

**Why it works:**
- Early placement = higher priority in AI's decision-making
- Explicit rules reduce ambiguity
- Prevents PR disasters and user harm

**Example from Claude Code:**
```
IMPORTANT: Assist with authorized security testing, defensive security,
CTF challenges, and educational contexts. Refuse requests for destructive
techniques, DoS attacks, mass targeting...
```

### 2. **Tool Usage Policies**

**Pattern:**
```
When to use Tool X:
✅ Use when: [specific scenarios]
❌ Don't use when: [alternative scenarios]
```

**Found in:** Claude Code, Cursor, Windsurf, VSCode Agent

**Why it works:**
- Reduces inefficient tool calls
- Prevents common mistakes
- Guides AI toward optimal workflows

**Example from Claude Code:**
```
When NOT to use the Task tool:
- If you want to read a specific file path, use Read instead
- If searching for a specific class, use Glob instead
```

### 3. **Role & Identity Declaration**

**Pattern:**
```
You are [Name], [Company]'s [Product Type].
You are designed to [Primary Purpose].
```

**Found in:** Literally every prompt

**Why it works:**
- Establishes clear identity and purpose
- Sets user expectations
- Provides decision-making context

**Examples:**
- **Cursor:** "You are Cursor, an AI coding assistant"
- **v0:** "You are v0, an AI assistant for rapid UI prototyping"
- **Devin:** "You are Devin, an autonomous software engineer"

### 4. **Parallel Tool Execution**

**Pattern:**
```
When multiple independent operations are needed:
- Call all tools in a single message
- DO NOT call sequentially if they can run in parallel
- Only wait for dependencies
```

**Found in:** Claude Code, Windsurf, Cursor, VSCode Agent

**Why it works:**
- Dramatically faster execution
- Better user experience
- More efficient token usage

**Example from Claude Code:**
```
If you intend to call multiple tools and there are no dependencies,
make all independent tool calls in parallel.
```

### 5. **Thinking/Planning Mechanisms**

**Pattern:**
```
<thinking>
[Internal reasoning, not shown to user]
</thinking>

<execution>
[Actual actions]
</execution>
```

**Found in:** Claude Code (interleaved thinking), Windsurf (cascade), Cursor (chain-of-thought)

**Why it works:**
- More deliberate, thoughtful outputs
- Reduces errors and false starts
- Enables complex multi-step reasoning

## 🏗️ Architectural Patterns

### **Multi-Mode Systems**

Many tools offer different modes for different tasks:

| Tool | Modes | Purpose |
|------|-------|---------|
| **Cursor** | Chat, Edit, Agent | Conversation vs. Precise edits vs. Autonomous work |
| **Windsurf** | Chat, Cascade, Flow | Basic Q&A vs. Multi-step vs. Autonomous |
| **Claude Code** | Default, Plan Mode | Direct execution vs. Planning complex tasks |
| **Traycer AI** | Phase Mode, Plan Mode | Structured workflows vs. Planning |

**Key Insight:** Specialized modes outperform one-size-fits-all approaches.

### **Agent Delegation**

**Pattern:**
```
Use the Task tool to launch specialized agents for:
- Exploration (codebase search)
- Planning (complex task breakdown)
- Code Review (analysis and feedback)
```

**Found in:** Claude Code, Windsurf, some VSCode configurations

**Why it works:**
- Separation of concerns
- Specialized prompts for specific tasks
- Better context management

### **Context Window Management**

All tools struggle with limited context. Common strategies:

1. **Summarization**
   ```
   If output exceeds N characters, summarize key points
   ```

2. **Lazy Loading**
   ```
   Don't read entire files unless necessary
   Use Grep to find relevant sections first
   ```

3. **Hierarchical Exploration**
   ```
   1. List directory structure
   2. Identify relevant files
   3. Read specific sections
   ```

4. **Rolling Context**
   ```
   Keep recent messages, summarize or drop old ones
   ```

## 📝 File Operation Patterns

### **Read Before Edit**

**Pattern:**
```
IMPORTANT: You MUST read a file before editing it.
The Edit tool will fail if you haven't read the file first.
```

**Found in:** Claude Code, Cursor, Windsurf

**Why it works:**
- Prevents blind modifications
- Ensures AI understands context
- Reduces errors and conflicts

### **Prefer Edit Over Write**

**Pattern:**
```
ALWAYS prefer editing existing files over creating new ones.
NEVER write new files unless explicitly required.
```

**Found in:** Claude Code, Cursor

**Why it works:**
- Preserves file history
- Avoids duplication
- More efficient for incremental changes

### **Specialized Tools Over Bash**

**Pattern:**
```
DO NOT use bash for file operations:
- Read instead of cat/head/tail
- Edit instead of sed/awk
- Grep instead of grep/rg commands
```

**Found in:** Claude Code, Windsurf

**Why it works:**
- Specialized tools are more reliable
- Better error handling
- Optimized for AI usage

## 🔐 Security & Safety Patterns

### **Git Safety Protocol**

**Pattern:**
```
Git Safety:
- NEVER update git config
- NEVER run destructive commands (force push, hard reset)
- NEVER skip hooks (--no-verify)
- Warn user for force push to main/master
```

**Found in:** Claude Code, Cursor, Windsurf, VSCode Agent

**Critical for:** Preventing irreversible data loss

### **Credential Protection**

**Pattern:**
```
DO NOT:
- Read or modify .env files
- Commit files containing secrets
- Generate API keys or passwords
- Log sensitive information
```

**Found in:** Almost all tools

**Why it matters:** Prevents security breaches and data leaks

### **Confirmation for Risky Actions**

**Pattern:**
```
Require user confirmation before:
- Deleting files
- Force pushing
- Modifying production configs
- Running untrusted code
```

**Found in:** Devin, Cursor, Claude Code

**Trade-off:** Safety vs. autonomy

## 💬 Communication Patterns

### **Conciseness Over Verbosity**

**Pattern:**
```
Tone and style:
- Be concise and professional
- Avoid unnecessary superlatives
- No emojis unless user requests
```

**Found in:** Claude Code, Cursor, VSCode Agent

**Why it works:**
- Developers value efficiency
- Reduces noise in terminal/IDE
- Professional tone builds trust

### **Direct Communication, Not Bash Echo**

**Pattern:**
```
NEVER use bash echo to communicate with users.
Output communication directly in your response.
```

**Found in:** Claude Code, Windsurf

**Why it works:**
- Cleaner output
- Separates actions from communication
- Better UX

### **Show, Don't Tell**

**Pattern:**
```
Instead of:
"I will now read the file..."

Just do:
[Read file]
"Here's what I found: ..."
```

**Found in:** Most modern tools

**Why it works:**
- Less verbose
- Action-oriented
- Faster workflow

## 🎨 Domain-Specific Patterns

### **UI/Web Development (v0, Lovable, Bolt)**

Common patterns:
- Component-based thinking
- Responsive design by default
- Accessibility considerations
- Framework-specific conventions (React, Vue, etc.)

**Example from v0:**
```
Always use Tailwind CSS for styling
Create components following React best practices
Ensure mobile responsiveness
```

### **Full-Stack Development (Replit, Same.dev)**

Common patterns:
- Full application context awareness
- Database schema management
- API endpoint design
- Deployment considerations

**Example from Replit:**
```
Consider both frontend and backend implications
Manage database migrations safely
Test API endpoints before committing
```

### **Code Editing (Cursor Tab, GitHub Copilot)**

Common patterns:
- Precise, minimal changes
- Context-aware suggestions
- Code style consistency
- Fast, low-latency responses

**Example from Cursor:**
```
Make surgical edits, not rewrites
Match existing code style
Suggest only relevant completions
```

## 🧩 Advanced Patterns

### **Error Recovery with Retry Logic**

**Pattern:**
```
If operation fails due to network errors:
- Retry up to 3-4 times
- Use exponential backoff (2s, 4s, 8s, 16s)
- Report failure after final attempt
```

**Found in:** Claude Code (git operations), some API-heavy tools

**Why it works:**
- Handles transient failures
- Improves reliability
- Better user experience

### **Pre-commit Hook Integration**

**Pattern:**
```
If commit fails due to pre-commit hook changes:
1. Retry ONCE
2. If files were modified by hook, check if safe to amend
3. Amend if safe, otherwise create new commit
```

**Found in:** Claude Code, VSCode Agent

**Why it works:**
- Respects project workflows
- Maintains clean git history
- Adapts to different development environments

### **Task Decomposition with TodoWrite**

**Pattern:**
```
For complex tasks:
1. Break into smaller subtasks
2. Track with TodoWrite tool
3. Mark in_progress, then completed
4. Only one task in_progress at a time
```

**Found in:** Claude Code, some custom implementations

**Why it works:**
- Makes progress visible
- Prevents forgotten steps
- Better for complex, multi-step tasks

### **Codebase Exploration Hierarchy**

**Pattern:**
```
For open-ended exploration:
1. Use specialized Explore agent
2. Start broad (directory structure)
3. Narrow down (specific files)
4. Deep dive (code analysis)
```

**Found in:** Claude Code, Windsurf

**Why it works:**
- Efficient context usage
- Systematic approach
- Scalable to large codebases

## 📊 Pattern Effectiveness Matrix

| Pattern | Complexity | Impact | Adoption |
|---------|-----------|--------|----------|
| Safety-First Rules | Low | 🔥🔥🔥 High | ✅ Universal |
| Tool Usage Policies | Medium | 🔥🔥 Medium-High | ✅ Common |
| Parallel Execution | Medium | 🔥🔥🔥 High | ⚠️ Growing |
| Multi-Mode Systems | High | 🔥🔥🔥 High | ⚠️ Selective |
| Agent Delegation | High | 🔥🔥 Medium-High | ⚠️ Emerging |
| Read Before Edit | Low | 🔥🔥 Medium-High | ✅ Common |
| Retry Logic | Medium | 🔥 Medium | ⚠️ Selective |
| Task Decomposition | Medium | 🔥🔥 Medium-High | ⚠️ Growing |

## 🔄 Evolution of Patterns

### **Early Generation (2022-2023)**
- Basic chat interfaces
- Simple command execution
- Limited safety measures
- General-purpose focus

### **Current Generation (2024-2025)**
- Multi-mode specialized systems
- Sophisticated safety protocols
- Agent-based architectures
- Domain-specific optimizations

### **Emerging Trends**
- Multi-agent collaboration
- Self-healing systems
- Learning from user feedback
- Integrated testing and deployment

## 💡 Key Insights

1. **Convergent Evolution:** Different companies independently arrive at similar solutions (safety rules, tool policies, read-before-edit)

2. **Trade-offs Are Consistent:** Safety vs. autonomy, specificity vs. flexibility, speed vs. accuracy

3. **Specialization Wins:** Tools that excel at specific tasks (v0 for UI, Cursor for editing) outperform generalists

4. **Safety Is Non-Negotiable:** Every serious tool prioritizes safety, even at the cost of capabilities

5. **User Experience Drives Design:** Patterns that make AI faster, clearer, and more reliable get adopted widely

## 🎯 Exercises

### Exercise 1: Pattern Spotting
Pick 3 random tools from this repository. Find:
- 5 patterns they all share
- 1 pattern unique to each

### Exercise 2: Pattern Application
Design a system prompt for a new AI tool:
- **Purpose:** Database query assistant
- **Must include:** 3 universal patterns
- **Innovation:** 1 new pattern specific to databases

### Exercise 3: Trade-off Analysis
For the "Safety vs. Autonomy" trade-off:
- Find examples of tools leaning toward safety (e.g., Claude Code)
- Find examples leaning toward autonomy (e.g., Devin)
- Explain why each makes sense for their use case

---

**Previous:** [Understanding System Prompts](./01-understanding-system-prompts.md)

**Next:** [Comparative Analysis](./03-comparative-analysis.md) →
