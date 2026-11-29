

> Use Codex Blog to research and draft a practical guide to local SEO for independent cafés. Cite the sources for current claims, write for café owners, and give me the draft plus a short fact-check list.




Other prompts:




- “Build a content brief and outline for **[keyword]** for **[audience]**.”
- “Review this article for accuracy, search intent, clarity, and weak sections. Suggest edits before changing the file.”
- “Refresh this post using current evidence. Keep its voice and structure, and list what changed.”
- “Adapt this article for **[language or market]**. Preserve links, meaning, and formatting.”




Codex uses the project instructions in [AGENTS.md](AGENTS.md) and the [Codex Blog skill](.agents/skills/codex-blog/SKILL.md). Review sources and output before publishing.




## The workflow




![Animated preview of a Codex prompt moving through briefing, research, story shaping, and review.](assets/readme/codex-workflow.gif)




The skill guides Codex through an editorial loop:




1. **Understand the brief** — clarify the audience, purpose, format, and constraints.
2. **Research carefully** — gather relevant evidence when browsing tools are available; keep sources and dates attached to current claims.
3. **Draft for readers** — lead with a useful answer, organize the piece, and match the requested voice.
4. **Review and refine** — check claims, structure, readability, and on-page SEO; surface anything that still needs human verification.




![Animated preview of an article draft and a transparent review loop.](assets/readme/codex-review-loop.gif)




## What it can help with




Use natural-language requests for:




- **Planning:** briefs, outlines, content strategy, calendars, topic clusters, and audience or brand voice guidance.
- **Writing:** new posts, rewrites, refreshes, summaries, and repurposing for other channels.
- **Quality:** fact-checking, source review, SEO and AI-answer readiness, content audits, decay, and keyword cannibalization.
- **Publishing preparation:** schema suggestions, translations and localization, taxonomy, charts, images, and audio workflows.




The full suite includes all 30 user-facing upstream workflows, the internal chart workflow, article templates, references, and local scripts. See the [Codex capability map](docs/CODEX-CAPABILITIES.md) for every natural-language route and what works in Codex versus requiring a separate integration.




## What Codex can use directly

The Codex-native layer is the project guidance in AGENTS.md and the Codex Blog skill: it routes natural-language requests through the preserved workflows and repository materials. Research, writing, templates, references, and local scripts come from the upstream project. Claude-only commands, plugin hooks, and external account actions need a Codex-compatible tool or separate setup; this repository does not supply third-party credentials.

## Compare with Claude Blog


See [the feature and compatibility comparison](docs/CODEX-COMPARISON.md) for the upstream workflows Codex keeps, Codex-specific additions, and integrations that still require setup.
