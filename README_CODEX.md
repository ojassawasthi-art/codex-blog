# Codex Blog


A Codex-oriented adaptation of the open-source Claude Blog repository. It keeps the upstream workflows, references, scripts, templates, and history, and adds a Codex project skill that explains how to use those materials from Codex.


## Use it with Codex


1. Clone this repository and open its root folder in Codex.
2. Ask naturally for the work you want. Examples:
   - "Use Codex Blog to research and draft an article about [topic] for [audience]."
   - "Review this post for factual accuracy, SEO, and readability."
   - "Build a content brief and outline for [keyword]."
3. Codex should follow the repository guidance in AGENTS.md and load .agents/skills/codex-blog/SKILL.md. That skill routes the request to the relevant workflow under skills/.
4. Review the output and any checks Codex could not perform before publishing.


## What's included


- The complete upstream repository and its commit history.
- A Codex project skill at .agents/skills/codex-blog/SKILL.md.
- Repository-specific Codex instructions in AGENTS.md.
- The original Claude Blog README, source workflows, license, and NOTICE are retained.


## Compatibility notes


The upstream project was designed for Claude Code. Its slash commands (such as /blog write), Claude-specific agents, plugin installer, and provider integrations do not become Codex features by copying the repository. In Codex, use natural language prompts and the Codex skill to apply the portable workflow materials. Scripts, rendering, image generation, external services, and publishing are available only when their dependencies and access are configured in your environment. The skill directs Codex to disclose unavailable checks and never claim tools ran when they did not.


This repository is an adapter and workflow port, not a complete reimplementation of every Claude Code integration.


## Workflows


Writing and rewriting; briefs and outlines; strategy, calendars, topic clusters and discourse; content analysis, audits, fact-checks, decay and cannibalization; SEO, GEO, schema and Google guidance; brand, voice and personas; translation, localization and multilingual QA; repurposing and taxonomy; images, charts and audio; NotebookLM workflows.

The [Codex capability map](docs/CODEX-CAPABILITIES.md) covers all 30 upstream user-facing workflows plus the internal chart workflow, with a natural-language example, source guide, and Codex compatibility notes for each. Ask for any workflow in plain language; the original /blog commands are not Codex slash commands.


See the upstream [README](README.md), [command reference](docs/COMMANDS.md), and [license](LICENSE). The original project is by Agrici Daniel and contributors and is licensed under MIT; see NOTICE for third-party attributions.

