# Skills

English | [简体中文](README_ZH.md)

Skills for AI-assisted writing and software development: organize material into clear, well-supported articles, and choose software versions that still receive official support.

## Skills

| Skill | When to use it |
|---|---|
| [article-writing](skills/article-writing/SKILL.md) | You have material to turn into a Chinese nonfiction article, or a draft that needs stronger arguments and structure. |
| [select-supported-stack](skills/select-supported-stack/SKILL.md) | You are choosing versions for a new project or checking whether an existing project's versions are approaching the end of support. |

## article-writing

Writing can stall when material lacks a central thread, claims outrun their evidence, or revisions lose the author's voice. This skill was created to give AI a practical process for identifying the reader, developing an argument, organizing a draft, and revising it.

It draws on *Everybody Writes*, *Made to Stick*, *On Writing Well*, *The Pyramid Principle*, and Liu Junqiang's *《写作是门手艺》*, reorganizing their methods into 20 writing tasks. The current version focuses on Chinese nonfiction, including explanatory articles, essays, profiles, and content marketing.

Use it when you need to:

- Turn notes or research into a focused topic, outline, or complete article.
- Diagnose weak evidence, confusing structure, or unclear passages in a draft.
- Revise an article, title, or abstract while preserving your position and voice.

For example:

> Use `$article-writing` to revise this article. Focus on its arguments and structure, preserve my voice, and mark claims that need more evidence.

[Instructions (Chinese)](skills/article-writing/SKILL.md) · [Book sources and scope (Chinese)](skills/article-writing/sources.md)

## select-supported-stack

When generating a new project, AI can rely on old tutorials or outdated version knowledge and choose components whose official security support has already ended. A project may run successfully while needing an upgrade from day one. This skill was created to check support status before those choices become part of the project, especially for beginners and intermediate developers unfamiliar with each ecosystem's release policies.

It starts with the latest long-term support (LTS) release or official production recommendation, checks key dependencies and deployment constraints, then explains one recommended combination. If a required component prevents using that candidate, an older version can be considered while it remains supported, with the reason and remaining support period made explicit. It covers ecosystems such as Node.js, PHP, Python, Java, .NET, React, and Next.js.

Use it when you need to:

- Choose a stack or generate initial dependency, Docker, or CI configuration.
- Change an existing project's runtime or version configuration and assess upgrade timing.
- Resolve a conflict between a newer runtime and a required framework, library, or deployment platform.

It uses dated version records to reduce repeat lookups and requires official online verification when security support has ended or ends within a year, no definite deadline exists, or evidence is uncertain. For existing projects, it flags upgrade needs; upgrades remain your decision.

For example:

> Use `$select-supported-stack` to choose versions for this new project. Check official support periods and compatibility with my required dependencies, then explain your recommendation.

[Instructions](skills/select-supported-stack/SKILL.md) · [中文说明](skills/select-supported-stack/SKILL_ZH.md) · [Sources and evidence](skills/select-supported-stack/sources.md)

## Installation

Ask your AI assistant: “Install the `select-supported-stack` skill from [https://github.com/ShiFangJuMie/skills](https://github.com/ShiFangJuMie/skills) for me.” Or run the command below, replacing the skill name to install another skill from the table above:

```sh
npx skills add ShiFangJuMie/skills --skill select-supported-stack
```
