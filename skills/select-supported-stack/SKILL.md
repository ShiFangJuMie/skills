---
name: select-supported-stack
description: Select officially supported technology versions and check end-of-support risks across runtimes, frameworks, databases, and container base images. Use when scaffolding or starting a project, choosing a stack, writing or updating Dockerfile, CI, or package manifests (package.json, pyproject.toml, composer.json, etc.), upgrading a runtime or framework, or checking whether existing versions are approaching or past end of support. Do not turn routine feature work into a full dependency audit or automatic upgrade.
---

# Select Supported Stack

[中文对照](SKILL_ZH.md)

Verify support, generate candidates, then check key compatibility constraints before recommending a stack. Select versions for new projects or flag support risks in existing ones within the task's scope. Use official lifecycle terminology and explain findings in the user's language; the language of this file does not determine the response language.

## 1. Establish scope and today's date

- Read the current date and timezone supplied by the execution environment. If they cannot be established reliably, say that deadline comparisons remain incomplete. The execution date drives the decision; a snapshot's verification date only dates its evidence.
- For a new project, identify the runtimes, frameworks, key direct dependencies, build tools, databases, and base images actually being considered. Skip technologies the project does not use.
- For an existing project, inspect relevant manifests, lockfiles, runtime pins, Docker, and CI configuration first. Distinguish local development, CI, and deployment. Read actual running versions only when needed and authorized.
- Separate compatibility ranges and minimum requirements from actual versions. For example, `node >=18` does not prove that Node.js 18 is running, and a local version does not establish the deployed version. Report an unknown actual version as unconfirmed.
- For JDKs, distribution packages, container images, and managed services, identify the vendor, product, and applicable support coverage. Check backport policies before declaring a distribution package unsupported from its upstream version alone.

Complete this step when the relevant technologies, environments, known or candidate branches, and remaining unknowns are explicit.

## 2. Read the snapshot and decide whether to verify online

Read the relevant entries in [references/versions.json](references/versions.json). Filter them with any available file-reading tool; installing a parser is unnecessary. The catalog accelerates lookup and does not limit the skill's scope.

`verified_at` dates an entry's evidence. `default_candidate` identifies the branch to investigate first, not a final recommendation for every project. `branches` includes supported lines and a small set of common, recently retired lines. Retain EOL records to recognize old projects and outdated templates. Exclude EOL candidates using the current date and applicable support conditions; a historical `channel: lts` label does not make a retired branch eligible. Evaluate the branch being considered or actually used; unrelated historical EOL rows do not force every other branch online. Look up missing versions rather than assuming they are EOL.

| Condition | Action |
|---|---|
| The relevant branch has a definite security-support end date later than today plus one calendar year | Prefer the dated snapshot to generate a candidate, then check project compatibility. State the snapshot date rather than claiming a fresh live check. |
| Security support ends within one calendar year, including exactly one year away, today, or a past date | Verify official support status and recommended versions online before completing selection or presenting a confirmed expiry warning. |
| No definite end date exists: `null`, a rolling rule, or an "at least until" commitment | For a new selection or upgrade of that component, verify online to identify the latest released LTS or official production recommendation. During an existing-project EOL check, skip forced online checks for `stable_channel` libraries without a published EOL calendar unless an upgrade, vulnerability, or compatibility issue is in scope. |
| A technology/branch is missing, the vendor differs, the snapshot is dated in the future, official sources conflict, or a newer final release is already known | Resolve the uncertainty online. Do not fill gaps from missing rows or model memory. |
| During a new selection or branch change, a recorded LTS transition date or next expected release window (`scheduled_lts_start` / `next_candidate_check`) has arrived | Verify online whether the newer branch has been released or entered LTS. A scheduled date does not automatically promote Current/prerelease to LTS, and a newer branch does not make an existing project's branch unsupported. |

Compare calendar years rather than always treating a year as 365 days. Clamp a leap-day anniversary to the last day of the corresponding month. Preserve official precision for `YYYY-MM` or `YYYY`: the period's start may trigger an early recheck, but do not declare EOL before the whole period has ended or invent an exact date.

`support_at_least_until` is a lower bound, not an expiry date. Ending general bug fixes does not mean EOL while security maintenance continues. Reevaluate deadlines against today rather than copying an old status label.

Reuse evidence within the same selection or version check. Reevaluate these conditions for a new task; do not impose a universal 30/90-day refresh interval or repeat queries every conversation turn.

## 3. Use interchangeable online capabilities

Use available search, browser, page-reading, HTTP, package-registry, or documentation tools. Any equivalent capability can serve; require no particular MCP, CLI, service, or tool installation. Batch or parallelize lookups across multiple technologies instead of querying them serially one by one.

1. Follow an entry's `sources` or the product's official website to support policies, release status, schedules, and relevant security advisories. Send only the public product names and versions needed for the lookup, not local project contents.
2. Confirm the version is released, its support phase, and the responsible provider from applicable official evidence. Search snippets, old tutorials, and third-party lifecycle aggregators are navigation aids. If official sources disagree, state the conflict rather than selecting a convenient answer.
3. Verify lifecycle and patch level separately. For `stable_channel` or single-track `rolling` packages with no separate LTS/STS/Innovation fork (such as React, Vue, Vite, Tailwind CSS, TypeScript, Express, NestJS, or FastAPI), a fast official registry or release-endpoint query (e.g., `npm view <pkg> version`, PyPI, Packagist, GitHub `releases/latest`) is sufficient to identify the current stable first candidate before checking compatibility and pinning a concrete version. For technologies with separate LTS/STS/Innovation tracks (Node.js, .NET, Java, MySQL, MariaDB, Django, Symfony) or any EOL check, a `latest` tag alone proves neither LTS status, support duration, nor production suitability.
4. Record the actual check date, official links, and scope of each conclusion. If no deadline is published, say so. Do not infer a maintenance commitment from recent releases, commits, or popularity.

If online verification fails, keep the result unverified. Do not claim the cache is confirmed safe/current or finalize a version pin that required an online check. Continue work independent of that selection. In existing projects, continue the original task and identify the specific unresolved risk. Ask about missing constraints or environments only when they materially affect the next step.

## 4. Generate candidates from the official support model

Apply the relevant rule:

1. **Designated LTS release lines:** Start with the newest released branch that has actually entered LTS and remains supported. Resolve its latest patch after choosing the branch. A larger Current, Innovation, STS, or prerelease number does not displace LTS by itself.
2. **LTS as a later maintenance phase of ordinary releases:** Start with the newest final branch recommended for production and check its full support period. Angular Active and Debian stable are already officially supported; do not retreat to an older release merely for its later "LTS phase" label.
3. **No separate LTS model:** Start with the official production-recommended version or stable channel. This may be the latest stable release or another explicitly recommended branch; use the official policy rather than numerical sorting.
4. **No explicit recommendation or maintenance commitment:** Check official stable releases and relevant security advisories, propose a candidate consistent with the project, and mark the support uncertainty. Do not invent an official recommendation or future guarantee.

Distinguish latest release, latest stable, latest LTS, official recommendation, and minimum compatibility. For direct library use, follow its production channel; for framework-managed use, follow the officially supported dependency combination. For example, a framework's pinned React Canary integration may have official support and should not be independently replaced with another React version.

Use upstream/community coverage and support entitlements the project actually has. Paid extensions, third-party maintenance, Ubuntu Pro, and vendor-specific JDK commitments do not automatically apply to everyone. Identify the provider and coverage separately.

## 5. Check compatibility before making the final recommendation

1. Identify necessary constraints: user-specified platforms/components, the core framework, database provider, build tools, any native libraries or runtime agents actually used, base images, and target architecture. Check what can affect this selection rather than auditing every transitive dependency.
2. Use already verified project constraints and version-specific official compatibility matrices. Look up missing evidence online; a lifecycle cache hit does not establish compatibility. Older libraries may support newer runtimes, so neither age nor different version numbers prove incompatibility. For Java/JDK or .NET, read the relevant section of [references/compatibility.md](references/compatibility.md).
3. If candidates conflict, first assess updating or replacing optional components within the authorized scope. When a required dependency or environment genuinely excludes the first candidate, consider an older LTS that remains supported under the applicable policy and satisfies the necessary constraints. Without separate LTS lines, consider another supported production branch. Record the exact constraint and official evidence or a reproducible validation result; vague claims such as "the ecosystem is immature" or "older is safer" do not justify a fallback.
4. For an older branch, explain why the first candidate was not chosen, the applicable provider, remaining support time, and suggested upgrade planning. If one year or less of security support remains, apply the mandatory online check above and prefer a feasible combination with a longer support window. Do not silently present a near-EOL fallback as a long-lived default for a new project.
5. In an authorized, isolated development environment, perform validation appropriate to the risk: dependency resolution, build, and startup as needed. For databases, use isolated test data for a minimal connection/query check. Separate compatibility confirmed by documentation from behavior not yet exercised. Tool unavailability does not prove incompatibility, and advice-only tasks do not require installing a whole environment.

Give one recommended combination after establishing constraints and validation scope. Ask the user to decide only when an alternative materially changes requirements, cost, a specified platform, or authorization. Do not silently downgrade, replace a specified target, or upgrade an existing project. If no supported, compatible combination is available, identify the blocker and leave selection incomplete rather than forcing an EOL recommendation.

## 6. Apply configuration and give timely notices

### New projects

- Resolve the selected branch's latest patch and align runtime declarations, dependency constraints, lockfiles, Docker, and CI. A lifecycle snapshot is not a permanent patch-version recommendation; check scaffold defaults too.
- Follow ecosystem conventions for reproducible versions. A floating `latest` image tag or unbounded runtime range is not a pinned version. Respect the compatibility constraints for framework-managed transitive dependencies.
- Perform creation, installation, and configuration changes only when authorized by the task. This skill grants no additional installation, production access, migration, deployment, or upgrade permission.

### Existing projects

- Check during relevant technical work or when a concrete risk is already observed; do not scan every dependency for routine feature work.
- When official evidence confirms security support has ended, briefly state the version, environment, date, and upgrade recommendation. When it ends within a year, state the deadline and suggest planning an upgrade. Do not calculate a one-year warning from an unpublished deadline.
- Distinguish ended support, a specific vulnerability requiring a fix, a newer available version, and an unknown support deadline. A still-supported older branch is not EOL merely because a newer one exists.
- Notify once per conversation, environment/branch, and risk phase. After the user has an upgrade plan, repeat only for a changed risk phase or material evidence. Do not create project state files just to deduplicate notices.
- Continue the original task without automatically upgrading, migrating, or replacing technology. Raise a concrete decision only when the requested work actually depends on a version change.

## 7. Explain the result and check completion

Lead with one recommended combination and a plain-language reason. Add the relevant technologies/providers, versions, support deadlines, compatibility evidence, check dates, and official sources as useful. Distinguish documented compatibility from actual validation. Explain departures from the first candidate, date cached evidence, and label unpublished deadlines as unpublished.

For inexperienced users, explain LTS as long-term support and EOL as the end of official security updates on first use. Separate actions needed now from upgrades that can be scheduled. Do not hand over an unexplained candidate list or imply that an unpublished deadline makes a project unusable. Keep detailed versions and sources available for review without unrelated technology inventories.

Existing projects need no full version table when no relevant issue is found; a risk usually needs only one or two sentences. Before finishing, check that:

- Each conclusion has an applicable official source and clearly distinguishes cached from live evidence.
- Required online checks are complete or explicitly unresolved; a disclaimer does not replace verification.
- Key dependencies and environments were checked before recommending the combination; an older branch has concrete evidence and a support-horizon explanation.
- Selected versions match generated configuration, and validation is proportionate to the original task.
- Security-only maintenance, lower-bound commitments, and unknown actual versions were not misclassified as EOL.

For stack selections, append this reusable reminder in the user's language, replacing the date:

> These recommendations use information verified on YYYY-MM-DD and may become outdated. Check official support against the current date before reuse, and verify online whenever a recheck condition applies. Prefer the latest released LTS or official production recommendation after checking key dependencies and environments; explain the compatibility basis and remaining support time for an older branch.

## Maintain the version snapshot

Only when explicitly asked to refresh the snapshot, read [sources.md](sources.md) and update [references/versions.json](references/versions.json) in the maintenance source. Update each `verified_at` only after checking that entry; retain dates for unchecked records. Version changes normally affect only the data file; revise rules when policy meaning changes.

During ordinary project work, use new evidence for the current task without automatically rewriting the installed skill. Respect maintenance-source and filesystem permissions; do not automatically commit, push, publish, or update other installation locations.
