# Codex Blog


<p align="center"><strong>A practical blog research, writing, and review workflow for Codex.</strong><br />Turn a clear brief into a sourced draft you can inspect, refine, and publish on your terms.</p>


<p align="center"><img src="assets/readme/codex-hero.svg" width="100%" alt="Codex Blog workflow: a prompt moves through research, drafting, and review." /></p>


<p align="center">
  <a href="https://github.com/ojassawasthi-art/codex-blog"><img src="https://img.shields.io/github/stars/ojassawasthi-art/codex-blog?style=flat-square&color=8a7cff" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/badge/Codex-project%20skill-7168ef?style=flat-square" alt="Codex project skill" />
  <img src="https://img.shields.io/badge/license-MIT-46b8a9?style=flat-square" alt="MIT license" />
</p>


Codex Blog adapts the portable workflows and content tools from [Agrici Daniel’s Claude Blog](https://github.com/AgriciDaniel/claude-blog) for a Codex project. It includes a Codex skill and repository guidance so you can ask for blog work in natural language and get a more deliberate process for research, drafting, and review.


## Start with Codex


Clone the repository and open its folder in Codex:


```bash
git clone https://github.com/ojassawasthi-art/codex-blog.git
cd codex-blog
```


Then ask for the result you need:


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


## What is Codex-native, and what is upstream
