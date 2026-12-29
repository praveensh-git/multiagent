# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard work.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, splits work into dependency-aware phases, assigns non-overlapping file scopes, and verifies the integrated result. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Designs the dashboard UI/UX, visual hierarchy, responsive behavior, accessibility, status treatments, project cards, and polished Project Pulse styling. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app configuration with clear structure, deterministic behavior, explicit errors, and testable validation. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |

The Orchestrator starts with the Planner's repository assessment, assigns separate implementation phases and file scopes to the Designer and Coder, and verifies the integrated dashboard. The Planner does not implement, while the Designer and Coder remain responsible for their respective UI and code assignments.
Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.