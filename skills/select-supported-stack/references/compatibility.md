# Java and .NET compatibility checks

[中文对照](compatibility_ZH.md) · [Skill instructions](../SKILL.md)

Read only the ecosystem used by the task. These are lookup methods and official entry points; check concrete version ranges during selection. Lifecycle facts and default candidates remain in [versions.json](versions.json).

## Java / JDK

Identify the JDK vendor and running version, application target Java version, framework, build tool, and key plugins/drivers/agents. Inspect `pom.xml`, Gradle configuration and wrapper, toolchains, Docker, and CI as needed. A source-compatibility setting alone does not describe the whole runtime environment.

- Check the **JDK running the build tool**, the **compilation/test toolchain**, and the **application target and deployed JVM** separately. They may differ; changing the target does not make an older build tool support a newer JDK.
- Read the selected framework version's requirements and the supported ranges for Gradle/Maven and plugins. Spring Boot's minimum Java requirement is neither a production recommendation nor a substitute for Gradle's own JDK matrix.
- If the project actually uses bytecode processing, annotation processors, native libraries, monitoring agents, or vendor SDKs, check their support for the candidate JDK. Prefer updating replaceable components; old dependencies alone do not justify lowering the JDK version.
- Separate framework support, vendor support, and validation results. A published tested range does not necessarily prove that everything outside it cannot run. Mark missing evidence as unresolved rather than inventing compatibility or incompatibility.

Official entry points:

- [Spring Boot documentation: choose the relevant version's System Requirements](https://docs.spring.io/spring-boot/)
- [Gradle Java compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [Gradle Java toolchains](https://docs.gradle.org/current/userguide/toolchains.html)

## .NET

Distinguish modern .NET, .NET Framework, and the specific workload. Inspect `global.json`, project `TargetFramework`/`TargetFrameworks`, package versions, Docker, and CI as needed. Modern .NET lifecycle dates do not directly establish .NET Framework or another workload's EOL.

- Identify the **SDK**, **application target framework**, and **deployment runtime** separately. Installing a newer SDK does not upgrade the target framework; changing the target does not establish runtime availability in deployment.
- Check important NuGet packages' declared targets and vendor support. Compatible older targets or .NET Standard libraries may work on newer runtimes; package version numbers need not match the .NET version.
- With EF Core, check **EF Core major version, database provider, underlying driver, and database server version** separately. A provider's EF Core requirement is not its .NET runtime requirement. Do not force matching numbers or choose an older .NET runtime merely because a component's version is lower.
- Check deployment mode and environment. Framework-dependent deployments require suitable server runtimes; self-contained deployments still require appropriate operating systems, architecture, and update responsibility. Verify Windows-specific APIs, native dependencies, and legacy .NET Framework technology before determining migration scope.

Official entry points:

- [.NET SDK, target-framework, and runtime selection](https://learn.microsoft.com/en-us/dotnet/core/versions/selection)
- [Cross-platform targeting for .NET libraries](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting)
- [EF Core database providers and compatibility](https://learn.microsoft.com/en-us/ef/core/providers/)
- [Pomelo's compatibility table, only when using this provider with MySQL/MariaDB](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql#compatibility)
- [.NET versus .NET Framework selection boundaries](https://learn.microsoft.com/en-us/dotnet/standard/choosing-core-framework-server)

For both ecosystems, combine official support conditions, key compatibility constraints, and proportionate validation. Successful validation does not extend official support, and one supported component does not establish support for the whole combination.
