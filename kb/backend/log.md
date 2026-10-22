# Directory Update Log

## 2026-10-21

- Canonical: [CycloneDX Maven Plugin Spurious Draft-4 Validator Warnings](/kb/backend/cyclonedx-maven-plugin-schema-version-fix.md) is now the single copy of this fix guide. The page also existed at `development/cyclonedx-maven-plugin-schema-version-fix.md` under the same filename; because a GitHub Wiki page name is global, the two copies shadowed each other and every link resolved to whichever one the wiki kept. The duplicate in `development/` was removed — its frontmatter and body were identical, and the copy kept here additionally records in its `## Context` section that the fix was applied after the unrelated hand-written-EntityMapper → MapStruct migration. The `development/` collection now points here.

## 2026-10-03

- Added Lombok sun.misc.Unsafe Deprecation Warning — annotation-processing warnings on Java 21+ resolved by overriding Lombok to 1.18.34.
- Added CycloneDX Maven Plugin Schema Version Fix — spurious Draft-2020-12 validator warnings resolved via `schemaVersion=1.4`.
