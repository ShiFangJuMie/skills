# Skills

[English](README.md) | 简体中文

集中维护本项目生成的 Skill。所有产物存放在 `skills/` 下，共用仓库根目录的 Git 历史和远端。

```text
skills/                         # 仓库根目录
├── .git/                       # 整个仓库共用
├── AGENTS.md                   # 后续产物的存放约定
├── README.md
├── README_ZH.md
├── skills/                     # Skill 产物，其他项目通过软链接使用
│   └── select-supported-stack/
│       ├── SKILL.md            # 英文 Agent 入口
│       ├── SKILL_ZH.md         # 中文阅读对照
│       └── references/
└── 文章写作 skill/              # 本地原始资料，已由 Git 忽略
```

## 产物

| Skill | 用途 |
|---|---|
| [article-writing](skills/article-writing/SKILL.md) | 五本写作书的实用整合版，覆盖选题、论证、结构、叙事、表达与修订，共 20 个任务模块。 |
| [select-supported-stack](skills/select-supported-stack/SKILL_ZH.md) | 用带日期的官方版本快照生成优先候选，核查关键依赖与环境兼容性后推荐受支持的技术栈，并适时提醒已有项目升级；版本数据独立维护，联网工具不限。 |

## 语言约定

新增 Skill 默认以英文编写唯一的 `SKILL.md` 入口、Agent 使用的参考文档、来源说明和界面元数据。同目录提供 `SKILL_ZH.md` 中文对照，并为理解流程所需的辅助说明提供相应的 `_ZH.md` 对照。两种语言共用同一个 Skill 名称和一份结构化版本数据；中文对照仅供阅读，不作为独立 Skill 触发。修改规则时同步两种文本，Agent 仍按用户语言回答。

产物列表变化时同步两份根 README。现有 Skill 在明确迁移范围前保留原有结构。

## 维护与安装

后续产物按 `skills/<skill-name>/SKILL.md` 的结构加入本仓库。提交与推送在仓库根目录进行，一次提交或推送可以包含多个 Skill 的更新；每个 Skill 目录无需独立的 Git 仓库。

`darwin-skill` 和 `skill-creator` 是外部创作工具，各自由独立维护者和仓库维护。它们在 `.agents/skills/` 下的本地安装已由 Git 忽略，不列入本仓库的 Skill 产物；使用与更新遵循各自的上游文档。

远端地址：`git@github.com:ShiFangJuMie/skills.git`。

安装到其他项目时，在该项目的技能目录中创建软链接，指向本仓库对应 Skill 的真实绝对路径。所有项目共用这里的一份内容，修改后即可通过链接读取，无需复制或手动同步。

例如，目标父目录已存在、安装位置尚不存在时，可以这样安装 `article-writing`：

```sh
ln -s '/Users/shifang/Documents/ChatGPT/skills/skills/article-writing' \
  '/Users/shifang/Documents/ChatGPT/微信公众号/.agents/skills/article-writing'
```

目标已存在时，先核对其内容，保留独立改动后再替换为链接。通过安装位置编辑文件也会直接修改本仓库内容；仓库路径改变后，需要更新相关软链接。
