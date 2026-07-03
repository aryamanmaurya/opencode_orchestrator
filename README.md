# OpenCode Orchestrator  
# Idea from following video: 
https://www.youtube.com/watch?v=ow1we5PzK-o 

A **TDD workflow system** powered by specialized AI agents in [opencode](https://opencode.ai).

As a codebase grows, it becomes hard for AI agents to keep context across sessions. To solve this, each worker agent writes a work report at the end of every phase. These reports persist on disk as a durable record of progress, making the system well-suited for long-running, large-scale projects.


## Architecture

The system uses four specialized agents working in sequence:

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌───────────┐
│ Orchestrator │ ──► │  Test Writer  │ ──► │ Coding Agent │ ──► │ Validator │
│  (primary)   │     │  (subagent)   │     │ (subagent)   │     │(subagent) │
└─────────────┘     └──────────────┘     └──────────────┘     └───────────┘
      │                    │                    │                    │
      │  Never writes      │  Writes failing    │  Implements code   │  Black-box
      │  code; plans,      │  tests from specs  │  to pass tests     │  validation
      │  delegates,        │  (Red phase)       │  (Green phase)     │  against
      │  reviews           │                    │                    │  contract
      └────────────────────┴────────────────────┴────────────────────┘
```

### Agents

| Agent | Mode | Description | Edit Permission |
|-------|------|-------------|----------------|
| **Orchestrator** | `primary` | Plans, delegates, and reviews. Never writes code. | ❌ Deny |
| **Test Writer** | `subagent` | Writes failing tests from specs. Red-phase TDD. | ✅ Allow |
| **Coding Agent** | `subagent` | Implements code to pass existing tests. Green-phase TDD. | ✅ Allow |
| **Validator** | `subagent` | Black-box validation of completed work against contract. | ❌ Deny |

## Workflow

The orchestrated workflow follows a strict **8-step cycle**:

1. **Understand requirements** — analyze mission requirements
2. **Write validation contract** → `contracts/validation-contract.md`
3. **Decompose into features** → `contracts/features.md`
4. **Group into milestones** → `contracts/milestones.md`
5. **Delegate to @test-writer** — write failing tests for each feature
6. **Delegate to @coding-agent** — implement code to make tests pass
7. **Delegate to @validator** — verify implementation against contract
8. **Review validator report** — if failed, create fix feature and loop

## File Structure

```
.
├── opencode.json           # Agent configuration & permissions
├── prompts/
│   ├── orchestrator.md     # Orchestrator system prompt
│   ├── test-writer.md      # Test writer system prompt
│   ├── coding-agent.md     # Coding agent system prompt
│   └── validator.md        # Validator system prompt
├── contracts/              # Generated contracts, features, milestones
├── logs/                   # Reports from each phase
└── README.md
```

## Getting Started

### Prerequisites

- [opencode](https://opencode.ai) installed and configured
- A model provider with access to `opencode/deepseek-v4-flash-free` (or update the `model` field in `opencode.json`)

### Usage

1. **Clone or copy** this configuration into your project:
   ```bash
   cp -r opencode-orchestrator /path/to/your/project/.opencode/
   ```

2. **Customize** the configuration:
   - Update `opencode.json` to use your preferred model(s)
   - Modify agent prompts in `prompts/` to fit your project's domain

3. **Run the workflow** — the Orchestrator will guide the cycle:
   ```
   opencode
   ```

## Agent Rules

- **Orchestrator**: Never writes code; always reads latest reports from `logs/` before delegating.
- **Test Writer**: Never modifies implementation; tests must be deterministic.
- **Coding Agent**: Never modifies tests; implements minimal code (no gold-plating).
- **Validator**: Never modifies code; never reads implementation trajectory; strict pass/fail per assertion.

## License

This project is provided as a template for structuring opencode-based development workflows. Feel free to adapt it to your needs.
