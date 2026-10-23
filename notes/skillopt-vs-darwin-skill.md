# SkillOpt 与 darwin-skill：用途与维护价值

核查日期：2026-10-23。只阅读公开仓库说明、目录与关键实现；未安装、运行优化、访问会话记录或修改现有 Skills。下面区分仓库事实与使用判断，效果数字没有在本机复现。

固定版本：

- SkillOpt `main`：[`1a44050fc53aa4938a7a3927b6cca550491bfe51`](https://github.com/microsoft/SkillOpt/commit/1a44050fc53aa4938a7a3927b6cca550491bfe51)
- darwin-skill `master`：[`8a8b66258e3c45d6ae4aea39719468c6428fcb0a`](https://github.com/alchaincyf/darwin-skill/commit/8a8b66258e3c45d6ae4aea39719468c6428fcb0a)

## 核心结论

两者都在改 **Agent 使用的自然语言技能说明**，不是训练模型权重。SkillOpt 是可编程的优化与评测框架；Darwin 是交给现有 Agent 执行的 Skill 维护工作流。共同价值在于把“觉得这段说明更好”推进为“提出小改动，再拿证据比较”。证据是否可靠仍取决于任务、评分标准和执行环境。[S1][S2][D1]

| 比较项 | SkillOpt 研究引擎 | darwin-skill 当前入口 |
|---|---|---|
| 主要用途 | 在一类可重复任务上训练、评估技能文档 | 审查、排序、修改已有 `SKILL.md` |
| 输入 | 初始技能或空文档、训练/验证/测试任务、评分器、目标模型与优化模型配置 | 指定 Skills、每个 Skill 的 2–3 个典型测试 prompt、9 维 rubric |
| 过程 | 执行任务 → 分析轨迹 → 聚合/限制文本修改 → 执行候选技能 → 验证门控 | 基线粗排 → 定位短板 → 小步编辑 → 独立评委比较两版 → 人工审查 |
| 保留依据 | 默认候选验证分数严格高于当前分数 | 同一评委一次看两版，默认 3 位评委；better 票数不少于 worse 即保留，可含 tie |
| 主要输出 | `best_skill.md`、训练与评测记录 | 修改后的 `SKILL.md`、Git 记录、`results.tsv`、测试 prompts、可选成果卡片 |
| 接入成本 | Python、模型后端、任务数据；自有任务通常还需写适配器 | 支持 Skills 的 Agent、文件与 Git 操作；独立评委和实测依赖子 Agent 能力 |

表格依据：[S1][S2][S3][S4][D1]。

## SkillOpt 具体做什么

**研究引擎**把技能文档视为可优化状态，目标模型保持不变。目标模型先带着技能执行一批任务，优化模型阅读得分与执行轨迹，提出增加、删除、替换指令的补丁；限制每轮修改量，再通过验证集决定是否接受。默认门控在源码里是 `cand_score > current_score`；它支持 `hard`、`soft`、`mixed` 等指标，指标的意义由任务适配器决定。[S1][S3][S4]

例如，想让 Agent 更稳定地整理报销表：先准备输入表格、正确结果和评分规则，把任务分成训练、验证、测试集合；SkillOpt 据失败轨迹修改操作说明，只有候选在验证任务上的指标提高才保留。这个例子是使用推断，仓库确有 SpreadsheetBench 等环境，但不能把它理解成安装后自动优化任意办公 Skill。[S2][S3]

运行要求是 Python ≥ 3.10 和可用模型后端，使用者还要准备任务与评价信号。新增 benchmark 需要数据加载器、执行及评分逻辑、环境适配器和配置；纯粹“丢进一个 `SKILL.md`”不等于有了可靠训练任务。产物 `best_skill.md` 是技能文本，不等于自动维护好了含脚本、引用资料、资源文件的完整 Skill 包。[S3][S5][S6]

**SkillOpt-Sleep 是同仓库的另一条入口，仍标为 preview。**它从支持的本地 Agent 历史会话中提取重复任务，重放、评分、提出技能或记忆修改，默认流程为“暂存提案 → 人工采纳”；它不是研究引擎的另一个名称，也不能一概称为无人审批的全自动系统。真实后端会把会话衍生内容发送给选定的模型服务，因此这里的“离线整理”不等于完全不联网。[S2][S7]

当前源码文档与 PyPI 0.2.0 也有差别：若干新后端、handoff、多技能分组等功能需要源码版本，不能直接把 `main` 的全部能力算进已发布包。[S5]

## Darwin 具体做什么

Darwin 的核心实现是自然语言 `SKILL.md`：让 Agent 为待优化技能设计测试 prompts，比较有/无技能的输出，依据 9 维 rubric 找短板，修改一个目标技能，再交由独立评委比较并让人审查。它也支持只评估、不修改，以及查看优化历史。[D1]

当前入口有 **v2.1** 更新，但 README 还主要介绍 **v2.0**。v2.1 明确把绝对总分降为“粗排先改谁”，保留/回滚改为默认 **3 位独立评委的成对比较**，难分时增加到 5 位；每位评委在同一次调用中看修改前后，输出 better/worse/tie。接受规则包含持平，因此 README 中“只保留真正提高、分数只能上升”的文字不能按严格效果保证理解。[D1][D2]

仓库的“集成 SkillOpt”主要体现为吸收验证门控的设计。公开目录中没有 SkillOpt 训练引擎或 Python 依赖配置；唯一 `scripts/` 文件是用于成果卡片截图的 `screenshot.mjs`，调用的是 Playwright。因而更准确的表述是 **借鉴并落地其方法**，没有发现必须安装 `skillopt` 或调用其 API 的代码依赖。[D1][D3][D4]

Darwin 的收益是降低维护门槛：把审查、测试、小改动、历史记录和人工确认串起来。代价是会消耗多次 Agent 调用，效果检查仍依赖任务和评委；无子 Agent 时允许 `dry_run` 模拟推演，这种记录不能等同于真实执行测试。[D1]

## 哪些算效果证据

| 证据 | 能说明什么 | 不能说明什么 |
|---|---|---|
| 新旧技能在固定任务上实际执行，按正确答案、文件结果或明确约束评分 | 在这批任务和当前环境中的行为差异 | 所有未知任务都提高 |
| 独立模型评委比较新旧文本或输出 | 有结构的偏好判断，可辅助审查 | 没有偏差、就是客观测量 |
| 同一 Agent 修改后直接给自己打高分 | 提供修改者的解释 | 独立验证有效性 |
| `dry_run` 或仅阅读 Skill 推演 | 发现明显流程缺漏 | 实际工具调用、产物质量或成功率提高 |

SkillOpt 有独立验证流程，**不代表每种评分器都客观**：官方新增 benchmark 指南明确允许 exact match、F1 或 LLM judge。Darwin 当前也不是简单的“同一个模型改完自夸”；它规定独立评委及成对比较，但评委一致仍不等于真实任务通过。最需要避免的是把结构分数的变化直接当成任务成功率变化。[S3][D1]

SkillOpt README 报告了六个 benchmark、七个目标模型、三类执行环境等实验结果，这是项目方在指定实验配置下的报告，不能套算到个人 Skills。Sleep 文档还明确指出部分结果来自单 seed、非默认实验配置，接近饱和或有噪声的任务可能没有显著增益。Darwin 的历史分数和人为劣化测试也由项目方记录，其证据文档承认能识别明显劣化并不证明能分辨细微改进。[S1][S7][D5]

## 对本仓库维护的实际价值（使用判断）

1. **没有成套测试任务时，最值得先借鉴 Darwin 的维护流程。**选一个高频 Skill，收集真实任务和失败案例，固定验收标准，再做小步改写和新旧输出比较。不要先追求 90 分，也不必先全库自动优化。
2. **任务重复、结果可判定、希望持续优化时，SkillOpt 更有价值。**例如固定表格任务、格式转换、代码生成约束、问答准确率；准备数据、评分器和独立测试集通常比优化提示词本身更费功夫。
3. **开放式思考、咨询和写作类 Skill 要保留人工判断。**本仓库的通用协作偏好不应被“加检查点加分”“必须禁用模糊词”“与作者生态一致”这类项目特定 rubric 自动改写。先决定本任务什么叫更好，再选评价标准。[D1]
4. **两者都不能替代完整 Skill 包验证。**仍需检查触发范围、内部引用、脚本行为和真实产物；仅把入口文档写得更详细可能增加上下文负担。[S6][D1]

一个需留意的当前实现瑕疵：Darwin Phase 2 先要求提交修改，随后又用 `git show HEAD:<path>` 取“改前版”，与当前工作树比较。照该顺序执行，两份可能已经相同；实际采用前应固定修改前的 commit 或内容快照。这是入口文本的顺序问题，进一步说明它需要 Agent 与维护者解释执行，不能当作已由程序严格保证的优化器。[D1]

## 来源

- [S1 — SkillOpt README](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/README.md)
- [S2 — 官方文档入口：两条工作流](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/docs/index.md)
- [S3 — 自定义 benchmark、任务评分与执行轨迹契约](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/docs/guide/new-benchmark.md)
- [S4 — 验证门控源码](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/skillopt/evaluation/gate.py)
- [S5 — 运行条件与 PyPI/main 差异](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/docs/guide/installation.md)
- [S6 — 技能文档与产物](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/docs/guide/skill-document.md)
- [S7 — SkillOpt-Sleep 流程、数据边界与实验局限](https://github.com/microsoft/SkillOpt/blob/1a44050fc53aa4938a7a3927b6cca550491bfe51/docs/sleep/README.md)
- [D1 — Darwin 当前 SKILL.md 入口](https://github.com/alchaincyf/darwin-skill/blob/8a8b66258e3c45d6ae4aea39719468c6428fcb0a/SKILL.md)
- [D2 — Darwin README](https://github.com/alchaincyf/darwin-skill/blob/8a8b66258e3c45d6ae4aea39719468c6428fcb0a/README.md)
- [D3 — Darwin 固定版本文件树](https://github.com/alchaincyf/darwin-skill/tree/8a8b66258e3c45d6ae4aea39719468c6428fcb0a)
- [D4 — Darwin 截图脚本](https://github.com/alchaincyf/darwin-skill/blob/8a8b66258e3c45d6ae4aea39719468c6428fcb0a/scripts/screenshot.mjs)
- [D5 — Darwin 自述实验数据及证据局限](https://github.com/alchaincyf/darwin-skill/blob/8a8b66258e3c45d6ae4aea39719468c6428fcb0a/references/skilllens-evidence.md)
