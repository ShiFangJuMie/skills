# 来源与维护边界

[English](sources.md) · [中文使用规则](SKILL_ZH.md)

## 设计来源

规则根据用户在本任务中确定的要求编写：跨技术生态、工具无关、本地快照优先、一年内结束安全支持必须联网、没有明确结束时间直接联网核查。最新正式 LTS 或官方生产推荐版本作为优先候选，最终推荐取决于关键依赖和环境兼容性；有明确约束时可采用仍受支持的较旧 LTS，并说明原因和剩余支持期限。已有项目适时提醒，不自动升级。

`references/versions.json` 是唯一的版本事实表。每个技术条目的 `sources` 指向官方生命周期、发布或版本政策页面，`verified_at` 记录该条目的实际核验日期。初版资料核验日为 2026-10-23（Asia/Shanghai）。使用公开官方网页及指向官方原文的文档检索结果核对资料，未把模型记忆或第三方统计作为版本结论。

本 Skill 没有必需联网工具或运行依赖。没有自动更新任务、爬虫、外部遥测或项目扫描程序。

## 数据字段

| 字段 | 含义 |
|---|---|
| `schema_version` | 数据结构版本；字段更名等结构变化时递增，普通版本事实更新不改变它 |
| `technologies` | 以技术标识索引的对象，只需读取本次相关条目 |
| `aliases` / `category` / `provider` | 名称匹配、分类和支持提供方，不用于代替版本或发行商核实 |
| `verified_at` | 本条目事实的核验日期，非永久有效日期 |
| `policy` | `designated_lts`（独立 LTS 线）、`phased`（正常支持后进入 LTS 阶段）、`dated`（有期限但无独立 LTS）、`rolling`（按当前发布范围支持）、`stable_channel`（稳定渠道）、`vendor_lts`（依赖发行商的 LTS） |
| `default_candidate.line` / `channel` | 核验时优先检查的版本分支及渠道；最终推荐需核对项目兼容性，不是自动升级指令或当前最新补丁 |
| `branches[].line` / `channel` / `status` | 已核实分支及核验时的官方状态；状态随时间变化，使用时重新判断期限 |
| `security_support_end` | 官方明确给出的适用安全支持截止时间；`null` 表示未取得明确截止日期，必须联网；不是“无限期支持” |
| `active_support_end` | 普通修复/活跃维护结束，不等于全部安全支持结束 |
| `support_at_least_until` | 官方“至少到”的下限；不是 EOL，不把该日期写入 `security_support_end` |
| `scheduled_lts_start` | 官方计划切换日期；到达后需要核实实际发布，不能自行晋升为 LTS |
| `next_candidate_check` | 可选的新默认候选预期发布或 LTS 窗口（`YYYY-MM`）；仅在新选型或更换分支到达该窗口时触发联网核查，不影响仍受支持的已有项目缓存命中 |
| `notes` / `sources` | 条件、数据边界和官方证据；引用应指向版本政策或发布原文 |

日期只使用官方提供的精度：`YYYY-MM-DD`、`YYYY-MM` 或 `YYYY`。原文为“至少”“计划”“约”等表述时，保留语义，不伪造精确承诺。只写版本分支，最新补丁在实际解析依赖时核查；Python、PHP、FastAPI 等的支持分支不是只取第一个数字。

## 证据边界

- 记录常见技术的默认候选、支持分支及必要的历史 EOL 分支。历史记录仅用于识别旧项目和过时模板，新项目候选按当前适用支持条件筛选；这不是完整历史目录，未收录技术和分支由通用流程联网核实。
- Java 的具体日期和承诺仅适用于条目标明的 Temurin 发行版；不套用 Oracle 付费支持期限。Temurin 的 “at least” 记录为下限，因此仍走无明确截止时间的联网分支。
- Angular 和 Debian 的 LTS 是正常支持后的维护阶段。最新 Active/stable 分支本身已正式受支持，推荐依据不是后半段阶段名称。
- Ubuntu 记录标准安全维护范围，默认不计入 Pro/Legacy。Debian 记录官方安全维护与 LTS，不自动加入第三方付费 ELTS。Alpine Linux 仅最新分支同时覆盖 `main` 与 `community` 仓库、较旧支持分支仅维护 `main`，且采用 musl libc 而非 glibc；使用时还要核对架构、包覆盖和实际服务条件。
- Next.js 支持政策给出相对周期，通常没有逐分支 EOL 日历表，除非官方另行公布明确截止日（如 15.x 延长至 2027-01-31）。未公布明确日期的分支保留 `null` 并要求现场核对，不发布推算的截止日期。
- MySQL 区分 LTS 与 Innovation，MariaDB 区分社区 LTS、短期滚动版与付费企业延保，MongoDB 区分 Major Releases 与短期 Rapid Releases。不要对这些生态盲目信任浮动 `latest` 容器标签或 Homebrew 默认版本；未核实适用的明确社区截止日期时保留 `null`。
- Spring Boot 区分社区维护与企业延长支持；项目页可确认当前正式版本线，具体支持期限需要使用时核对。
- NGINX 官方面向多数生产场景推荐 Mainline 分支而非 Stable 分支；Stable 仅面向依赖第三方模块 ABI 稳定的仅修复场景。
- TypeScript、React、Vue、Tailwind CSS、Express、NestJS、FastAPI 等未公布逐分支固定 EOL 日历的项目记录为 `null`。收录它们用于锚定官方来源与防过时大版本（如 TypeScript 7.x 原生编译器、Tailwind CSS v4、Express 5、NestJS 12），新选型时可通过官方包仓库或发布接口快速确认最新稳定候选。历史版本不因未列入快照或不是最新版本就被标为 EOL。Vite、Nuxt、Go 的当前支持范围依据官方滚动规则记录，新选型或升级时仍需联网核实。
- 所有未来支持日期均是核验日可获得的官方计划，可能改变；此快照不提供软件无漏洞保证，也不替代实际补丁更新和原任务所需的验证。

## 兼容性流程来源

[references/compatibility_ZH.md](references/compatibility_ZH.md) 按生态列出核查方法和官方入口，依据包括 Spring Boot 系统要求、Gradle Java 兼容矩阵、微软 SDK/目标框架/运行时选择说明、NuGet 目标兼容和 EF Core 适配组件文档，以及 Pomelo 维护者的兼容表。这些资料于 2026-10-23 核对，用于提炼核查方法，不在规则中固化不断变化的版本矩阵。

框架、构建工具、运行时、数据库适配组件各自的版本号不要求相同。选择较旧分支需要具体兼容证据；依赖较老或“生态成熟”的笼统判断不能作为回退理由。仅文档核查与已经实际构建/运行的结论须分别标明。

## 刷新流程

1. 明确要刷新的技术集合和当前日期；只读取其公开官方来源。
2. 核对已正式发布的候选渠道、支持阶段、适用提供方和截止日期。遇到新政策或来源冲突时更新说明，保留未知值而不是补猜；不把单个项目的兼容性回退覆盖成所有项目的新默认候选。
3. 仅更新已核验的条目，保留用于识别旧项目的必要历史记录；无需为了触发更新而修改 `SKILL.md`。
4. 解析 JSON，检查默认候选能对应到分支记录、核验时仍受支持、日期精度有效、所有条目包含来源，并复查受影响的选型/提醒行为。
5. 只修改获准的维护源；发布、提交、推送、安装及外部目录写入需要各自已有授权。普通选型过程中不自动执行此流程。

## 分发更新

当前 Skills CLI 对已记录来源的 GitHub skill 比较目录内容哈希，并在变化时重新安装对应 skill。因此，只改 `references/versions.json` 也可以被 `npx skills update` 检测到；安装更新单位仍是整个 skill，本地独立修改可能被覆盖。

- [Skills CLI 更新实现](https://github.com/vercel-labs/skills/blob/main/src/update.ts)
- [Skills CLI 安装实现](https://github.com/vercel-labs/skills/blob/main/src/installer.ts)

这是 2026-10-23 对上游实现的核查结果，不保证所有旧 CLI 版本行为相同。手工软链接或未登记来源的安装不自动获得 CLI 更新跟踪；本仓库维护源通过软链接被引用时，读取的是同一份文件。

## 双语维护

以英文文档作为 Agent 的规范入口，规则变化时同步 `_ZH.md` 中文对照。中文文件不含 Skill frontmatter，也不定义独立 Skill。两种语言共用 `references/versions.json`；翻译说明文字，不另存一份版本号或日期记录。回复用户时仍使用用户的语言。
