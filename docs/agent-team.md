# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into delegated phases and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies risks and dependencies, and produces an ordered implementation plan without writing code. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and the polished visual design of the dashboard. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements assigned application code and support configuration, keeps behavior explicit and testable, and validates completed changes. | `.github/agents/coder.agent.md` |
