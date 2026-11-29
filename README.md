<!--
  Codex Blog: Codex-oriented adaptation of Claude Blog's portable editorial workflows.
  Research, briefs, outlines, writing, fact-checking, SEO, audits, refreshes,
  localization, schema, media preparation, and publishing support through Codex.
  The repository includes Codex project guidance plus the upstream workflow library.
-->

<p align="center"><img src="assets/readme/codex-hero.svg" width="1200" alt="Codex Blog: a prompt moves through research, writing, review, and a ready-to-inspect draft." /></p>

<h1 align="center">Codex Blog</h1>

<p align="center">
  <b>A complete blog research, writing, and review workflow for Codex.</b><br />
  Start with a topic. Get a sourced, structured draft and a clear account of what was checked.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#see-it-in-action">Demo</a> ·
  <a href="#workflows">Workflows</a> ·
  <a href="#meet-the-specialist-guides">Specialist guides</a> ·
  <a href="#pricing-and-dependencies">Pricing</a> ·
  <a href="#how-a-post-is-prepared">How it works</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="https://github.com/ojassawasthi-art/codex-blog/actions"><img src="https://img.shields.io/github/actions/workflow/status/ojassawasthi-art/codex-blog/ci.yml?branch=main&label=CI" alt="CI status" /></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Codex-project%20skill-7168ef?style=flat-square" alt="Codex project skill" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent%20Skills-compatible-2563eb?style=flat-square" alt="Agent Skills compatible" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
  <a href="https://github.com/ojassawasthi-art/codex-blog/stargazers"><img src="https://img.shields.io/github/stars/ojassawasthi-art/codex-blog?style=flat-square" alt="GitHub stars" /></a>
</p>

**Codex Blog is an open-source editorial toolkit for Codex.** It adapts the portable workflows and content tools from [Agrici Daniel’s Claude Blog](https://github.com/AgriciDaniel/claude-blog) for Codex projects. Ask for blog work in natural language; the project instructions and Codex Blog skill route the request to the matching workflow and reference material.

The repository preserves the upstream workflow library, templates, references, scripts, and specialist role guides. Codex uses its own project skill and repository guidance. Claude Code slash commands, plugin lifecycle, and callable Claude agents are not turned into Codex features.

What you get:

- **A complete editorial workflow.** Plan, research, draft, revise, fact-check, and prepare posts for review.
- **Evidence-aware writing.** Ask Codex to attach sources to current claims and flag details it could not verify.
- **A reusable quality rubric.** Review content, SEO, evidence, technical details, and AI-answer readiness; scores are editorial guidance, not ranking predictions.
- **A broad workflow library.** Thirty user-facing workflow routes cover strategy, content briefs, audits, translations, media preparation, and more.
- **Local project materials.** Templates, reference guides, helper scripts, and five specialist role descriptions stay in the repository.

## See it in action

The animations below use Codex Blog's own visuals and show the workflow in a Codex project:

![Animated preview of a Codex prompt moving through briefing, research, story shaping, and review.](assets/readme/codex-workflow.gif)

![Animated preview of an article draft and a transparent review loop.](assets/readme/codex-review-loop.gif)

For a side-by-side feature and compatibility breakdown, see the [Claude Blog vs Codex Blog comparison](docs/CODEX-COMPARISON.md).

## Install

You need Codex and Git. Python 3.11 or newer is optional for local analysis and helper scripts. Some scripts also need packages from requirements.txt or optional extras in pyproject.toml.

Clone the repository and open its root folder in Codex:

    git clone https://github.com/ojassawasthi-art/codex-blog.git
    cd codex-blog

The project includes AGENTS.md and the Codex project skill at .agents/skills/codex-blog/SKILL.md. Start a Codex session in this folder and ask for the outcome you need. No Claude plugin installation is required.

To use it from another Codex project, install the skill in that project’s .agents/skills/ directory and bring along the matching upstream workflow library under skills/, plus any references, templates, and scripts your tasks require. The full project is the simplest way to keep those paths and instructions together. Codex project skills and user-wide skills are documented in the [Codex skills guide](https://developers.openai.com/api/reference/cli).

Install Python dependencies only if the selected local script needs them:

    python3 -m pip install -r requirements.txt

Review a script’s help and dependencies before running it. Rendering, screenshots, API access, media generation, and publishing may require additional packages, tools, credentials, or account setup.

### Your first Codex Blog request

Try a prompt like this:

    Use Codex Blog to research and draft a practical guide to local SEO for independent cafés. Cite current claims, write for café owners, and give me the draft plus a short fact-check list.

Other examples:

- “Build a content brief and outline for [keyword] for [audience].”
- “Review this article for accuracy, search intent, clarity, and weak sections. Suggest edits before changing the file.”
- “Refresh this post using current evidence. Keep its voice and structure, and list what changed.”
- “Translate this article into [language] while preserving its frontmatter, links, schema, and formatting.”

Codex follows the repository instructions in [AGENTS.md](AGENTS.md) and the [Codex Blog skill](.agents/skills/codex-blog/SKILL.md). Review the sources and output before publishing.

## Workflows

The full reference is in [docs/CODEX-CAPABILITIES.md](docs/CODEX-CAPABILITIES.md). The workflows below are task modes you request in plain language; they are not Codex slash commands.

### Write and shape

| Ask Codex to… | Workflow |
|---|---|
| Write a new researched article | Write |
| Rewrite or refresh an existing post | Rewrite |
| Analyze one post or a batch | Analyze |
| Create a detailed content brief | Brief |
| Generate an intent-led outline | Outline |
| Learn a writing-style profile from supplied samples | Style |
| Create or manage a writing persona | Persona |
| Draft brand and voice context files | Brand |

### Plan and research

| Ask Codex to… | Workflow |
|---|---|
| Develop blog positioning and strategy | Strategy |
| Build a monthly or quarterly editorial calendar | Calendar |
| Plan a topic cluster and supporting articles | Cluster |
| Research recent public discussion around a topic | Discourse |
| Apply the evidence-led FLOW framework | FLOW |
| Ask a NotebookLM notebook, if a supported connection is available | NotebookLM |

### Quality and search

| Ask Codex to… | Workflow |
|---|---|
| Check titles, metadata, headings, links, and on-page SEO | SEO check |
| Create post-level JSON-LD schema | Schema |
| Assess structure and evidence for AI-answer readiness | GEO |
| Audit a blog directory | Audit |
| Fact-check cited claims against accessible sources | Fact-check |
| Find keyword overlap between posts | Cannibalization |
| Identify content decay from supplied performance exports | Decay |
| Pull Google performance data when credentials and tools are configured | Google |

### Languages, media, and distribution

| Ask Codex to… | Workflow |
|---|---|
| Translate an article while preserving its structure | Translate |
| Localize an article for a named market | Localize |
| Plan a multilingual article and hreflang setup | Multilingual |
| Audit a multilingual content directory | Locale audit |
| Prepare an image or hero concept using an available image tool | Image |
| Prepare narration text or use a configured text-to-speech provider | Audio |
| Turn an article into channel-specific drafts | Repurpose |
| Suggest or audit a site's tags and categories | Taxonomy |

The full set has 30 user-facing workflows. The internal chart workflow helps turn supplied data into an accessible chart; it is called from writing and rewriting tasks rather than requested as a separate upstream command.

## Meet the specialist guides

The repository includes five specialist role files. They are source guidance and review checklists for Codex. They do not create callable Codex subagents by themselves.

| Guide | Focus |
|---|---|
| [Researcher](agents/blog-researcher.md) | Current sources, evidence quality, images, and content gaps |
| [Writer](agents/blog-writer.md) | Answer-first structure and sourced claims |
| [SEO](agents/blog-seo.md) | Search titles, metadata, headings, links, and technical elements |
| [Reviewer](agents/blog-reviewer.md) | Editorial score, prioritized issues, and blocking concerns |
| [Translator](agents/blog-translator.md) | Natural translations that preserve meaning and formatting |

Codex can use these files as task-specific guidance. If the active Codex environment supports subagents, it can delegate when useful; otherwise, it should work through the relevant checklist directly and never claim that a separate agent reviewed the draft.

Who it is for:

- **Bloggers and solo founders** who want a repeatable research and editing process.
- **Content and SEO teams** that want drafts reviewed with a consistent rubric.
- **Agencies and publishers** handling multiple brands, formats, and languages.
- **Developers** who want local scripts and source material they can inspect and adapt.

## Pricing and dependencies

The repository is MIT-licensed and has no separate license fee. Your Codex plan, API usage, optional tools, hosting, and provider charges depend on the services you choose and your own accounts.

| Option | What to expect |
|---|---|
| Codex Blog repository | Open-source workflow guides, templates, scripts, and project skill |
| Local analysis and helpers | Python and the dependencies needed by the selected script |
| Browsing and connected data | Requires an available Codex tool, connection, or supplied export |
| Generated images or audio | Requires an available provider; some providers charge per use |
| CMS changes or publishing | Requires configured access and a user-reviewed publishing step |

No external API is required just to read the repository or ask Codex for a draft from material you provide. Optional integrations and paid calls are not included with the repository.

## How a post is prepared

A full article task can follow the upstream five-check delivery process, adapted to the tools that are actually available:

1. **Capability.** Confirm that the needed research, writing, rendering, media, and review tools exist. Name anything unavailable before treating the task as complete.
2. **Format.** Preserve the site's Markdown, MDX, HTML, frontmatter, and style; remove unresolved placeholders.
3. **Visual.** Inspect rendered output and useful viewport sizes when a renderer is configured. Otherwise, say that visual inspection was unavailable.
4. **Review.** Review the actual draft using the repository rubric: content quality (30), SEO (25), evidence and E-E-A-T (15), technical elements (15), and AI-answer readiness (15). A score of 90 or higher with no critical issue is an editorial goal, not a promise of search performance. Do not claim an independent agent reviewed the draft unless one did.
5. **Links and assets.** Check links, images, schema, and source claims to the extent the available tools allow.

The local preflight has repository-specific inputs. Review its options first with:

    python3 scripts/blog_preflight.py --help

The exact checks that run depend on the installed packages and project setup. Do not skip a blocking result silently or present an unavailable check as passed.

<details>
<summary><b>Example review summary</b> (illustrative format)</summary>
<br />

This is a sample layout, not a review of a real article:

    ## Quality Review: Example Article
    Overall: 94/100 — sample score
    Content quality: 28/30 · SEO: 24/25 · Evidence: 14/15
    Technical: 14/15 · AI-answer readiness: 14/15
    Critical issues: none reported in this example

A score is only meaningful when Codex actually reviewed the specific draft. Record unavailable checks and verify sources before publishing.

</details>

## FAQ

<details>
<summary><b>Is Codex Blog free?</b></summary>
<br />

The repository is MIT-licensed and does not charge a separate fee. Codex access, API usage, optional image or audio providers, and other connected services may have their own costs.

</details>

<details>
<summary><b>Can it prevent made-up statistics?</b></summary>
<br />

It can make evidence checks part of the workflow: ask for sources and dates, then verify each claim against accessible source pages. No model can guarantee that every claim is correct. Read the cited sources and review the final post before publishing.

</details>

<details>
<summary><b>Do I need API keys?</b></summary>
<br />

No keys are needed to clone the repository or ask Codex to work with material you provide. Google performance data, NotebookLM access, generated images, audio, and CMS actions require their own compatible tools, accounts, and sometimes API credentials.

</details>

<details>
<summary><b>Will my post rank or be cited by AI answers?</b></summary>
<br />

No workflow can promise rankings, traffic, rich results, or citations in ChatGPT, Google AI Overviews, Perplexity, or Gemini. Codex Blog can help improve structure, sourcing, schema, and readability and can report a heuristic AI-answer readiness score.

</details>

<details>
<summary><b>How is this different from asking Codex to write a post?</b></summary>
<br />

A one-line prompt can produce a draft. Codex Blog adds reusable workflow guidance for briefing, research, outlines, source checking, editing, SEO, translations, audits, and other tasks around that draft. The result still depends on the tools and inputs available in your Codex session.

</details>

<details>
<summary><b>Does it work with WordPress, Next.js, or Hugo?</b></summary>
<br />

The workflows include platform references and can help prepare content for common publishing formats. Tell Codex which platform and format you use. Direct CMS access, automatic detection, writes, deployment, and publishing require compatible tools and configuration; they are not provided automatically by the repository.

</details>

<details>
<summary><b>Does my content leave my computer?</b></summary>
<br />

Content handling depends on the Codex product and tools you use. The repository itself does not upload your drafts. If a task uses online research, connected services, or an external API, relevant content may be sent to that service under its own terms. Review [docs/PRIVACY.md](docs/PRIVACY.md) and any connected provider's policy for your setup.

</details>

<details>
<summary><b>What else should I know about requirements and limitations?</b></summary>
<br />

**Requirements.** Codex is needed to use the project skill. Python 3.11 or newer and the packages in requirements.txt are needed for selected local helpers. Rendering, screenshots, and external data need additional setup.

**Compatibility.** The upstream slash commands and Claude plugin are not Codex commands or plugins. Use plain language and the project skill. The specialist role files do not automatically launch separate agents.

**Blog Studio.** The upstream status dashboard is a separate Claude plugin; it is not bundled as a Codex plugin here.

**Integrations.** API credentials, paid services, a NotebookLM session, CMS permissions, and publishing connections are not bundled. Set them up separately and check proposed external writes before execution.

</details>

## What's included in the source

The source snapshot used for this Codex adaptation is v2.3.2 of Claude Blog. See the [changelog](CHANGELOG.md) for upstream release history and [docs/CODEX-COMPARISON.md](docs/CODEX-COMPARISON.md) for the repository comparison and compatibility details.

The project keeps all upstream source paths and adds Codex-specific instructions, a project skill, capability mapping, and Codex visuals. See [docs/CODEX-CAPABILITIES.md](docs/CODEX-CAPABILITIES.md) for all workflow routes and their actual Codex limits.

## Related projects

These projects belong to the upstream Claude Blog author and are listed for context. They are separate repositories; their runtimes and integrations do not become Codex features through this adaptation.

| Project | What it does |
|---|---|
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | SEO audits for Google and AI search |
| [Claude Obsidian](https://github.com/AgriciDaniel/claude-obsidian) | A research assistant for connected Obsidian notes |
| [Claude Ads](https://github.com/AgriciDaniel/claude-ads) | Paid advertising audits and workflows |
| [Claude Banana](https://github.com/AgriciDaniel/banana-claude) | AI image generation workflows |
| [FLOW](https://github.com/AgriciDaniel/flow) | An evidence-led SEO framework and prompt library |

See the [AgriciDaniel GitHub profile](https://github.com/AgriciDaniel) for more projects.

## Documentation

[Codex capability map](docs/CODEX-CAPABILITIES.md) ·
[Claude Blog vs Codex Blog](docs/CODEX-COMPARISON.md) ·
[Command reference](docs/COMMANDS.md) ·
[Installation](docs/INSTALLATION.md) ·
[Architecture](docs/ARCHITECTURE.md) ·
[Templates](docs/TEMPLATES.md) ·
[Troubleshooting](docs/TROUBLESHOOTING.md) ·
[Privacy](docs/PRIVACY.md) ·
[Publishing](docs/PUBLISHING.md) ·
[Security](.github/SECURITY.md) ·
[License](LICENSE)

## Star history

<a href="https://www.star-history.com/#ojassawasthi-art/codex-blog&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ojassawasthi-art/codex-blog&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ojassawasthi-art/codex-blog&type=Date" />
    <img alt="Codex Blog GitHub stars over time" src="https://api.star-history.com/svg?repos=ojassawasthi-art/codex-blog&type=Date" width="720" />
  </picture>
</a>

## License and contributing

MIT License; see [LICENSE](LICENSE). Upstream source materials and adaptations retain their license notices and attributions; see [NOTICE](NOTICE) and [docs/CONTRIBUTORS.md](docs/CONTRIBUTORS.md). Contributions should include the checks performed and any compatibility limits.

## Credits

Codex Blog is adapted from [Claude Blog by Agrici Daniel and contributors](https://github.com/AgriciDaniel/claude-blog). The Codex README scenes are stored in assets/readme/. Third-party assets and methodologies retain their required notices in [NOTICE](NOTICE).
