# Open Decisions — Requiring User Input

**Status:** design only. These are the genuine choices that affect implementation; none blocks the logical model itself. Recommendations are provided to reduce the number of questions.

## 1. Online user model and authentication

- **Options:** (a) single shared account/session for all online users; (b) multi-user registration/login with per-user bookmarks/progress; (c) hybrid: local single-user mode, optional online accounts.
- **Recommendation:** (c), using the `app_user` table; seed one local user for offline and support online accounts when the deployment model is confirmed. Authentication/password storage remains application-level.
- **Why it matters:** bookmarks/progress are keyed by `user_id`; multi-user changes deployment, security, and session design.
- **Blocking for:** auth, bookmark/progress ownership, hosting configuration.

## 2. Duplicate episodes: import all vs representative-only

- **Options:** (a) import all 7,420 episodes, keep every duplicate file, link duplicates, allow UI filtering; (b) import one representative per duplicate group and hide/skip others; (c) import all but expose a single reading item per group.
- **Recommendation:** (a). It preserves the 378 redundant files and 7,420 episode provenance; duplicates remain reviewable and reversible.
- **Why it matters:** affects counts, reader duplication, storage references, and review workload.
- **Blocking for:** import counts, UI behavior, duplicate groups.

## 3. Story merging and review authority

- **Options:** (a) never auto-merge; manual curator/admin approval with audit; (b) auto-merge only very high-confidence pairs (rejected: violates the “do not automatically merge similar titles” requirement); (c) no merges at all, relationships only.
- **Recommendation:** (a), with an explicit approval role and audit trail. Keep `story_relationship.review_status` and `anomaly_review`.
- **Why it matters:** merging is a data-integrity action; it needs ownership and accountability.
- **Blocking for:** review workflow, roles, whether merging is ever supported.

## 4. Desktop packaging and runtime

- **Options:** (a) local PHP server + browser + SQLite (simplest for technical users); (b) bundled PHP/Apache or embedded runtime; (c) desktop wrapper (Electron/Tauri/embedded PHP) for a polished app; (d) separate native/other client.
- **Recommendation:** (a) for v1; consider (b)/(c) only if distribution to non-technical users or a native look/feel is required. A local PHP runtime is sufficient for single-user offline use; SQLite removes the need for a database service.
- **Why it matters:** determines installation, updates, file access, and whether a wrapper is necessary.
- **Blocking for:** distribution/installation and offline UX.

## 5. Legacy `stories_archive.db`

- **Options:** (a) ignore it (recommend; it is a partial 7,041-row export and not authoritative); (b) read-only reconciliation/report against Phase 1; (c) import it as a fallback/fallback source.
- **Recommendation:** (a) or (b). Do not let it override Phase 1 without explicit comparison and approval.
- **Why it matters:** 7,041 vs 7,420 episodes; potential duplicate/conflicting titles.
- **Blocking for:** whether any legacy reconciliation step is included.

## 6. Root `index.html` and non-HTML files

- **Options:** (a) keep Phase 1 treatment: root story `(root)` with `index.html` as its only episode; keep non-HTML root files as source files; (b) exclude `index.html` from stories/episodes but keep it as a source file; (c) treat root content as a separate container/non-story.
- **Recommendation:** (a) for continuity with Phase 1, with a review note; or (b) if the reader should only present story folders. This changes counts by one episode/story.
- **Why it matters:** exact totals and the root story are ambiguous by nature.
- **Blocking for:** exact story/episode counts and root display.

## 7. Unknown-numbered episodes in the UI

- **Options:** (a) show after known episodes, deterministically ordered, searchable; (b) hide until numbered; (c) separate “unnumbered” section/filter.
- **Recommendation:** (a) with an optional filter; 985 episodes would otherwise be invisible.
- **Why it matters:** user discoverability and reading order.
- **Blocking for:** UI default/order, not the schema.

## 8. Import snapshot: Phase 1 artifacts vs a fresh scan

- **Options:** (a) use Phase 1 CSVs/JSON (recommend; already validated and hashed where available), verifying source hashes; (b) run a fresh scan before import (captures any changes, including the post-scan `.rar`); (c) diff Phase 1 vs a fresh scan and import only changes.
- **Recommendation:** (a) for this design, with hash verification; (b) if the archive has changed or the user wants a current snapshot. The `.rar` and any post-scan files must be explicitly in or out of scope.
- **Why it matters:** Phase 1 is a snapshot; the source directory now has one extra post-scan file.
- **Blocking for:** which file set is authoritative and exact counts.

## 9. Timestamps and timezone

- **Options:** (a) UTC ISO-8601 everywhere (recommend); (b) local time with offset; (c) Unix timestamps.
- **Why it matters:** display consistency, sorting, and audit readability.
- **Blocking for:** non-critical; can default to UTC.

## 10. Content reference vs copy

- **Options:** (a) reference archive files by relative path (recommend; archive remains read-only); (b) copy HTML/content into the app's storage for offline portability; (c) hybrid (reference online, copy offline).
- **Why it matters:** offline deployment, backup size, and whether the archive must remain untouched.
- **Blocking for:** offline packaging/data layout; (c) is a likely compromise.

## 11. Categories/taxonomy

- **Options:** (a) defer categories (recommend; source has none); (b) include empty category tables for future use; (c) derive categories from folder names.
- **Why it matters:** scope and import complexity; deriving categories from folders may create noisy taxonomy.
- **Blocking for:** optional feature only.

## 12. Backup, retention, and import rollback policy

- **Options:** (a) backup before every import, retain batches, roll back by batch/backup (recommend); (b) minimal backups, manual recovery; (c) automatic deletion of import-created rows on failure.
- **Why it matters:** operational risk and user data safety.
- **Blocking for:** production/import operations, not the logical model.

## 13. Multi-device/sync scope

- **Options:** (a) single device only (recommend for v1); (b) add sync later.
- **Why it matters:** SQLite local is single-writer; online MySQL could support multiple devices, but sync/conflict rules are a separate design.
- **Blocking for:** deployment scope; not the core schema.

## 14. Local authentication/lock

- **Options:** (a) no local auth (single-user machine) (recommend for v1); (b) OS user/app lock; (c) local PIN.
- **Why it matters:** offline privacy/security vs complexity.
- **Blocking for:** local UX, not the schema.