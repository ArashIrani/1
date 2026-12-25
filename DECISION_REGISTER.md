# Decision Register — Phase 2.1

**Scope:** Final review of `OPEN_DECISIONS.md` and the explicit requirements/approvals in the Phase 2 and Phase 2.1 instructions. No user approval is invented. “Approved” means explicitly stated by the user or an explicit Phase 2 constraint; “default” means a safe documented recommendation that can be used without a new question unless it materially changes the first implementation; “approval required” means a genuine choice with material impact.

## A. Already explicitly approved / constrained

| Decision | Basis | Effect |
|---|---|---|
| **Hybrid storage model:** offline references the original HTML archive (no copy/move/rename/modify); online copies imported HTML into application-controlled hosting storage; the database stores metadata and storage references, not HTML content | Explicit in the Phase 2.1 task | Schema/import/API must include storage backend/key/state and an online copy/verify/resync lifecycle. See `STORAGE_MODEL_AUDIT.md`. |
| **Do not automatically merge similar stories**; similar titles are not proof of identity; do not invent certainty | Phase 2 requirement; Phase 2.1 “Do not automatically merge any stories” | All 21 story-level pairs remain review rows; 17 content-identical merge candidates and 4 content-different non-duplicates; no merge in import. |
| **Same logical data model** for MySQL/MariaDB (cPanel) and SQLite (Windows offline); online MySQL, offline SQLite with no external DB service | Phase 2 requirements | One logical schema; platform-specific DDL/pragmas/idioms isolated. |
| **Do not assume the Google AI Studio UI has been exported / no `src/App.tsx` or app source** | Phase 2 requirement; Phase 2.1 repeat | UI/API contract is proposed, not component-bound; no UI source dependency. |
| **Preserve Persian text/Unicode**; source archive and Phase 1 outputs read-only; no full re-scan/implementation/SQL in this validation | Phase 2/2.1 constraints | UTF-8/utf8mb4, relative paths, read-only evidence handling. |

These are constraints/approvals, not open choices.

## B. Safe v1 defaults (use without a new approval unless a material change is requested)

| # | Decision | v1 default | Why it is safe / source |
|---|---|---|---|
| B1 | Online user model / authentication | Local single-user mode with one seeded `app_user`; optional online accounts later; app-level auth/session; passwords outside this reader schema | `OPEN_DECISIONS.md` #1 recommendation (c); schema supports `user_id`-keyed bookmarks/progress. Material only if online multi-user is required (then C1). |
| B2 | Duplicate episodes | Import all 7,420 episodes; keep every duplicate file; link duplicates via groups/members; UI may filter | `OPEN_DECISIONS.md` #2 recommendation (a); preserves 378 redundant files and 7,420 provenance. |
| B3 | Story merging | Never auto-merge; v1 review-only; manual curator merge only if a merge action is explicitly added (then C2) | `OPEN_DECISIONS.md` #3 recommendation (a); satisfies “no automatic merge.” |
| B4 | Desktop packaging | Local PHP server/browser + SQLite for v1; no desktop wrapper unless non-technical distribution requires it | `OPEN_DECISIONS.md` #4 recommendation (a); SQLite removes the DB service; packaging is delivery, not DB correctness. |
| B5 | Legacy `stories_archive.db` | Do not import as authoritative; optional read-only reconciliation report against Phase 1 | `OPEN_DECISIONS.md` #5 recommendation (a/b); it is a partial 7,041-row export. |
| B6 | Root `index.html` / non-HTML files | Keep Phase 1 treatment: root story `(root)` with `index.html` as its episode; non-HTML root files remain source files | `OPEN_DECISIONS.md` #6 recommendation (a); preserves 1,494/7,420/7,423 counts and Phase 1 behavior. |
| B7 | Unknown-numbered episodes in UI | Show after known episodes, deterministic order, searchable; optional filter/hide | `OPEN_DECISIONS.md` #7 recommendation (a); 985 episodes would otherwise be invisible. |
| B8 | Import snapshot | Use Phase 1 artifacts with hash verification; fresh scan only if the archive changed or the user requests a current snapshot | `OPEN_DECISIONS.md` #8 recommendation (a); Phase 1 is validated and hashed where available. Exact inclusion of the post-scan `.rar` is C3. |
| B9 | Timestamps/timezone | UTC ISO-8601 everywhere; app-set values; no reliance on DB defaults | `OPEN_DECISIONS.md` #9 recommendation (a); consistent sorting/audit. |
| B10 | Content storage | Offline: reference archive, no copy. Online: copy to app-controlled storage, verify hash, store backend/key/state | Hybrid approval (A); implementation details in `STORAGE_MODEL_AUDIT.md`. |
| B11 | Categories/taxonomy | Defer; optional empty `category`/`story_category` only if required; do not derive noisy folder categories | `OPEN_DECISIONS.md` #11 recommendation (a); source has no categories. |
| B12 | Backup/rollback/retention | Backup before import; retain batches; roll back by backup/batch/import ownership; no destructive deletes without approval | `OPEN_DECISIONS.md` #12 recommendation (a); protects user/source data. |
| B13 | Multi-device/sync | Single-device v1; no sync/conflict rules | `OPEN_DECISIONS.md` #13 recommendation (a); SQLite local single-writer; sync is a separate design. |
| B14 | Local authentication/lock | No local auth/OS user for single-user v1; optional app lock/PIN later | `OPEN_DECISIONS.md` #14 recommendation (a); low complexity for a local single-user install. |
| B15 | IDs | Preserve all existing 1,494/7,420/7,423 IDs; use `ID_GENERATION_SPEC.md` for new records: st/ep/usr 20 hex (23 chars), file 24 hex no prefix (SHA-1[:24]); do not recompute episode IDs | Corrected by this validation; technical default, not a user choice. Prevents the Phase 2 24/32-hex/SHA-256 errors. |
| B16 | Story-level duplicate handling | 21 `story_relationship` rows; 17 merge candidates (review), 4 not-duplicates; no auto-merge; optional cluster/decision fields | Data finding from `DUPLICATE_STORY_RECONCILIATION.md`; preserves all pairs for review. |
| B17 | Legacy ID root exception | Preserve root story `st_dbe0cc16b2cc23e58ffc`; document it; do not recompute | ID verification finding; prevents changing a valid ID. |

## C. Genuinely require user approval before implementation

Only these have material impact on the first implementation/deployment and are not safely settled by the documented recommendations.

| # | Decision | Why approval is material | Recommended default if the user wants one |
|---|---|---|---|
| C1 | Online user model: single shared account vs multi-user registration/login | Determines auth/session design, deployment, bookmark/progress ownership, and whether the online app is single- or multi-tenant. | Local single-user + optional online accounts; if online multi-user is intended, approve it explicitly. |
| C2 | Story merge scope: v1 review-only/no merge vs manual curator merge workflow/approver | If the UI includes a merge action, it needs an approval role, audit, and episode/file remap rules; otherwise the design stays review-only. | Review-only in v1; no merge action. If manual merge is required, approve workflow/approver and remap procedure. |
| C3 | Import snapshot/scope: Phase 1 only vs include the post-scan `Hermes_Output_20261225T124120.rar`/files outside the snapshot | Changes authoritative counts/content and whether the `.rar`/extra files are imported; affects 7,423 vs a different file set. | Phase 1 snapshot only, with hash verification; exclude the post-scan `.rar` unless approved. |
| C4 | Online storage deployment target: application-controlled local disk vs object/storage service; archive remains master | Determines hosting, backup/restore, access control, quotas, and how storage keys/verification are implemented; the hybrid principle is approved, but the concrete target is not. | App-controlled storage on the cPanel account (or the host's approved storage), archive remains master, DB + storage backed up together. |

If the user declines C1–C4 or chooses the recommended defaults, the design can proceed without further questions on these items.

## D. Not requesting approval (technical details with no material first-implementation effect)

- Exact index lists, column order, MySQL/SQLite DDL syntax differences, PDO/transaction batch sizes, API pagination defaults, error-code wording, and UI layout details.
- The corrected ID lengths/formulas (B15) and storage schema extension (B10/C4) are implementation requirements, not preferences; they should be applied, not approved as alternatives.
- Whether to display duplicates/unknowns by default can use the B2/B7 defaults unless the product owner wants a different UI default.

## E. Summary

- **A (approved/constrained):** 5 items, led by the hybrid storage model and no automatic story merging.
- **B (safe v1 defaults):** 17 items, including user model, duplicate handling, packaging, legacy DB, root file, unknown episodes, snapshot, timestamps, categories, backup, sync scope, local auth, IDs, duplicate representation, and root ID exception.
- **C (genuine approval):** 4 items — online user model, story merge scope/approver, import snapshot/scope (including the post-scan `.rar`), and online storage deployment target.
- **D:** no approval requested for technical details with no material first-implementation effect.

No approval has been invented. The only explicit approval in the current instruction is the hybrid storage model; the no-auto-merge/same-model/UI-not-exported items are explicit constraints.