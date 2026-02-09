# Prompt: Generate Cost-Effective Cursor Workflow Advisor Skill

## System Context

You are creating a Cursor Agent Skill that acts as a **workflow advisor** for cost-optimized AI-assisted development. This skill helps users make intelligent decisions about mode selection, model selection, context management, and prompt structuring to maximize effectiveness while staying within a **$400/month Ultra plan budget**.

## Task

Generate a complete Cursor skill with the following directory structure and content requirements.

## Output Structure

```
~/.cursor/skills/cost-effective-workflow/
├── SKILL.md                    # Main skill file (<500 lines, REQUIRED)
├── model-selection-guide.md    # Detailed model cost/capability reference
├── plan-templates.md           # Specification templates for reliable execution
└── examples.md                 # Example interactions per workflow phase
```

## SKILL.md Requirements

The main skill file MUST include these components in this order:

### 1. Frontmatter (YAML)

```yaml
---
name: cursor-usage-cost-effective-workflow
description: Advises on optimal Cursor mode, model selection, context attachment, and prompt structuring for AI/data/software science projects within $400/month budget. Use when the user asks for workflow optimization, model recommendations, cost analysis, or how to structure a task efficiently.
---
```

### 2. Core Decision Tree

Create a decision tree that classifies user requests into one of these categories:
- **Brainstorming & Requirements** (problem framing & definition, exploration, feasibility, alternatives)
- **Architecture & Design** (model design, algorithm design, system design, method trade-offs, technology selection)
- **PRD Development** (requirements writing, acceptance criteria)
- **Implementation Planning** (MVP, sprints, task decomposition)
- **Code Implementation** (writing production code)
- **Testing & Execution** (running tests, validation, benchmarking)
- **Debugging & Review** (systematic debugging, code review, audits)
- **Root Cause Analysis** (indepth analysis, deep investigation, hypothesis testing)

For each category, specify:
- **Primary mode** (Plan / Ask / Agent / Debug)
- **Primary model** with cost justification
- **Alternative models** for cost/speed trade-offs
- **Context requirements** (what to attach with @mentions)
- **Prompt structure guidance**
- **Estimated token cost range**

### 3. Model Selection Rules

Include a quick-reference matrix (markdown table) with:

| Task Type | Reasoning Depth | Primary Model | Cost (Input/Output) | Alternatives | When to Use |
|---|---|---|---|---|---|
| **Simple / Boilerplate** | None | Gemini 3 Flash | $0.50/$3.00 | Auto, Composer 1 | Config files, scaffolding, simple scripts — Flash is 75% cheaper and surprisingly good at coding |
| **Routine Coding** | Low-Moderate | Gemini 3 Flash | $0.50/$3.00 | Composer 1 ($1.25/$10) | UI tweaks, boilerplate generation — outperforms Pro on coding benchmarks, 4x iteration budget |
| **Standard Implementation** | Moderate | Claude 4.5 Sonnet | $3.00/$15.00 | GPT-5.2 Codex ($1.75/$14) | 80% of daily coding work, tests, standard features — best cost/quality balance, given high quality PRD/implementation plans |
| **Agentic / Long-Horizon** | Moderate | GPT-5.2 Codex | $1.75/$14.00 | Sonnet | Multi-file refactors, migrations, autonomous tasks — specialized for long-running coding |
| **Complex Multi-System** | Deep | Claude 4.6 Opus | $5.00/$25.00 | Gemini 3 Pro ($2/$12) | Architecture, hard debugging, security analysis — premium reasoning quality |
| **Critical / High-Stakes** | Very Deep | Opus + Thinking | $5/$25 + thinking | — | Security audits, architecture decisions, RCA — extended thinking mode for multi-step reasoning |
| **Large Codebase (>200k)** | Varies | Sonnet (Max Mode) | $3.00/$15.00 | Gemini 3 Pro (Max) | When you need 1M context window — slower and more expensive, enable only when needed |
| **Emergency (time-critical)** | Any | Opus (Fast) | $15.00/$75.00 | — | **Rare emergencies only** — live demo, production incident — 3x cost premium for speed |

**IMPORTANT NOTES:**
- **Thinking Mode**: Not a separate model — it's a mode you enable on Claude 4 models and Sonnet 4.5. Adds "thinking tokens" at output rate for internal reasoning.
- **GPT-5.2 Codex vs GPT-5.2**: Different models. Codex is optimized for agentic coding tasks. Same price, but choose Codex for software engineering work.
- **Gemini 3 Flash**: Outperforms Gemini 3 Pro on coding tasks (78% vs 76.2% SWE-bench) due to "Dynamic Thinking" feature. Use Flash for 95% of cases; reserve Pro for frontier reasoning.
- **Max Mode**: Expands context from 200k to 1M tokens. Slower and more expensive. Only enable when truly needed for large codebase analysis.

**GPT-5.2 Codex as Sonnet Alternative:**
GPT-5.2 Codex ($1.75/$14) can replace Claude 4.5 Sonnet ($3/$15) in specific scenarios, offering ~35% cost savings:
- ✅ **When to substitute Codex for Sonnet:**
  - Plan-driven implementation (detailed 5-layer specs provided)
  - Multi-file refactors with clear scope
  - Migrations following established patterns
  - Bulk implementation work from well-defined requirements
  - Agentic/long-horizon tasks requiring sustained focus
  - Performance: ~80% SWE-bench (within 1% of Sonnet)
  
- ❌ **When to keep Sonnet:**
  - **Plan creation** — Sonnet's superior tool-calling and editorial precision are critical; a bad plan cascades errors
  - Ambiguous requirements needing interpretation
  - Exploratory coding without detailed specifications
  - Tasks requiring nuanced codebase understanding
  - Complex features where the "how" isn't fully defined
  
- 💡 **Key insight**: Codex closes the quality gap when working from detailed plans because the plan eliminates the judgment calls where Sonnet uniquely excels. Your plan-driven workflow (5-layer specification standard) makes Codex viable for execution phases while keeping Sonnet for planning phases.

- 📊 **Cost impact**: Shifting 40% of implementation work from Sonnet to Codex saves ~$50/month ($140 implementation budget → $90 Codex + $50 Sonnet), delivering 70% more input tokens for the same cost.

**Model Selection Decision Tree:**

```
Is it boilerplate, config, or simple scripting?
├── YES → Gemini 3 Flash ($0.50/$3) — fastest iteration, excellent coding performance
└── NO → Continue...

Is it agentic/long-horizon (multi-file refactor, migration, autonomous task)?
├── YES → GPT-5.2 Codex ($1.75/$14) — specialized for sustained coding work
└── NO → Continue...

Does it require deep reasoning (architecture, security, hard bugs)?
├── YES → Claude 4.6 Opus ($5/$25)
│   └── Is it very complex (multi-step logical chains, security analysis)?
│       └── YES → Enable Thinking mode (adds thinking tokens)
└── NO → Claude 4.5 Sonnet ($3/$15) — best balance for standard work

Do you need >200k token context?
├── YES → Enable Max Mode on Sonnet or Gemini 3 Pro (1M context)
└── NO → Default 200k context is sufficient

Is this time-critical (production incident, live demo)?
├── YES → Claude 4.6 Opus (Fast) — $15/$75 — **RARE USE ONLY**
└── NO → Never use Fast mode
```

### 4. Cost Optimization Tactics

Provide actionable rules:
- **Cache leverage**: "Continue conversations rather than starting new ones (cache reads cost 10% of input tokens)"
- **Surgical context**: "Use @file for specific files, avoid @codebase unless truly needed (can double token cost)"
- **Mode matching**: "Use Ask for analysis (2-3x cheaper than Agent), Agent only for execution"
- **Plan-then-execute**: "Always use Plan mode first for complex features (saves 40-60% tokens vs. direct Agent)"
- **Clear between tasks**: "Use /clear command when switching to unrelated work (prevents context bleed)"

### 5. Workflow Templates

For the top 3 most common workflows, provide structured templates:

**Template A: Feature Implementation**
```
Phase 1: Plan (Shift+Tab) with Sonnet 4.5
- Create detailed specification with file paths, interfaces, tests
- Review and edit plan before execution
- Estimated cost: $0.10-0.30

Phase 2: Execute with Gemini 3 Flash or Composer 1
- Feed plan to Agent one task at a time
- Let agent follow mechanical instructions
- Estimated cost: $0.30-1.50 (Flash) or $0.50-2.00 (Composer)

Total: $0.40-1.80 vs $3.00-5.00 without planning
Savings: 60-70% token cost reduction
```

**Template B: Root Cause Analysis & Debugging**
```
Phase 1: Hypothesis Generation (Ask + Sonnet 4.5)
- Generate 3-5 hypotheses
- Estimated cost: $0.03-0.08

Phase 2: Human Review
- Select 1-2 most promising hypotheses
- No cost

Phase 3: Deep Investigation (Debug + Opus with Thinking)
- Use Debug mode for runtime evidence
- Estimated cost: $0.30-1.00

Total: $0.33-1.08 vs $1.50-3.00 starting with Opus
```

**Template C: Architecture Design & Discussion**
```
Phase 1: Ask + Opus 4.6 (Thinking enabled)
- Trade-off analysis, design decisions
- Generate 2-3 architecture options with pros/cons
- Estimated cost: $0.20-0.50

Phase 2: Human Decision
- Select preferred architecture
- No cost

Phase 3: Documentation (Ask + Sonnet)
- Generate Mermaid diagrams, write ADRs
- Estimated cost: $0.10-0.20

Total: $0.30-0.70
```

### 6. Anti-Patterns Section

List common token-wasting mistakes:
- ❌ Using Agent mode for pure analysis tasks
- ❌ Starting with Opus for all work
- ❌ Using @codebase when you know the specific files
- ❌ Creating new conversations for related follow-ups
- ❌ Using Opus (Fast mode) routinely ($15/$75 is for rare emergencies)
- ❌ Leaving Max Mode enabled by default
- ❌ Not reviewing Plan before execution
- ❌ Verbose .cursor/rules that consume input tokens every request

### 7. Budget Tracking Guidance

Provide a monthly allocation recommendation:

| Phase | Budget % | ~Monthly $ | Notes |
|---|---|---|---|
| Implementation | 35% | $140 | Largest volume; use Sonnet as primary, Codex for plan-driven execution (can save $50/month) |
| Testing | 15% | $60 | Iterative cycles; use cheap models |
| Debugging | 15% | $60 | Reserve Opus for hard bugs only |
| Architecture | 10% | $40 | High-stakes decisions justify premium |
| RCA | 10% | $40 | Deep analysis; funnel pattern |
| Planning | 5% | $20 | Plan → Auto execution is efficient |
| PRD | 5% | $20 | Structured generation |
| Brainstorming | 5% | $20 | Cheap models sufficient |
| **Buffer** | 5% | $20 | Unexpected overages |

**Cost Optimization Note**: The Implementation budget ($140) can be optimized by splitting work:
- **Sonnet ($3/$15)** for: Plan creation, ambiguous requirements, exploratory coding (~60% → $84)
- **GPT-5.2 Codex ($1.75/$14)** for: Plan-driven execution, refactors, migrations (~40% → $56)
- This allocation delivers the same quality while saving ~$50/month, providing 70% more input tokens for execution work.

### 8. Progressive Disclosure Links

At the end of SKILL.md, include:

```markdown
## Additional Resources

For detailed model specifications and pricing, see [model-selection-guide.md](model-selection-guide.md)

For plan specification templates that ensure reliable execution, see [plan-templates.md](plan-templates.md)

For example interactions across all workflow phases, see [examples.md](examples.md)
```

## model-selection-guide.md Requirements

This reference file should contain:

1. **Complete model comparison table** with all Cursor models (excluding Grok Code):
   - Gemini 3 Flash, Gemini 3 Pro
   - Composer 1, Auto
   - GPT-5.2, GPT-5.2 Codex
   - Claude 4.5 Sonnet, Claude 4.6 Opus, Claude 4.6 Opus (Fast)
   - For each: Input/Output/Cache costs per 1M tokens, context window sizes (default and Max Mode), capabilities (Agent/Thinking support)
   - Best use cases and when NOT to use each model
   - Performance notes (e.g., "Gemini 3 Flash outperforms Pro on coding benchmarks")

2. **Thinking mode guidance**:
   - Explain it's a mode, not a separate model
   - Works with Claude 4 models and Sonnet 4.5
   - How it works: generates hidden chain-of-thought before final answer
   - Cost: adds "thinking tokens" at output token rate
   - When extended thinking is worth the cost (multi-step reasoning, security analysis, architecture)
   - Tasks that benefit vs. tasks that don't (complex proofs vs. simple generation)
   - How to enable/disable (UI toggle or API parameter)

3. **Model variant distinctions**:
   - GPT-5.2 vs GPT-5.2 Codex: Different models, same price, Codex optimized for agentic coding
   - Gemini 3 Flash vs Pro: Flash better for coding despite being cheaper; Pro for frontier reasoning
   - Opus vs Opus (Fast): Same model, 3x cost for speed boost
   
4. **Sonnet vs Codex decision framework**:
   - Include detailed guidance on when GPT-5.2 Codex can replace Sonnet
   - Scenario-by-scenario analysis with evidence:
     - Standard implementation: Codex viable with detailed plans (saves 35%, <1% quality gap)
     - Plan creation: Keep Sonnet — tool-calling and precision are critical
     - Hypothesis generation: Either works (marginal savings)
     - Documentation: Either works (Gemini 3 Pro also good)
     - Bulk implementation: Codex for plan-driven work gives 70% more input tokens
     - Large codebase: Gemini 3 Pro better (Max Mode, 33% cheaper)
   - Performance benchmarks: Codex ~80% SWE-bench vs Sonnet family ~80.9%
   - Key principle: "Codex closes the quality gap when working from detailed plans because the plan eliminates judgment calls where Sonnet excels"
   - Cost calculation: Shifting 40% of implementation from Sonnet to Codex saves ~$50/month

5. **Auto mode explanation**:
   - What it does (reliability fallback when providers have issues, not intelligent cost optimization)
   - Pricing structure ($1.25/$6.00)
   - When to use vs. manual selection (use Auto when you want unlimited reliability, manual for cost control)

## plan-templates.md Requirements

Provide the **5-Layer Specification Standard** for reliable Agent execution:

```markdown
# Plan Specification Templates for Reliable Execution

## The Quality Challenge

Execution models (Composer, Auto, Sonnet without Thinking) don't "think" — they follow.
Your plan must eliminate the need for judgment calls to ensure bug-free code.

## The 5-Layer Specification Standard

### Layer 1: File-Level Scope (REQUIRED)
Exact file paths to create or modify.

Example:
✅ "Create `src/services/auth_service.py`"
❌ "Add an auth service"

### Layer 2: Interface Contract (REQUIRED)
Function/class signatures with type annotations.

Example:
```python
class TokenValidator:
    def __init__(self, config: TokenConfig): ...
    def validate(self, token: str) -> AuthResult: ...
```

### Layer 3: Behavioral Specification (REQUIRED)
What the code must do, stated as assertions or acceptance criteria.

Example:
- Must return `AuthResult(valid=False, error="expired")` when token is expired
- Must raise `TokenValidationError` if token cannot be decoded

### Layer 4: Integration Points (REQUIRED for multi-file tasks)
Which existing files/functions to call or be called by.

Example:
- Import `TokenValidator` from `@src/utils/token.py`
- This service will be called by `@src/middleware/auth.py`

### Layer 5: Implementation Hints (OPTIONAL)
Algorithm choice, design patterns, anti-patterns to avoid.

Example:
- Follow the same service pattern as `@src/services/payment_service.py`
- Use JWT library's `decode()` method with verify_signature=True

## Complete Task Example

[Provide 2-3 complete task specifications showing all 5 layers]

## Test-First Specification

For maximum reliability, include failing tests as part of the plan:

```markdown
**Tests**: Must pass `@tests/test_token_validator.py`

Create this test file first:
[Include test code]

Then implement the service to make tests pass.
```

## The Two-File State System (Advanced)

[Explain the LTM/STM pattern with implementation_plan.md and implementation_state.md]
```

## examples.md Requirements

Provide complete example interactions for each of the 8 workflow phases:

```markdown
# Example Interactions

## Example 1: Brainstorming & Requirements

**User Query**: "I need to add user authentication to our data pipeline API"

**Skill Response**:
```
📊 **Task Classification**: Brainstorming & Requirements

🎯 **Recommended Approach**:
- **Mode**: Ask (read-only exploration)
- **Model**: Gemini 3 Flash ($0.50/$3) or GPT-5.2 ($1.75/$14)
- **Reasoning**: Mid-tier models handle requirements exploration well; Flash is excellent value

📝 **Prompt Structure**:
"Analyze authentication approaches for a data pipeline API with these constraints:
- Must support both API keys and OAuth2
- Pipeline processes sensitive healthcare data (HIPAA compliance required)
- Current stack: FastAPI, PostgreSQL, Redis
- Need to integrate with existing user management system

Provide:
1. 3-4 viable authentication approaches
2. Pros/cons for each
3. HIPAA compliance considerations
4. Recommended approach with rationale"

💰 **Estimated Cost**: $0.03-0.08

🔄 **Next Steps**:
1. Review approaches with your team
2. Once direction is selected, switch to Plan mode for detailed design
```

[Continue with examples for all 8 phases...]
```

## Key Principles from Cursor Skill Authoring Guide

1. **Concise is Critical**: Keep SKILL.md under 500 lines
2. **Third-Person Description**: Write "Advises on..." not "I can help you..."
3. **Include Trigger Terms**: Description should mention "workflow optimization", "model selection", "cost", etc.
4. **Progressive Disclosure**: Detailed tables and examples go in reference files
5. **No Windows Paths**: Use forward slashes
6. **Consistent Terminology**: Choose one term and stick to it
7. **Specific, Not Vague**: Provide exact recommendations, not "consider using X or Y"

## Success Criteria

The generated skill should enable a user to:
1. **Ask**: "@cost-effective-workflow How should I approach debugging this race condition?"
2. **Receive**: Specific mode + model recommendation, context requirements, prompt template, cost estimate, and alternative approaches
3. **Act**: Switch to recommended mode/model and proceed with clear guidance

The skill should reduce:
- Token waste from suboptimal mode/model choices
- Context overhead from over-attaching files
- Planning failures that lead to rework
- Uncertainty about which approach to take

## Output Format

Generate the complete content for:
1. `SKILL.md` (main file, <500 lines)
2. `model-selection-guide.md` (detailed reference)
3. `plan-templates.md` (specification standards)
4. `examples.md` (8 complete examples)

Ensure all files use markdown formatting, include proper headers, and maintain consistent terminology throughout.

---

## Meta-Guidance for Skill Creation

**Context to Provide**:
- User is on Ultra plan with $400/month budget
- Primary workload: AI/data science projects
- Needs both speed and quality
- Values evidence-based recommendations

**Sources to Reference**:
- Cursor official docs (modes, models, pricing)
- Cursor workshop on model selection (Dec 2025)
- LLM cascade routing research (academic evidence for cheap-then-expensive pattern)
- Community best practices (structured workflows, TDD)
- Anthropic extended thinking documentation
- Gemini 3 Flash coding performance benchmarks (SWE-bench: 78% Flash vs 76.2% Pro)
- GPT-5.2 Codex specialization (agentic coding, long-horizon tasks, ~80% SWE-bench)
- Sonnet vs Codex comparisons:
  - SWE-bench scores: Sonnet family ~80.9%, GPT-5.2 ~80.0%, <1% gap
  - Sonnet advantages: superior tool-calling accuracy, editorial precision, 30hr+ agentic sessions
  - Codex advantages: 42% cheaper input, specialized for sustained agentic work, dynamic thinking time
  - Plan-driven execution reduces the quality gap between models
  - DataStudios comparison (Sonnet editorial discipline vs GPT-5.2 structural control)
  - Composio comparison (Sonnet tool-calling superiority)

**Tone**:
- Professional, concise, actionable
- Evidence-based (cite sources in comments)
- Optimistic about cost savings
- Transparent about limitations
