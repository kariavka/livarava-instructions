---
description: "Use when writing, naming, renaming or indexing a report in any LivaRava reports/ directory, or when updating a reports/README.md index."
applyTo: "**/reports/**"
---
# Reports

A report is a written finding — an audit, review, analysis, inventory,
estimation, security or maintenance report — stored as Markdown under a
repository's `reports/` directory. This file is the single source of truth for
how reports are named, stamped and indexed. Other instruction files point here;
they do not restate the convention.

## 1. File name

```
reports/YYYY-MM-DD_HHMMSS_<type>_<scope>.md
```

- `YYYY-MM-DD_HHMMSS` is the report's **creation** time, in **UTC**, 24-hour.
- `<type>` is one lowercase word: `audit`, `review`, `analysis`, `inventory`,
  `estimation`, `security`, `maintenance`.
- `<scope>` is lowercase kebab-case naming what the report is about, not the
  repository it lives in and not the agent that wrote it.

Examples:

```
reports/2026-12-16_123015_audit_sparks-backend.md
reports/2026-12-16_143520_review_sparks-architecture.md
reports/2026-12-16_171045_estimation_sparks-mvp.md
```

A report that belongs to a sub-area keeps the same shape one level down, as
`reports/security/2026-07-02_105245_inventory_bot-leads.md` does.

## 2. The timestamp

- The timestamp is fixed when the report is created and never changes.
- **Do not rename a report when its content is updated.** A later edit moves
  `updated` in the front matter; the file name stays.
- Two reports created in the same second are distinguished by their `<scope>`,
  which must already differ. If scope and second both collide, the second
  report is a new version of the first and does not need a second file.
- Never invent a timestamp. For a report whose creation time cannot be
  established, leave the name unstamped, index it as time unknown, and say so
  in the migration or maintenance report that touched it.

Evidence for an existing report's creation time, strongest first:

1. `created` in the report's own front matter.
2. A generation timestamp inside the report or a paired data file, such as the
   `generated_at_utc` that `livarava/ops/` scripts write into their JSON.
3. A timestamp in the report's original file name.
4. The commit that added the file, where the directory is tracked.
5. The file's creation time, `stat -c %w`. This is the weakest: an in-place
   rewrite by a tool that replaces the file, `sed -i` among them, resets it to
   the time of that edit rather than the time of writing.

Record which of these was used whenever a timestamp is recovered rather than
observed.

## 3. Front matter

Every new report opens with YAML front matter:

```yaml
---
title: <the report's own H1 title>
date: YYYY-MM-DD
created: YYYY-MM-DDTHH:MM:SSZ
updated: YYYY-MM-DDTHH:MM:SSZ
type: <type>
scope: <scope>
project: <repository name>
agent: <model or tool that wrote it>
status: complete
---
```

- `created` and `updated` are ISO 8601 UTC with a `Z` suffix. `created` matches
  the timestamp in the file name, to the second; a disagreement between the two
  means the rename and the record have come apart, and is an error.
- `updated` equals `created` on first write and moves when the report's
  **findings** change. Normalising the metadata envelope — adding `created` to
  an older report, correcting a reference after a rename — is not a change to
  the findings and does not move it.
- Where a value genuinely cannot be established, write `unknown` rather than
  omitting the field or guessing one, as the older reports already do for
  `agent`, `branch` and `commit`. `created: unknown` is a record that the
  evidence was looked for and is not there, which stops the next agent
  repeating the search.
- `date` stays for backward compatibility and is the creation date.
- `branch` and `commit` are optional; include them when the report's findings
  are tied to a revision.
- Keep any field an existing report already carries. Adding a field is allowed;
  silently dropping one is not.

## 4. The index

Every `reports/` directory carries a `README.md` index and nothing else at that
name. It lists every report in the directory and its sub-directories:

- Sorted by creation timestamp, **newest first**.
- One row per report: created time, type, scope, and a Markdown link whose text
  is the report's `title`.
- `type` and `scope` come from the report's front matter, which may be more
  specific than the file name's `<scope>` segment.
- A report with no established timestamp is shown as `YYYY-MM-DD (time
  unknown)` and sorts at the start of its day.

Rebuild the index whenever a report is added, renamed or removed.

## 5. References between reports

- Reference a report by its path, so the link keeps working: `reports/<file>`
  within the same repository.
- A report in **another** repository is always qualified with that repository's
  name, as `livarava-www/reports/<file>`. A bare `reports/<file>` in a row
  about another repository is ambiguous and breaks as soon as the two
  repositories' reports stop sharing a file name.
- When a report is renamed, update every reference to it in the same change,
  and verify that no reference is left pointing at the old name.

## 6. Paired data files

A report generated together with a data file keeps the data file on the
report's basename, so the pair stays obvious:

```
reports/security/2026-07-02_105245_inventory_bot-leads.md
reports/security/2026-07-02_105245_inventory_bot-leads.json
```

Renaming one means renaming the other in the same change, and updating whatever
reads it. Where the reader is application code — the `--report` usage examples
in `livarava/ops/fixes/` are the known case — only the path is updated, never
the behaviour, and the change needs the same authorization as any other change
to that code.

A generator that writes reports must emit this convention's file name itself.
A script still producing a free-form name re-breaks the directory every time it
runs.

## 7. Constraints

- Do not delete a report. Superseding one means writing a new report and
  linking back, not removing the old file.
- A report is a record, not a work product to refactor. Change its content only
  to correct it, and move `updated` when you do.
- `/home/smart/livarava/reports` is listed in that repository's `.gitignore`,
  so its reports are not tracked. Treat the directory as the record anyway: the
  naming, indexing and reference rules apply whether or not git sees the file.
