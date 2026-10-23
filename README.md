# Skills

English | [简体中文](README_ZH.md)

Maintain this project's skills in one repository. All deliverables live under `skills/` and share the root Git history and remote.

```text
skills/                         # Repository root
├── .git/                       # Shared repository history
├── AGENTS.md                   # Authoring conventions
├── README.md
├── README_ZH.md
├── skills/                     # Canonical skills, linked into other projects
│   └── select-supported-stack/
│       ├── SKILL.md            # English agent entry
│       ├── SKILL_ZH.md         # Chinese reading companion
│       └── references/
└── 文章写作 skill/              # Local source material, ignored by Git
```

## Skills

| Skill | Purpose |
|---|---|
| [article-writing](skills/article-writing/SKILL.md) | Practical synthesis of five writing books, with 20 task modules covering topics, arguments, structure, narrative, expression, and revision. |
| [select-supported-stack](skills/select-supported-stack/SKILL.md) · [中文](skills/select-supported-stack/SKILL_ZH.md) | Use dated official snapshots to generate candidates, check dependency/environment compatibility, recommend supported stacks, and flag upgrade needs in existing projects. Version data is separate and online tools are interchangeable. |

## Language convention

Use English for new skills' canonical `SKILL.md`, agent-facing references, source notes, and UI metadata. Provide a Chinese `SKILL_ZH.md` beside the entry and corresponding `_ZH.md` companions for supporting prose needed to understand the workflow. Keep one skill name and one discoverable `SKILL.md`; translations are reading companions, not independent skills. Synchronize both texts when rules change, and share one copy of structured version data. The agent responds in the user's language.

Update both root README language versions when changing the skill catalog. Existing skills retain their current layout until explicitly migrated.

## Maintenance and installation

Add skills as `skills/<skill-name>/SKILL.md`. Commit and push from the repository root when authorized; one change may include multiple skills, and individual skill folders need no separate Git repositories.

`darwin-skill` and `skill-creator` are external authoring tools with their own maintainers and repositories. Their local installations under `.agents/skills/` are ignored by Git and excluded from this repository's skill catalog. Follow their upstream documentation for use and updates.

Remote: `git@github.com:ShiFangJuMie/skills.git`.

To install in another project, create a symlink in the user-designated skill directory pointing to the real absolute path of this repository's skill. Every project then reads the same maintained files without copies or manual synchronization.

For example, when the destination parent exists and the installation path is unused:

```sh
ln -s '/Users/shifang/Documents/ChatGPT/skills/skills/article-writing' \
  '/Users/shifang/Documents/ChatGPT/微信公众号/.agents/skills/article-writing'
```

Inspect an existing destination and preserve independent changes before replacing anything with a link. Editing through an installed link changes this repository directly. Update links if the repository moves.
