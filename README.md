# AI Engineering Kit

> Build software with AI the same way experienced engineering teams build software together.

AI Engineering Kit is an open-source knowledge base, playbook, and standards library for AI-assisted software development.

Unlike collections of prompts or model-specific rules, this repository focuses on **engineering knowledge** that can be shared between humans and AI coding agents.

The goal is simple:

> Make AI think more like an experienced software engineer.

---

## For AI agents

Start at **[`AGENTS.md`](AGENTS.md)**. It defines how to consume this repository:
find a `ready` document via [`knowledge/INDEX.json`](knowledge/INDEX.json), follow the
matching guide in [`knowledge/workflows/`](knowledge/workflows/), and self-verify with
each topic's checklists. Tool-native entrypoints (`CLAUDE.md`, `GEMINI.md`,
`.github/copilot-instructions.md`, `.cursor/rules/`, `.clinerules`) all redirect there.

## Repository layout

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Canonical entrypoint for AI coding agents. |
| `knowledge/` | The knowledge base (topics, workflows, principles) + `INDEX.json`/`INDEX.md`. |
| `agents/` | Tool-specific integration notes. |
| `docs/structure/` | Frozen canonical structure spec and file list. |
| `scripts/` | Metadata + index generators (`inject-frontmatter.py`, `build-index.py`). |

---

## Why this project exists

Modern AI tools are incredibly capable, yet they often struggle with engineering consistency.

Typical problems include:

- creating duplicate components instead of reusing existing ones;
- making unrelated changes while fixing a bug;
- ignoring project architecture;
- introducing inconsistent naming;
- breaking design systems;
- prioritizing implementation over understanding;
- producing code that works but is difficult to maintain.

These issues are rarely caused by a lack of coding ability.

They are usually caused by a lack of **shared engineering context**.

AI Engineering Kit provides that context.

---

## What this repository is

AI Engineering Kit is a collection of:

- Engineering principles
- Decision frameworks
- Architecture guides
- Technology playbooks
- Development checklists
- Code review standards
- Prompt templates
- AI agent integrations
- Real-world examples

The repository is designed to be useful for both software engineers and AI coding agents.

---

## What this repository is NOT

AI Engineering Kit is **not**:

- a prompt library;
- a replacement for official documentation;
- a framework;
- a coding standard for a single language;
- a collection of AI hacks;
- a replacement for engineering judgment.

Instead, it provides reusable engineering knowledge that helps both humans and AI make better technical decisions.

---

## Core philosophy

This project is based on one simple idea:

> AI should not replace engineering thinking. It should amplify it.

Rather than teaching AI how to generate code, this repository teaches AI how experienced engineers approach problems.

The emphasis is on:

- understanding before implementation;
- consistency over cleverness;
- maintainability over shortcuts;
- evidence over opinion;
- reusable knowledge over model-specific prompts.

---

## Who this repository is for

AI Engineering Kit is intended for:

- Software Engineers
- Senior Engineers
- Tech Leads
- Engineering Managers
- Solution Architects
- AI-assisted development teams
- Open-source maintainers

Whether you use Cursor, Claude Code, Codex, GitHub Copilot, Gemini CLI, Cline, or another AI coding assistant, the engineering principles remain the same.

---

## Design principles

Every document in this repository follows the same principles.

Knowledge should be:

- practical;
- verifiable;
- technology-agnostic whenever possible;
- supported by engineering reasoning;
- easy for both humans and AI to understand.

Documentation is written for engineers first.

AI agents consume the same documentation naturally instead of relying on prompt engineering.

---

## Repository status

AI Engineering Kit is currently under active development.

The current coverage is strongest for web/backend development, CI/CD, cloud,
containers, security, testing, and common engineering workflows. It is not a
universal standard for every language or platform: when a stack is not covered,
agents should use the general engineering principles together with the target
repository's code, tests, conventions, and official documentation.

A document marked `ready` is structurally complete, not automatically proven in
every supported tool or runtime. The separate `maturity` field records whether a
document is `unverified`, `reviewed`, or `validated`; reviewed and validated
claims require dated evidence and source provenance.

Community feedback and contributions are welcome as the project evolves.

---

## License

[MIT](LICENSE). You may use, copy, modify and redistribute the knowledge base and scripts, including commercially, as long as the copyright notice is kept.
