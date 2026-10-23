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

## 安装

直接告诉 AI：「帮我安装 [https://github.com/ShiFangJuMie/skills](https://github.com/ShiFangJuMie/skills) 中的 `select-supported-stack` Skill。」也可以在终端运行以下命令；安装上表中的其他 Skill 时，替换名称即可：

```sh
npx skills add ShiFangJuMie/skills --skill select-supported-stack
```
