# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom-agent team in the GitHub Copilot CLI running in a Codespace.

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) coordinates the specialist agents, turns the plan into phased work, delegates explicit file scopes, and verifies the integrated result. It is defined at `.github/agents/orchestrator.agent.md`.
- **Planner** (`Claude Opus 5.5 (copilot)`) researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. It is defined at `.github/agents/planner.agent.md`.
- **Designer** (`Gemini 3.7 Flash (copilot)`) defines the dashboard's UI/UX, accessibility, information hierarchy, responsive behavior, visual styling, and Project Pulse design patterns. It is defined at `.github/agents/designer.agent.md`.
- **Coder** (`GPT-5.5 (copilot)`) implements the dashboard and runnable application support, including testable logic, configuration, and launch setup. It is defined at `.github/agents/coder.agent.md`.
