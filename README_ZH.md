# Skills

[English](README.md) | 简体中文

用于 AI 辅助写作和编程的 Skill：把材料组织成有依据、易理解的文章，并在搭建项目时选用仍受官方支持的技术版本。

## 有哪些 Skill

| Skill | 什么时候用 |
|---|---|
| [article-writing](skills/article-writing/SKILL.md) | 有材料想写成中文非虚构文章，或已有草稿需要改善论证和结构。 |
| [select-supported-stack](skills/select-supported-stack/SKILL_ZH.md) | 新项目需要选技术版本，或已有项目需要判断当前版本是否即将失去官方支持。 |

## article-writing：从材料到文章

写作常遇到这些困难：材料很多却没有主线，观点明确却缺少证据，反复修改后又失去了自己的表达方式。创建这个 Skill，是为了让 AI 在写作时有一套从读者、论证、结构到修订的具体方法。

它从《Everybody Writes》《Made to Stick》《On Writing Well》《金字塔原理》和刘军强的《写作是门手艺》中提炼方法，按 20 个写作任务重新组织。当前版本主要面向中文非虚构写作，包括知识解释、分析评论、人物文章和内容营销。

适合在这些时候使用：

- 有笔记或研究材料，需要确定选题、列提纲或完成文章。
- 已有草稿，想找出证据不足、结构混乱或读者难以理解的地方。
- 需要改稿、拟标题或写摘要，同时保留自己的立场和语气。

例如：

> 用 `$article-writing` 帮我改这篇文章，重点检查论证和结构，保留我的语气，并标出需要补证据的位置。

[使用说明](skills/article-writing/SKILL.md) · [原书来源与提炼范围](skills/article-writing/sources.md)

## select-supported-stack：选用仍受支持的技术版本

我创建这个 Skill，起因是 PHP 安全漏洞暴露出的升级困境：一些网站维护者直到需要修补漏洞时，才发现所用 PHP 版本早已不受 PHP 开发团队支持。版本落后太久，升级路径变长，还要处理依赖兼容性、完成大量测试，短时间内难以完成，甚至不得不先关闭网站。

另一个很实际的问题，是部分 AI 模型的版本知识更新滞后。它们仍会向新手推荐陈旧的安装版本，其中甚至包括已经失去官方支持的版本。项目能安装、能运行，很容易让人忽略这些选择带来的安全维护和后续升级成本。

这个 Skill 希望把支持状态、剩余支持期和兼容性的核查提前到新项目选型时，也让已有项目有时间规划和测试升级，尤其帮助不熟悉各生态版本政策的新手和初中级开发者。

它优先考虑最新的长期支持（LTS）版本或官方推荐的生产版本，核对关键依赖和部署环境后，给出一套推荐组合与理由。如果必要组件限制了选择，也可以采用仍受支持的较早版本，并说明原因和剩余支持时间。适用范围包括 Node.js、PHP、Python、Java、.NET、React、Next.js 等生态。

适合在这些时候使用：

- 新项目需要选技术栈，或生成依赖、Docker、CI 配置。
- 已有项目要修改运行环境或版本配置，需要判断何时安排升级。
- 较新的运行时与必须使用的框架、组件或部署平台存在兼容性冲突。

它使用带核查日期的版本资料减少重复查询；安全支持已结束或将在一年内结束、未公布明确期限或信息存在疑问时，要求联网核实官方资料。对于已有项目，它会提醒升级时机，是否升级由你决定。

例如：

> 用 `$select-supported-stack` 帮我为这个新项目选择技术版本，核查官方支持期限和必要依赖的兼容性，并解释推荐理由。

[使用说明](skills/select-supported-stack/SKILL_ZH.md) · [英文入口](skills/select-supported-stack/SKILL.md) · [来源与核查依据](skills/select-supported-stack/sources_ZH.md)

## 安装

直接告诉 AI：「帮我安装 [https://github.com/ShiFangJuMie/skills](https://github.com/ShiFangJuMie/skills) 中的 `select-supported-stack` Skill。」也可以在终端运行以下命令；安装上表中的其他 Skill 时，替换名称即可：

```sh
npx skills add ShiFangJuMie/skills --skill select-supported-stack
```
