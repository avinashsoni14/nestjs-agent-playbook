# NestJS Agent Playbook

Reusable instruction files that make AI coding agents (Claude Code, GitHub Copilot, Codex, Cursor) work like a team member on a NestJS + MongoDB financial backend: folder structure, layering, naming, guard rails, testing conventions, and a PR review skill built from real reviewer feedback.

**🗺️ Visual guide:** [What's where in this playbook](https://claude.ai/artifact/14RRhHhVuCqkPo2tHxMGp8), an overview of each file and how they fit together.

> These are templates. Replace every `<placeholder>` (e.g. `<your-service>`, `<module>`, `<entity>`) with your project's own names before use.

## What's inside

| File | Read by | Purpose |
|---|---|---|
| `AGENTS.md` | Copilot, Codex, Cursor, Claude Code (via CLAUDE.md) | Onboarding contract: workflow, structure, naming, layering, patterns, anti-patterns, guard rails, testing and git conventions |
| `CLAUDE.md` | Claude Code | One-line import of `AGENTS.md` so Claude reads the same rules |
| `.github/copilot-instructions.md` | GitHub Copilot (chat, coding agent, code review) | Coding standards with examples: type safety, immutability, read-only DAOs, schema rules, money rounding, review checklist |
| `.claude/skills/pr-review/SKILL.md` | Claude Code skill | Reviewer mindset: the questions reviewers repeatedly ask, plus a PR description checklist |
| `.github/agents/agent-creator.agent.md` | Copilot custom agents | Interviews you about a new agent's scope and writes a production-ready `*.agent.md` |

## How to use

1. Copy these files into the root of your NestJS repo, keeping the same paths.
2. Search for `<` placeholders and replace them with your project's names, paths and helpers.
3. Make sure `CLAUDE.md` and `.claude/` aren't in your `.gitignore`.
4. Commit — your AI tools will pick the files up automatically.

## Ideas to extend

- Feed the `pr-review` questions into your CI AI review prompt so its comments match what human reviewers ask.
- Add specialist agents (integration-test writer, data seeder, logging refactor) under `.github/agents/`.

## License

MIT
