# Sources and maintenance boundaries

[中文对照](sources_ZH.md) · [Skill instructions](SKILL.md)

## Design provenance

The rules implement the user's agreed requirements: multiple ecosystems, interchangeable tools, snapshot-first lookup, mandatory online verification when security support ends within a year, and online lookup whenever no definite deadline exists. The latest released LTS or official production recommendation is the first candidate; key dependencies and environments determine the final recommendation. An older supported LTS may be selected for evidenced constraints with its rationale and remaining support time. Existing projects receive timely notices without automatic upgrades.

`references/versions.json` is the single source of version facts. Each entry's `sources` links to official lifecycle, release, or version-policy pages, and `verified_at` records when that entry was actually checked. Initial evidence was checked on 2026-10-23 (Asia/Shanghai), using public official pages and documentation retrieval pointing to official originals. Model memory and third-party statistics were not treated as version evidence.

The skill has no required online tool or runtime dependency. It includes no automatic update task, crawler, telemetry, or project-scanning program.

## Data fields

| Field | Meaning |
|---|---|
| `schema_version` | Increment for structural changes such as renamed fields, not ordinary version-fact updates. |
| `technologies` | Entries indexed by technology identifier; read only the relevant entries. |
| `aliases` / `category` / `provider` | Name matching, category, and support provider; not substitutes for identifying the actual version or vendor. |
| `verified_at` | Verification date for the entry's facts, not permanent validity. |
| `policy` | `designated_lts`: dedicated LTS lines; `phased`: ordinary support followed by an LTS phase; `dated`: deadlines without separate LTS lines; `rolling`: support follows current releases; `stable_channel`: stable-channel policy; `vendor_lts`: vendor-specific LTS. |
| `default_candidate.line` / `channel` | Branch and channel to investigate first at verification time. Final selection requires project compatibility checks; this is neither an upgrade instruction nor a current patch pin. |
| `branches[].line` / `channel` / `status` | Verified branches and their states at verification time; reevaluate deadlines when used. |
| `security_support_end` | A definite applicable deadline published by the official provider. `null` means no definite date was established and requires online lookup; it does not mean indefinite support. |
| `active_support_end` | End of general fixes/active maintenance, not necessarily the end of security support. |
| `support_at_least_until` | A published lower bound, not EOL; do not copy it into `security_support_end`. |
| `scheduled_lts_start` | Planned transition date. Verify actual release status when reached; do not automatically promote a branch. |
| `next_candidate_check` | Optional next expected release or LTS window (`YYYY-MM`) for a newer default candidate; triggers an online check during new selections or branch changes without forcing lookups for supported existing projects. |
| `notes` / `sources` | Qualifications, evidence boundaries, and official references. Prefer original policy or release pages. |

Preserve the published date precision: `YYYY-MM-DD`, `YYYY-MM`, or `YYYY`. Preserve qualifications such as "at least", "scheduled", or "approximately" rather than inventing precise commitments. Store release lines and resolve current patches when installing dependencies; Python, PHP, and FastAPI release lines cannot be identified by their first version number alone.

## Evidence boundaries

- Record common default candidates, supported branches, and useful historical EOL branches. Historical records identify old projects and templates; filter new-project candidates by applicable current support. The catalog is not a complete history, and unlisted technologies or branches require online lookup.
- Java commitments apply only to the named Temurin distribution. Do not substitute Oracle commercial support dates. Temurin's "at least" dates are lower bounds, so those entries still require online verification.
- Angular and Debian use LTS as a later maintenance phase. Their latest Active/stable branches already have official support; the later phase's label is not the selection criterion.
- Ubuntu dates describe standard security maintenance, excluding Pro/Legacy by default. Debian includes official security maintenance and LTS, not automatic third-party paid ELTS. Alpine Linux covers both `main` and `community` repositories on the latest branch and `main` only on older supported branches, and uses musl libc rather than glibc. Check architecture, package coverage, and actual service conditions.
- Next.js publishes a relative support policy without a separate branch-by-branch EOL calendar, except when an explicit extension date is announced (such as 15.x through 2027-01-31). Keep `null` for branches without an announced deadline, check current sources, and do not publish an inferred deadline as an announced one.
- MySQL distinguishes LTS and Innovation, MariaDB distinguishes community LTS from short-term rolling and paid enterprise support, and MongoDB distinguishes Major Releases from short-lived Rapid Releases. Do not rely on floating `latest` container tags or Homebrew defaults for these ecosystems, and keep `null` when no applicable definite community deadline was verified.
- Spring Boot community maintenance differs from enterprise extended support. Its project page can establish a released branch; check current support details when selecting it.
- NGINX officially recommends its Mainline branch for most production deployments rather than Stable; Stable is a bugfix-only branch for third-party module ABI stability.
- TypeScript, React, Vue, Tailwind CSS, Express, NestJS, FastAPI, and similar projects without published fixed per-branch EOL calendars use `null`. They are included as official-source and major-version anchors (e.g., TypeScript 7.x native port, Tailwind CSS v4, Express 5, NestJS 12), and their current stable candidate may be resolved quickly via official package registries or release endpoints. Being absent from the snapshot or no longer latest does not prove EOL. Vite, Nuxt, and Go records reflect official rolling policies and require current online checks when selecting or upgrading.
- Future dates are official plans available at verification time and may change. The snapshot neither guarantees vulnerability-free software nor replaces patch updates and validation appropriate to the task.

## Compatibility-method sources

[references/compatibility.md](references/compatibility.md) lists ecosystem-specific checks and official entry points: Spring Boot requirements, Gradle's Java matrix, Microsoft's SDK/target-framework/runtime selection rules, NuGet target compatibility, EF Core provider documentation, and Pomelo's compatibility table. These were checked on 2026-10-23 to derive the method, not to freeze changing version matrices in the rules.

Framework, build-tool, runtime, and database-provider version numbers need not match. Selecting an older branch requires concrete compatibility evidence; dependency age or vague ecosystem-maturity claims are insufficient. Separate documentation checks from actual build/run validation.

## Refresh procedure

1. Establish the technologies to refresh and today's date; read their public official sources.
2. Verify released candidate channels, support phases, providers, and deadlines. Update qualifications for policy changes or source conflicts, retaining unknown values rather than guessing. Do not turn a project-specific compatibility fallback into the universal default candidate.
3. Update only checked entries, retaining useful historical records. Do not edit `SKILL.md` merely to trigger distribution updates.
4. Parse JSON and check that default candidates reference branch records, were supported at verification time, preserve valid date precision, and have sources. Review affected selection and notice behavior.
5. Modify only an authorized maintenance source. Publishing, commits, pushes, installation, and writes outside the workspace require their own authorization. Ordinary selection tasks do not execute this procedure automatically.

## Distribution updates

The current Skills CLI compares folder hashes for tracked GitHub-backed skills and reinstalls a changed skill. Changing only `references/versions.json` can therefore be detected by `npx skills update`, but the installation unit remains the whole skill and independent installed edits may be overwritten.

- [Skills CLI update implementation](https://github.com/vercel-labs/skills/blob/main/src/update.ts)
- [Skills CLI installer implementation](https://github.com/vercel-labs/skills/blob/main/src/installer.ts)

This describes upstream implementation checked on 2026-10-23, not a guarantee for every older CLI version. Manual symlinks and installations without recorded sources do not automatically receive CLI update tracking. A symlink into this repository reads the same maintained files.

## Language maintenance

Keep English as the canonical agent-facing text and synchronize the `_ZH.md` reading companions when rules change. The Chinese files have no skill frontmatter and do not define separate skills. Both languages share `references/versions.json`; translate explanatory prose without duplicating version/date records. Respond to users in their language.
