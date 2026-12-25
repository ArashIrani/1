# Story Reader — Database Architecture (Phase 2 Design)

**Status:** design only. No implementation, no schema applied, no SQL executed against any database.
**Source (read-only):** `C:\Users\Arash Irani\Desktop\Fixeded`
**Phase 1 output (read-only):** `C:\Users\Arash Irani\Desktop\Fixeded\Hermes_Output_20261225T124120`
**This document's directory:** `.../Hermes_Output_20261225T124120\Phase2_Schema_Design`

## 1. Purpose and scope

Design a minimum practical, portable data model and supporting architecture for a Persian story reader that can run:

- online on shared cPanel hosting with MySQL/MariaDB;
- offline on Windows with SQLite and no external database service.

Both targets must share the same logical model. The UI is still being edited and has not been exported; this design does not assume `src/App.tsx` or any application source exists. The API contract is therefore UI-agnostic.

Out of scope: physical reorganization of the archive, content editing, OCR, translation, recommendation engines, and any import execution.

## 2. Verified source facts

These were checked directly against the Phase 1 artifacts, not inferred from earlier summaries.

| Fact | Verified value |
|---|---|
| Story candidate rows | 1,494 |
| Episode candidate rows | 7,420 |
| Inventory file rows | 7,423 |
| Inventory categories | 7,420 HTML; 1 source/config; 1 text; 1 SQLite DB |
| Story confidence | HIGH 1,462; MEDIUM 28; LOW 4 |
| Episode confidence | HIGH 6,221; MEDIUM 214; LOW 985 |
| Episodes with unknown/empty number | 985 (all `episode_number_unknown`) |
| Episodes with duplicate number flags | 4 rows (2 stories) |
| Exact duplicate groups / redundant copies | 378 groups / 378 extra files |
| Probable duplicate pairs | 0 after filtering by differing episode numbers |
| Directory content-signature duplicate groups | 2 |
| Alias hypotheses | 712 |
| Similar-but-distinct story pairs | 1,695 |
| Ambiguous cases | 1,335 |
| Unassigned root files | 3 (`clean_manifest.json`, `report_groups.txt`, `stories_archive.db`) |
| Encodings for episodes | all 7,420 UTF-8 |
| Non-empty season/volume values | 0 |
| Stories with empty parent directory | 1 (`(root)`, which contains `index.html`) |
| `schema_mysql_v1.sql` | absent from the entire source tree |
| Legacy `stories_archive.db` | SQLite, read-only inspected; only `episodes` table, 7,041 rows, columns `id`, `story_title`, `episode_name`, `rel_path` |
| Validation report | PASS, 19 checks / 0 failed |

### Important correction: the filename prefix is not seven digits

The brief describes a seven-digit prefix. The actual inventory shows **7,419 filenames with a five-digit leading prefix** (e.g. `03959_...`, `04069_...`, `07028_...`) and **4 files with no leading digit** (`index.html`, `clean_manifest.json`, `report_groups.txt`, `stories_archive.db`).

The prefix is an **archive identifier**, not an episode number. There are 6,435 examples where the prefix differs from the detected episode number, e.g.:

- `03959_'گناه_عشق_6.html` → episode 6
- `04069_آبی_عشق_111(قسمت_آخر).html` → episode 111
- `04070_آبی_عشق_110.html` → episode 110

The design therefore stores `archive_id` separately from `episode_number`, and never derives one from the other.

### Legacy database

`stories_archive.db` is a SQLite file containing only a minimal `episodes` table (7,041 rows). It is not a schema for the full reader and does not contain stories, categories, users, progress, or import history. It is not the source of truth. It was inspected strictly read-only (`mode=ro`) with read-only metadata queries; no writes, DDL, or seed SQL were run against it or any other database.

## 3. Design goals

1. **Preserve provenance.** Keep original relative paths, filenames, sizes, encodings, hashes where available, and archive identifiers.
2. **Preserve uncertainty.** Unknown episode numbers stay `NULL`, not `0`; ambiguous stories stay provisional/reviewable; similar titles are not merged automatically.
3. **Preserve exact duplicates.** Every source file remains a file row; duplicate content is linked, not deleted or silently collapsed.
4. **Be portable.** One logical model, two physical schemas (MySQL/MariaDB and SQLite), with platform-specific DDL and a small driver/DAO boundary.
5. **Be maintainable.** Minimum practical tables, clear names, no speculative features, explicit optional/future sections.
6. **Be import-safe.** Idempotent re-runs, per-batch transactions, recorded errors, and no loss of successfully imported records.

## 4. Logical architecture

```
Phase 1 artifacts (CSV/JSON) ──► Import service ──► Relational schema
        (read-only)               (idempotent,          │
                                  batched, audited)      ├── story / story_alias
                                                         ├── episode / source_file
                                                         ├── duplicate / review tables
                                                         └── bookmark / progress / preferences
                                                                  │
                                                        API layer (JSON)
                                                                  │
                                                        Future UI (not exported)
```

- **Source of truth for content:** the archive files themselves. The database stores references, metadata, ordering, and user state; it does not become the only copy of the HTML.
- **Online:** PHP + PDO MySQL on cPanel; the same application code with a MySQL DSN.
- **Offline:** PHP + PDO SQLite on Windows; the same application code with a SQLite DSN and a local data directory.
- **UI:** consumes a JSON API. No UI source is assumed.

## 5. Core design decisions

### 5.1 Stable identifiers

- Core entities use deterministic text IDs, not auto-increment integers:
  - `st_` + 24 hex chars for stories (Phase 1 IDs are 28 chars total).
  - `ep_` + 24 hex chars for episodes.
  - `file_` + 24 hex chars for source files, or preserve the Phase 1 inventory `file_id` (32 hex) if preferred.
- Suggested deterministic inputs: story from normalized container/title identity; episode from `story_id + relative_path` (path is unique); file from `relative_path`.
- Surrogate integer auto-increment IDs are allowed only for child/review/batch tables where no natural key exists.
- IDs are stable across re-imports and portable across MySQL and SQLite because they are application-generated TEXT values, not database-generated sequences.

### 5.2 Episode numbering and ordering

- `episode_number` is `INT NULL`; `NULL` means unknown. Never use `0` for unknown.
- `number_status` distinguishes `known`, `unknown`, `ambiguous`, and `duplicate`.
- `season_or_volume` is nullable; the source has no non-empty values.
- `episode_order` is a deterministic integer: known numbers ascending, unknown numbers after known ones, tie-broken by archive ID/path. This supports reading without fabricating an episode number.
- There is **no unique constraint on `(story_id, episode_number)`** because the source contains duplicate episode numbers that must remain visible for review. Duplicate numbers are flagged in `anomaly_review`.
- A `CHECK` (where enforced by the platform) allows `NULL` or positive integers only.

### 5.3 Stories and merging

- One `story` row per candidate identity. Titles are not unique; similar titles can coexist.
- `identity_status` (`confirmed`, `provisional`, `under_review`) makes ambiguous grouping explicit.
- `story_alias` stores folders, titles, and related-directory names; it does not merge rows.
- `story_relationship` records similar/possible-duplicate pairs with confidence and review status. Accepting a relationship is a human action, never an automatic import merge.
- No `merged_into` pointer is needed for v1; if a future merge is approved, implement it as an explicit audited operation, not an import side effect.

### 5.4 Duplicates

- `source_file` has one row per discovered file, including exact duplicates. `sha256` is nullable and **not unique**.
- `duplicate_group`/`duplicate_member` link exact or probable groups and mark a representative.
- Each HTML file maps to an episode, including duplicate content, so counts and provenance are preserved. `episode.duplicate_of_episode_id` links a duplicate to a canonical episode when the pairing is known; otherwise it stays `NULL` and the duplicate group/review record is authoritative.
- The UI can filter “hide duplicates” but must not delete either file.

### 5.5 Users, bookmarks, progress, preferences

- `app_user` supports both single-user local mode (one seeded row) and multi-user online mode. Authentication is application-level (PHP sessions or another auth mechanism); password storage is outside this reader schema.
- `bookmark`, `reading_progress`, and `user_reading_preference` are keyed by `user_id`, so the same schema works locally and online.
- Progress is per episode and updatable; bookmarks are unique per user/episode.

### 5.6 Import and audit

- `import_batch` records each run; `import_error` records per-row failures without rolling back successful batches.
- Imports are idempotent via natural keys: `source_file.rel_path`, `episode.source_file_id`, and deterministic story/episode IDs.
- Re-runs skip or update the same rows and never create duplicates.

## 6. Table classification

### Essential for v1

`app_user`, `story`, `story_alias`, `episode`, `source_file`, `import_batch`, `import_error`, `bookmark`, `reading_progress`, `user_reading_preference`.

### Recommended at launch (review/duplicate management)

`duplicate_group`, `duplicate_member`, `story_relationship`, `anomaly_review`.

These are small and support the explicit requirements to preserve duplicates and keep ambiguous cases reviewable.

### Optional / future

`story_metadata` (author, description, cover, language, year, URL), `category` + `story_category` (the source contains no category data), and any future reading-list, rating, or annotation tables.

## 7. Integrity summary

- Primary keys: natural TEXT keys for core entities; surrogate integer keys for child/review tables.
- Foreign keys: `episode.story_id → story`, `episode.source_file_id → source_file` (unique), `source_file.import_batch_id → import_batch`, bookmark/progress/preference references, duplicate members, relationship pairs, review references.
- `ON DELETE RESTRICT` for relationships that would lose content or user state; imports do not delete existing rows.
- Unique constraints: `story_alias(story_id, normalized_alias, alias_type)`, `episode.source_file_id`, `source_file.rel_path`, bookmark/progress composite keys, preference `user_id`, relationship pair/type, duplicate member pair.
- No unique constraint on story title or `(story_id, episode_number)`.
- Nullable: episode number, season/volume, sha256, content metadata, review/user optional fields, legacy archive fields.
- Unknown numbering: `NULL` + `number_status='unknown'`; ordering uses `episode_order`.
- Ambiguous stories: `identity_status='provisional'` or `'under_review'`; no automatic merge.
- Exact duplicates: multiple `source_file` rows with the same `sha256`; duplicate group links; no deletion.

## 8. Portability approach

- Define the logical model once; generate/adapt DDL per platform.
- Use standard types and avoid MySQL-only features in core queries.
- JSON is stored as TEXT/JSON with application parsing; the portable choice is TEXT containing valid JSON.
- Enums are represented by VARCHAR/CHECK or application validation, not MySQL `ENUM`, for SQLite compatibility.
- Auto-increment differs (`AUTO_INCREMENT` vs `AUTOINCREMENT`); surrogate tables only.
- `ON UPDATE CURRENT_TIMESTAMP` is MySQL/MariaDB-specific; the app or a SQLite trigger handles `updated_at`.
- `INSERT ... ON DUPLICATE KEY UPDATE` (MySQL) vs `ON CONFLICT DO UPDATE` (SQLite) are isolated in the import DAO.
- MySQL/MariaDB: `utf8mb4`, `InnoDB`, explicit collation; cPanel creates the database/user with least privileges.
- SQLite: UTF-8, `PRAGMA foreign_keys=ON`, WAL, `busy_timeout`; single-writer local use.
- See `MYSQL_MARIADB_MAPPING.md` and `SQLITE_MAPPING.md` for details and incompatibilities.

## 9. Application architecture recommendation

**Simplest practical arrangement:** one PHP application with a front controller, PDO, and a configuration switch for MySQL vs SQLite.

- **cPanel online:** PHP + PDO MySQL, Apache-provided, HTTPS, sessions for user/admin auth, prepared statements, scheduled/cron or authenticated admin import.
- **Windows offline:** PHP + PDO SQLite, database file in a writable app-data directory (not inside the read-only archive), PHP built-in server or a small bundled server for local use.
- **Desktop wrapper:** not required for a single-user local installation if the user can run a start script and open a browser. A desktop wrapper (Electron/Tauri/embedded PHP) may be warranted for non-technical distribution or offline file association, but that packaging choice is not assumed and is listed as an open decision.
- A local PHP runtime is sufficient for v1; SQLite removes the need for a database service. If packaging requires a single executable, a wrapper is a separate delivery decision.

The same logical schema and API are used; only the DSN, driver, DDL/migrations, and a few SQL idioms differ.

## 10. Import strategy (summary)

Detailed in `IMPORT_STRATEGY.md`. In brief: preflight and dry-run, deterministic IDs, batched transactions, per-row error capture, exact-duplicate preservation, ambiguous/provisional story handling, no guessing of unknown numbers, idempotent re-runs, and post-import count reconciliation against 1,494 stories / 7,420 episodes / 7,423 inventory rows.

## 11. UI/API readiness (summary)

Detailed in `API_CONTRACT.md`. The future UI will need story lists/details, episode lists with unknown-number handling, search, bookmarks, reading progress, preferences, aliases/related-story signals, a review queue for duplicates/ambiguous numbering, and admin import status/errors. No existing components or `src/App.tsx` structure are assumed.

## 12. Risks, limitations, and blockers

- `schema_mysql_v1.sql` is absent; no implementation can claim compatibility with a real schema. This design is standalone and does not depend on it.
- The UI has not been exported; API shapes are proposals, not confirmed component contracts.
- The source contains no categories, authors, descriptions, covers, or season/volume data; those fields are optional/empty on import.
- 985 episodes have unknown numbers and 4 rows carry duplicate-number flags; these must remain reviewable.
- Exact duplicates are content-identical but their original is undetermined; preserve both and link, don't choose a “real” one.
- `stories_archive.db` is a partial 7,041-row legacy export; do not treat it as complete or authoritative.
- The filename prefix is 5 digits in practice, not 7; store it as `archive_id`, not an episode number.
- No full import or schema application was performed, per the task.

## 13. Final verification

- All referenced Phase 1 artifacts exist and were inspected: `normalized_stories.csv`, `normalized_episodes.csv`, `inventory_full.csv`, `grouping_report.json`, `sample_grouped_preview.json`, `app_grouping_patch_notes.md`, `validation_report.json`, and read-only `stories_archive.db`.
- Field mappings in `DATA_MAPPING.md` use the actual CSV headers and JSON keys verified in this phase.
- The design does not depend on `schema_mysql_v1.sql` (absent) and does not execute the Phase 1 SQL seed.
- No modifying SQL was executed. The only database interaction was a read-only connection to `stories_archive.db` with `SELECT`/`PRAGMA` metadata queries, required by the investigation; there were no inserts, updates, deletes, DDL, or schema changes.
- Source integrity: all 7,423 files in `source_integrity_after.csv` still match their SHA-256 values. One additional post-scan file, `Hermes_Output_20261225T124120.rar`, exists outside that manifest; it was not modified by this phase.
- Phase 1 artifacts were only read. The only new directory is `Phase2_Schema_Design`, and all Phase 2 files are inside it.