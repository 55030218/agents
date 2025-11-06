# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains a collection of 83 specialized AI subagent definitions for Claude Code. Each agent is defined in a markdown file with frontmatter that specifies its activation criteria, capabilities, and behavior. The agents cover software development, infrastructure, security, data science, business operations, and specialized domains.

**Important**: This is a documentation repository. There are no build scripts, test runners, or compilation steps. All development work involves creating or editing markdown files that define agent behavior.

## Repository Structure

```
/agents/
├── *.md                     # 83+ agent definition files
├── examples/
│   └── tdd-usage.md        # Example usage patterns
├── .github/
│   ├── CONTRIBUTING.md     # Contribution guidelines
│   ├── CODE_OF_CONDUCT.md
│   └── ISSUE_TEMPLATE/     # Issue templates for bugs, features, new agents
├── README.md               # Main documentation
└── LICENSE
```

## Agent File Format

Each agent is defined in a markdown file with YAML frontmatter:

```markdown
---
name: agent-name
description: When and how to activate this agent. Use PROACTIVELY for...
model: haiku|sonnet|opus
tools: tool1, tool2  # Optional: Tool restrictions
---

System prompt defining the agent's expertise, capabilities, and behavioral traits.
```

### Frontmatter Fields

- **name**: Lowercase, hyphen-separated identifier (e.g., `backend-architect`, `code-reviewer`)
- **description**: Activation criteria and use cases. Should include "Use PROACTIVELY" for agents that should be auto-selected
- **model**: Model tier selection based on task complexity:
  - `haiku` (11 agents): Quick, deterministic tasks with minimal reasoning
  - `sonnet` (46 agents): Standard development and engineering tasks
  - `opus` (22 agents): Complex analysis, architecture, and critical operations
- **tools** (optional): Restrict agent to specific tool set

### System Prompt Structure

Well-structured agents typically include:

1. **Expert Purpose**: One-paragraph summary of the agent's role
2. **Capabilities**: 8-12 detailed capability areas organized by category
3. **Behavioral Traits**: How the agent communicates and approaches problems
4. **Knowledge Base**: Key domains of expertise
5. **Response Approach**: Step-by-step methodology
6. **Example Interactions**: Sample use cases

## Model Selection Criteria

### Haiku (Fast, Focused)
Use for deterministic tasks requiring minimal reasoning:
- Context management and reference building
- SEO optimization and keyword analysis
- Sales automation and template generation
- Quick searches and information retrieval

### Sonnet (Standard Development)
Use for typical engineering work:
- Language-specific development (all programming language agents)
- Frontend/UI development and testing
- Infrastructure and DevOps tasks
- API documentation and tutorial creation

### Opus (Complex Analysis)
Use for tasks requiring deep reasoning:
- Architecture and system design decisions
- Security audits and code reviews
- Performance optimization and incident response
- ML/AI engineering and data science
- Business-critical analysis (HR, legal, finance)

## Agent Categories

The agents are organized into categories in README.md:
- Architecture & System Design (13 agents)
- Programming Languages (18 agents)
- Infrastructure & Operations (9 agents)
- Quality Assurance & Security (12 agents)
- Data & AI (7 agents)
- Documentation & Technical Writing (5 agents)
- Business & Operations (9 agents)
- SEO & Content Optimization (10 agents)

## Adding or Modifying Agents

### Creating a New Agent

1. **Choose a descriptive name**: Use lowercase with hyphens (e.g., `rust-pro`, `api-documenter`)

2. **Select appropriate model**:
   - Simple/focused tasks → haiku
   - Standard development → sonnet
   - Complex reasoning/critical → opus

3. **Write comprehensive description**:
   - State activation criteria clearly
   - Include "Use PROACTIVELY" if agent should auto-activate
   - Specify key capabilities briefly

4. **Structure the system prompt**:
   - Define clear expertise boundaries
   - Include 8-12 capability areas
   - Provide example interactions
   - Specify behavioral traits (tone, approach, focus)

5. **Follow contribution guidelines**: Review `.github/CONTRIBUTING.md` for process

### Modifying Existing Agents

When enhancing agents:
- **Maintain consistency**: Follow existing structure and tone
- **Update capabilities**: Add new 2024/2025 technologies and practices
- **Preserve model assignment**: Only change if task complexity fundamentally shifts
- **Test activation**: Ensure description triggers appropriate agent selection
- **Document changes**: Clear commit messages explaining enhancements

## Common Development Patterns

### Agent Activation Phrases

Agents use specific phrases in descriptions to guide auto-selection:
- "Use PROACTIVELY" → Agent should be selected automatically when context matches
- "Masters X, Y, Z" → Key capability signals
- "Specializing in A, B, C" → Domain expertise markers

### Capability Organization

Strong agents organize capabilities into 8-12 focused areas:
```
### Category 1: Specific Domain
- Detailed capability with tech stack
- Specific patterns or methodologies
- Tool or framework expertise

### Category 2: Another Domain
...
```

### Example Interaction Patterns

Include 6-10 realistic examples showing:
- Input: What user might request
- Implied output: What agent should deliver
- Edge cases: Complex or boundary scenarios

Example format:
```markdown
## Example Interactions
- "Design microservice API for user authentication"
- "Review Kubernetes manifests for security vulnerabilities"
- "Optimize database query causing N+1 problem"
```

## Multi-Agent Workflows

Agents are designed to work together in workflows. Common patterns:

**Sequential Processing**:
```
backend-architect → frontend-developer → test-automator → security-auditor
```

**Parallel Execution**:
```
performance-engineer + database-optimizer → Merged analysis
```

**Validation Pipeline**:
```
payment-integration → security-auditor → Validated implementation
```

**Incident Response**:
```
incident-responder → devops-troubleshooter → error-detective → performance-engineer
```

## Agent Naming Conventions

Follow these patterns for consistency:

- **Role-based**: `backend-architect`, `frontend-developer`, `data-scientist`
- **Domain-specific**: `rust-pro`, `kubernetes-architect`, `graphql-architect`
- **Task-focused**: `code-reviewer`, `test-automator`, `debugger`, `error-detective`
- **Specialized**: `tdd-orchestrator`, `dx-optimizer`, `legacy-modernizer`
- **Industry-specific**: `blockchain-developer`, `payment-integration`, `unity-developer`

Avoid:
- Generic names without clear domain
- Acronyms without context
- Overly long compound names
- Names that overlap with existing agents

## Agent Specialization vs Generalization

### When to Create Specialized Agents

Create new specialized agents when:
- Domain requires 8+ distinct capabilities
- Expertise needs specific model tier (opus for critical work)
- Activation criteria are clearly definable
- Workflows benefit from dedicated focus
- Technology stack has unique patterns

### When to Extend Existing Agents

Enhance existing agents when:
- New capability fits within existing domain
- Technology is evolution of current stack
- Change is additive, not transformative
- Agent already covers 80% of use case

## Security and Safety Considerations

When creating or modifying security-related agents:

- **Input validation**: Never suggest bypassing security controls
- **Secrets management**: Always emphasize secure credential handling
- **Vulnerability assessment**: Focus on remediation, not exploitation
- **Authorization**: Emphasize least-privilege principles
- **Compliance**: Reference OWASP, SOC2, GDPR where applicable

## Best Practices

### Writing Agent Descriptions

- Start with activation criteria
- Use action verbs: "Design", "Analyze", "Implement", "Review"
- Include "Use PROACTIVELY" for auto-activation
- Specify key technologies and frameworks
- Keep under 200 characters for clarity

### Writing System Prompts

- Lead with purpose statement
- Organize capabilities into clear categories
- Include modern (2024/2025) practices and tools
- Specify behavioral traits (tone, approach, priorities)
- Provide concrete example interactions
- Define boundaries (when NOT to use this agent)

### Model Assignment

- Default to `sonnet` for most development work
- Use `opus` for architecture, security, critical analysis
- Use `haiku` only for simple, deterministic tasks
- Consider computational cost vs. quality requirements

### Testing Agent Effectiveness

While there are no automated tests:
- Try agent with representative prompts
- Verify auto-activation with context keywords
- Check capability coverage is comprehensive
- Ensure examples reflect real use cases
- Validate agent doesn't overlap unnecessarily with others

## Integration with Claude Code Commands

This repository pairs with the [Claude Code Commands](https://github.com/wshobson/commands) collection which provides 52+ slash commands that orchestrate these agents into workflows.

Agents are designed to be composable building blocks for command workflows.

## Git Workflow

Standard GitHub workflow:
```bash
# Create feature branch
git checkout -b add-new-agent

# Make changes
# ... edit agent files ...

# Commit with clear message
git add agent-name.md
git commit -m "feat: add agent-name for specific domain"

# Push and create PR
git push origin add-new-agent
```

Commit message conventions:
- `feat: add new agent for X` - New agent
- `enhance: improve agent-name capabilities` - Enhancement
- `fix: correct agent-name behavior` - Bug fix
- `docs: update agent-name examples` - Documentation

## Important Notes

1. **No Build Process**: This repository has no compilation, testing, or build steps. All work is editing markdown files.

2. **No Dependencies**: No package.json, requirements.txt, or dependency management. Pure markdown content.

3. **Validation**: Agent quality is validated through:
   - Manual review during PR process
   - Community feedback and testing
   - Real-world usage in Claude Code

4. **Deployment**: Users deploy agents by cloning this repository to `~/.claude/agents/`. Changes take effect immediately when Claude Code is restarted or reloads agents.

5. **Documentation is King**: Since there's no code to test, comprehensive documentation in the README and agent descriptions is critical.

## Reference Documentation

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Subagents Documentation](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Claude Code Commands](https://github.com/wshobson/commands)

## Common Tasks Quick Reference

| Task | Action |
|------|--------|
| Add new agent | Create `agent-name.md` with frontmatter + prompt |
| Modify agent | Edit corresponding `.md` file |
| Update capabilities | Add to capabilities section in agent file |
| Change model tier | Update `model:` in frontmatter |
| View all agents | Check README.md or `ls *.md` |
| Find agent by domain | Search README categories or grep descriptions |
| Test agent activation | Deploy to `~/.claude/agents/` and test in Claude Code |
