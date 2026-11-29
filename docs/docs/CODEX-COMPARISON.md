# Claude Blog vs Codex Blog

**Comparison date:** 2026-11-29  
**Upstream:** [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)  
**Codex edition:** [ojassawasthi-art/codex-blog](https://github.com/ojassawasthi-art/codex-blog)

## What was compared

This comparison uses the upstream main snapshot at commit 4f9c2cb8fd17f594e868d6c2ce0e8fb2c971f987 and the Codex repo snapshot at commit 148418dc53a3dd7605d50f5d451a4be44b3cc6c1. Both report version 2.3.2.

The Codex repository contained all 1,230 upstream paths in the compared snapshot, with no upstream-only paths. The Codex tree had 1,240 entries because it includes Codex-specific files and visuals. Among shared files, the README was the only changed file; the other reported tree differences were parent directories containing Codex additions. The workflow source, templates, references, role definitions, and core documentation were retained.

## Feature comparison

| Area | Claude Blog upstream | Codex Blog |
|---|---|---|
| Blog work | Research, briefs, outlines, writing, SEO, fact checks, audits, refreshes, schema, translation, and planning | Same source workflows, routed through the Codex Blog project skill and capability map |
| Workflow catalog | 30 user-facing routes plus supporting internal workflows | All 30 routes are mapped in docs/CODEX-CAPABILITIES.md; the chart helper is documented as an internal subskill |
| Guidance library | Templates, references, specialist roles, and source skills | Preserved from upstream and available to the Codex router |
| Project setup | Claude Code and Claude plugin conventions | Codex AGENTS.md, .agents/skills/codex-blog/SKILL.md, and setup guidance |
| Branding | Claude Blog name and visuals | Codex Blog identity, README, hero artwork, and workflow animations |
| Invocation | Claude-specific commands, agents, and plugin lifecycle | Natural-language requests in a Codex session with the repo/project instructions available |

## What Codex-specific work was added

- AGENTS.md and .agents/skills/codex-blog/SKILL.md route blog requests to the preserved workflows.
- docs/CODEX-CAPABILITIES.md maps the 30 routes and describes Codex-compatible use and integration limits.
- README.md, README_CODEX.md, and assets/readme/ provide Codex-specific onboarding and visuals.
- This comparison records the source snapshot and makes the compatibility boundary explicit.

## Remaining differences and setup needs

The source repository contains Claude-specific invocation and lifecycle conventions. Codex does not automatically expose those as Claude slash commands, Claude plugin hooks, or Claude agent calls. In Codex, use a normal prompt such as: Create an SEO brief for… or Audit this draft… The project skill should select the matching workflow and source guidance.

Some upstream workflows describe external services or account-connected actions, such as analytics, keyword tools, publishing platforms, or research integrations. The source files do not grant credentials or connect those services. Those steps work only when the relevant tool/account is available in the Codex environment. Otherwise, the workflow should proceed from supplied files and accessible sources and clearly call out unavailable data.

The repository comparison confirms source-file coverage, not that every workflow has been exercised against every possible Codex tool setup. For the full guidance library, work from this repository so the project skill can read its skills/, agents/, templates/, and references/ content.

## How to use Codex Blog

Open this repository in Codex and ask for the task directly, for example:

- Research and write a fact-checked blog post about …
- Build an SEO content brief for this keyword …
- Review this draft for structure, accuracy, and search intent …
- Refresh this article using current authoritative sources …
- Create FAQ and Article schema for this post …

Codex should follow AGENTS.md, select the relevant route in .agents/skills/codex-blog/SKILL.md, and use the matching upstream workflow materials. Provide the target audience, market, source material, and any connected-tool constraints with the request.
