---
type: Reference
title: Wiki Conventions
description: Rules for naming pages, linking between them, and registering a new page in the mono-blocks GitHub Wiki
last_updated: '2026-10-21'
---

# Wiki Conventions

Read this before adding a page or a link. GitHub Wiki treats a page's **name** as global, so a mistake here fails silently. The link you wrote resolves to a different page that happens to share the name, and nothing in the wiki reports an error.

## Page names are global

The subfolder a page sits in is **physical only**. GitHub serves a file at the logical page named by its bare filename, whichever folder holds it. Had `patterns/Notes.md` and `architecture/Notes.md` both existed, GitHub would serve both at the logical page `Notes`, and one would silently shadow the other. The folder decides where the file lives in the repository; it does not namespace the page.

Two files with the same basename therefore conflict. One silently shadows the other, and every bare-slug link to that name lands on whichever copy the wiki kept. Neither copy is flagged.

Check that a name is free before you use it. This lists every basename that appears more than once, with `index.md` and `log.md` excluded because they repeat by design:

```bash
find . -name "*.md" -not -path "./.git/*" -not -name index.md -not -name log.md -exec basename {} \; | sort | uniq -d
```

Any output is a name that is already taken.

## The link form

**Human pages** link with a bare slug that matches the target's filename exactly:

```markdown
[API Connection Layer Pattern](API-Connection-Layer-Pattern)
```

The correct form, and the three ways to get it wrong:

| Written | Result |
| --- | --- |
| `[text](API-Connection-Layer-Pattern)` | Correct — resolves from any folder |
| `[text](patterns/API-Connection-Layer-Pattern)` | 404 — the folder is not part of the page name |
| `[text](/patterns/API-Connection-Layer-Pattern.md)` | 404 — the leading slash breaks it, and so does the folder |
| `[text](API-Connection-Layer-Pattern.md)` | 404 — the `.md` extension is not part of the page name |

A page name containing a space is URL-encoded in the target. The link `[text](MicrometricsConfig%20YAML)` addresses the page `MicrometricsConfig YAML`.

**Machine-facing files** are the one exception. Each collection's `index.md` and `log.md` are OKF files, and they link with an absolute bundle-relative path that carries the extension:

```markdown
[API Connection Layer Pattern](/patterns/API-Connection-Layer-Pattern.md)
```

The target must exist on disk after URL-decoding.

## The structural convention

A collection folder normally carries three things:

| File | Role | Link form inside it |
| --- | --- | --- |
| `index.md` | OKF machine index — every page in the collection, with title and description | `/path/name.md` |
| `log.md` | Dated change log — what was added, corrected, or removed, and when | `/path/name.md` |
| a human landing page | The collection's prose and its entry/description table | bare slug |

The names `index.md` and `log.md` repeat in every collection. That repetition is the house convention, and those two names are exempt from the link-form rules above. The same goes for a human landing page whose H1 repeats the collection name. `architecture/index.md` and `architecture/Architecture.md` both open with `# Architecture`, and that is expected. `kb/testing/` is the one collection that carries only an `index.md` — it has no `log.md`, and its `index.md` doubles as the landing page for the `cypress/` sub-collection.

## Naming rules

- **A page name is unique across the whole wiki.** Uniqueness is checked wiki-wide, not per folder.
- **Keep the filename in step with the H1.** A page opening with `# API Connection Layer Pattern` lives in `API-Connection-Layer-Pattern.md`.
- **ADRs are numbered sequentially**: `ADR-NNN-Short-Slug.md`, with the same number in the H1 — `# ADR-004: HTTP Layer Contract for Ports`. The number is part of the name, so renumbering is a rename, and every inbound link moves with it.
- **Give every page a display title of its own.** The filename is the identity; the H1 is what a reader sees in the page list. Two pages must not open with the same H1, or the list shows two entries the reader cannot tell apart.

## Adding a page

1. **Pick a globally unique name.** Run the `find` command above first. Add a qualifier when the obvious name is taken — `API-Connection-Layer` and `API-Connection-Layer-Pattern` coexist, because they are different names; two files both called `API-Connection-Layer.md` would not.
2. **Create it in the right collection**, with frontmatter (`type`, `title`, `description`, `last_updated`) and an H1 that matches the filename.
3. **Register it in the collection's `index.md`**, using the OKF path form: `[Title](/collection/Page-Name.md)`.
4. **Add it to the collection's human landing page**, using the bare slug form: `[Title](Page-Name)`.
5. **Log it** with a dated entry under the `## YYYY-MM-DD` heading for that day in the collection's `log.md`, newest date first.
6. **Link it from the related pages**, using the bare slug form. When two pages have similar names, make the link text say which one is meant — "the API Connection Layer pattern page" and "the API Connection Layer architecture page", not "the API Connection Layer page".
