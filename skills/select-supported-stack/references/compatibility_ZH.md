# Java 与 .NET 的兼容性核查

[English](compatibility.md) · [中文使用规则](../SKILL_ZH.md)

只读取本次使用的生态。下面提供查询方法和官方入口，具体版本范围在实际选型时核对；生命周期事实和默认候选仍维护在 [versions.json](versions.json)。

## Java / JDK

识别 JDK 发行商与运行版本、应用目标 Java 版本、框架、构建工具及关键插件/驱动/代理。按需读取 `pom.xml`、Gradle 配置与 wrapper、toolchain 配置、Docker 和 CI 声明；不要根据一个源码兼容参数推断整个运行环境。

- 分别核对**运行构建工具的 JDK**、**用于编译/测试的工具链**和**应用编译目标及实际运行 JVM**。它们可以不同；只修改编译目标不会让旧构建工具自动支持新 JDK。
- 查询所选框架版本的系统要求、Gradle/Maven 与插件的兼容范围。Spring Boot 的最低 Java 要求不是生产版本推荐，也不替代 Gradle 自身的 JDK 兼容表。
- 如果项目确实使用字节码处理、注解处理器、原生库、运行时监控代理或厂商 SDK，核对它们对候选 JDK 的支持。优先更新可替换组件，不凭存在旧依赖就降低 JDK 版本。
- 将框架支持、厂商支持和验证结果分开。官方仅列出的测试范围，不一定证明范围外必然不能运行；无法确认时标为待核实，不能编造兼容或不兼容结论。

官方入口：

- [Spring Boot 文档：选择对应版本的 System Requirements](https://docs.spring.io/spring-boot/)
- [Gradle Java 兼容表](https://docs.gradle.org/current/userguide/compatibility.html)
- [Gradle Java toolchains](https://docs.gradle.org/current/userguide/toolchains.html)

## .NET

先区分现代 .NET、.NET Framework 和具体工作负载。按需读取 `global.json`、项目文件中的 `TargetFramework`/`TargetFrameworks`、包版本声明、Docker 和 CI 配置。现代 .NET 的生命周期表不能直接用来判定 .NET Framework 或其他工作负载是否 EOL。

- 分别确认 **SDK**、**应用目标框架**和**部署运行时**。安装较新的 SDK 不等于应用已经升级目标框架；目标框架升级也不证明部署环境已有对应运行时。
- 查询关键 NuGet 包声明的目标框架与厂商支持条件。兼容的旧目标或 .NET Standard 库可以在较新的运行时使用，包版本号不必与 .NET 版本号相同。
- 使用 EF Core 时，单独核对 **EF Core 主版本、数据库适配组件、底层驱动及数据库服务版本**。适配组件对 EF Core 的要求不等于对 .NET 运行时的要求；不能强行统一版本号，也不能仅因组件版本较低就退回旧 .NET。
- 核对部署方式及环境：依赖服务器运行时的部署要确认其支持，自包含部署还要核对操作系统、架构和更新责任。对 Windows 专用接口、原生依赖或旧 .NET Framework 技术，核实可用性后再判断迁移范围。

官方入口：

- [.NET SDK、目标框架与运行时版本选择](https://learn.microsoft.com/en-us/dotnet/core/versions/selection)
- [.NET 库的跨平台目标兼容](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting)
- [EF Core 数据库适配组件及兼容要求](https://learn.microsoft.com/en-us/ef/core/providers/)
- [Pomelo 的官方兼容表（仅在使用 MySQL/MariaDB 与该组件时读取）](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql#compatibility)
- [.NET 与 .NET Framework 的选择边界](https://learn.microsoft.com/en-us/dotnet/standard/choosing-core-framework-server)

两种生态都按“官方支持条件 + 关键兼容约束 + 必要验证”形成最终推荐。验证通过不自动延长官方支持期限，单一组件受支持也不证明整个组合已经受支持。
