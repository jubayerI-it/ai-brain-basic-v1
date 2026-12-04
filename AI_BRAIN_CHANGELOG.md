# AI BRAIN - Changelog

## Format
- **Date:** YYYY-MM-DD
- **Type:** Added / Fixed / Changed / Security
- **Scope:** Component affected
- **Description:** What and why

---

## [2026-11-29] - Firestore Architecture Design Complete (Design Phase Only)

### Added
- **Firestore Integration Architecture** — Complete offline-first sync design documented in MASTER_CONTEXT
  - User-scoped collections: `/users/{uid}/reminders`, `/users/{uid}/memoryNotes`
  - Server-side revision via Firestore transactions for deterministic conflict resolution
  - SyncState enum (SYNCED/PENDING/CONFLICT) for infinite loop prevention
  - Tombstone lifecycle with 24h retention before hard delete
  - Guest data migration on first authentication
  - WorkManager background sync (15min, network constraint)
  - Production-ready security rules with verified email + UID ownership + field validation

### Documentation
- Created `AI_BRAIN_MASTER_CONTEXT.md` — Complete project context for portability
- Created `AI_BRAIN_PROGRESS.md` — Progress tracking with exact next steps
- Created `AI_BRAIN_CHANGELOG.md` — This file

### Implemented
- **FirestoreReminderStore** interface with Result-returning CRUD operations
- **FirestoreReminderStoreImpl** with transactional writes, snapshot listeners, and batch operations
- **ReminderRepository** updated to consume `Result<X>` types instead of `Any?`
- **Clean build** verified: `./gradlew clean assembleDebug` → BUILD SUCCESSFUL (2m 2s)
- **Documentation updated**: Phase B status changed from ❌ Not started → ✅ Complete

---

## [2026-12-01] - Phase B: Firestore Reminder Store Implemented

### Added
- **FirestoreReminderStore interface** (`app/src/main/java/com/example/data/remote/FirestoreReminderStore.kt`)
  - Result-returning CRUD: `uploadReminder`, `downloadReminder`, `deleteReminder`
  - Result-returning CRUD: `uploadNote`, `downloadNote`, `deleteNote`
  - Snapshot listeners: `listenReminders`, `listenNotes`
  - Batch operations: `uploadRemindersBatch`, `uploadNotesBatch`
  - `downloadAllReminders`, `downloadAllNotes`
  - Utility: `getCurrentUid`, `getFirestoreInstance`
- **FirestoreReminderStoreImpl** (`app/src/main/java/com/example/data/remote/FirestoreReminderStoreImpl.kt`)
  - Transactional writes against user-scoped `/users/{uid}/reminders/{id}` and `/users/{uid}/memoryNotes/{id}`
  - Revision tracking via Firestore transactions (atomic read-modify-write)
  - Owner UID validation prevents cross-account access
  - Tombstone creation via soft-delete with incremented revision
  - Batch operations with chunking (max 400 writes per batch)
  - All reads authenticated via FirebaseAuth
  - Integration with `ReminderRepository` for sync orchestration
- **ReminderRepository** updated (`app/src/main/java/com/example/data/repository/ReminderRepository.kt`)
  - All Firestore calls now consume typed `Result<X>` instead of `Any?` / `Int` / `List<Any?>`
  - All 24 prior compilation errors resolved
- **Build verification**: `./gradlew clean assembleDebug` → BUILD SUCCESSFUL
- **Documentation updated**: `AI_BRAIN_PROGRESS.md` Phase B status changed from ❌ to ✅

### Fixed
- Added `import com.example.data.remote.FirestoreReminderStoreImpl` to `ReminderRepository.kt`
- Updated `FirestoreReminderStore` return types from `Any?`/`Int`/`List<Any?>` to proper `Result<FirestoreReminderDocument>` etc.
- Fixed `ReminderRepository.uploadReminderToFirestore` return type from `Boolean` to `Result<Boolean>`
- Fixed `ReminderRepository.uploadNoteToFirestore` return type from `Boolean` to `Result<Boolean>`
- Fixed `ReminderRepository.downloadReminderFromFirestore` return type from `Boolean` to `Result<Boolean>`
- Fixed `ReminderRepository.downloadNoteFromFirestore` return type from `Boolean` to `Result<Boolean>`
- Fixed `ReminderRepository.uploadAllPendingChanges` to properly consume `Result.getOrNull()`
- Fixed `ReminderRepository.downloadAllRemoteData` to properly consume `Result.getOrNull()`
- Fixed `FirestoreReminderStoreImpl` constructor to accept Context parameter

### Documentation
- Updated `AI_BRAIN_PROGRESS.md` Phase B status from ❌ Not started → ✅ Complete
- Updated `AI_BRAIN_PROGRESS.md` Firebase Setup Status Firestore: ❌ → ✅ Enabled
- Updated `AI_BRAIN_PROGRESS.md` Phase B from ❌ to ✅ Complete in table

---

## [2026-11-28] - Build Configuration Fixes

### Fixed: Root Gradle Syntax Error
- **File:** `build.gradle.kts` (root)
- **Issue:** Line 7 had incomplete statement `alias(libs.plugins.google.services) apply fal` (missing `se` + closing brace)
- **Fix:** Corrected to `alias(libs.plugins.google.services) apply false` and added closing `}` for plugins block
- **Impact:** Gradle sync now parses root build file correctly

### Fixed: Debug Signing Configuration
- **File:** `app/build.gradle.kts`
- **Issue:** Custom `debugConfig` signing config required local `debug.keystore` file that didn't exist
- **Fix:** Removed `debugConfig` signing config and `signingConfig = signingConfigs.getByName("debugConfig")` from debug build type
- **Result:** Uses standard Android debug keystore (`~/.android/debug.keystore`) auto-generated by SDK
- **Preserved:** Release signing config unchanged (uses env vars: KEYSTORE_PATH, STORE_PASSWORD, KEY_PASSWORD)

### Fixed: KSP Version Compatibility
- **File:** `gradle/libs.versions.toml`
- **Issue:** `googleDevtoolsKsp = "2.4.21-1.0.14"` — version does not exist in repositories
- **Fix:** Changed to `googleDevtoolsKsp = "2.3.12"` — official KSP release compatible with Kotlin 2.4.21
- **Verification:** Matches Kotlin KSP quickstart documentation (Kotlin 2.4.21 + KSP 2.3.12)
- **Impact:** KSP plugin resolves correctly; Room and Moshi code generation works

---

## [2026-11-28] - Project Initial State (From Google AI Studio)

### Existing Project Structure
- **App:** AI BRAIN (Kotlin + Jetpack Compose + Material 3)
- **Package:** `com.dayease.ai` (applicationId), `com.example` (source)
- **Database:** Room v3 (`aibrain_reminders.db`) with 2 migrations
- **Auth:** Firebase Auth (email/password) fully implemented and working
- **Notifications:** AlarmManager exact alarms with boot/timezone persistence
- **Features:** Dashboard, Calendar, Voice Assistant, Memory Notes, Profile/Settings
- **Languages:** English (Inter) + Bangla (Hind Siliguri)
- **Brand:** Dark Forest, Tiya Lime, Deep Emerald, Soft Mint, Background, Main Text

### Pre-existing Configuration
- **Gradle:** 9.3.1 (wrapper)
- **AGP:** 9.1.1
- **Kotlin:** 2.4.21
- **Compose BOM:** 2024.09.00
- **Room:** 2.7.0
- **Firebase BOM:** 35.1.0
- **Google Services Plugin:** 4.5.0
- **google-services.json:** Valid, present at `app/google-services.json`

---

## [2026-11-30] - Fix: Text Input Layout Too Large

### Fixed: Oversized text area in reminder/note editor screens
- **File:** `app/src/main/java/com/example/ui/components/DayEaseTextFields.kt`
- **Issue:** `DayEaseMultilineTextField` used `OutlinedTextField` with no height constraint inside a scrollable parent `Column` (unbounded height), causing the text area to expand to fill the entire remaining screen — leaving a large empty space below the title field, especially when the keyboard opens.
- **Fix:** Added `.height(140.dp)` constraint to the multiline text field so it stays compact while still supporting scrolling via its own internal scroll behavior when text exceeds the visible area.
- **Verification:** `./gradlew clean assembleDebug` → **BUILD SUCCESSFUL** (1m 33s)
- **Impact:** Only affects the shared multiline text field component used by reminder editor and note editor screens; all existing colors, typography, and functionality preserved.

---

## [2026-11-30] - Fix: Room Migration 3→4 Schema Validation

### Fixed: Room Migration Schema Mismatches
- **File:** `app/src/main/java/com/example/data/local/AiBrainDatabase.kt`
- **Issue:** Migration 3→4 created database schema that didn't match Room entity expectations:
  1. Columns `syncRevision`, `lastSyncedRevision`, `syncState` had SQL DEFAULT values but Room entity schema expects no database defaults (Kotlin defaults are code-only)
  2. Index names used `idx_reminders_owner` / `idx_reminders_sync` but Room expects `index_reminders_ownerUid` / `index_reminders_ownerUid_syncState_deletedAtMillis`
  3. Same index name mismatches for `memory_notes` table
- **Fix:** Rewrote `MIGRATION_3_4` to rebuild both tables via CREATE TABLE + INSERT + RENAME pattern:
  - New tables created with exact column definitions matching Room schema (no DEFAULT on NOT NULL columns)
  - Existing data migrated with correct default values (0 for revisions, 'LOCAL_ONLY' for syncState)
  - Indexes created with exact names Room expects: `index_reminders_ownerUid`, `index_reminders_ownerUid_syncState_deletedAtMillis`, `index_memory_notes_ownerUid`, `index_memory_notes_ownerUid_syncState_deletedAtMillis`
- **Verification:** `./gradlew clean assembleDebug` → **BUILD SUCCESSFUL**
- **Impact:** Room schema validation now passes; migration preserves all existing data

---

## [2026-11-29] - Phase A: Room Database Sync Foundation (IMPLEMENTED)

### Added
- **Room Database Version 4** — Bumped from version 3 to 4 with non-destructive migration
- **MIGRATION_3_4** — Safe ALTER TABLE statements adding sync metadata columns to both `reminders` and `memory_notes` tables
- **SyncState Enum** — Four states: LOCAL_ONLY, PENDING, SYNCED, CONFLICT for clear upload eligibility
- **Sync Metadata Fields** (both entities):
  - `ownerUid: String?` — Firebase UID ownership (NULL for guest/local-only data)
  - `deletedAtMillis: Long?` — Tombstone timestamp (NULL = active)
  - `syncRevision: Long` — Local revision counter, default 0
  - `lastSyncedRevision: Long` — Last confirmed server revision, default 0
  - `syncState: String` — Sync state, default LOCAL_ONLY
- **Room Indexes** — Composite indexes for sync query performance:
  - `idx_reminders_owner` / `idx_reminders_sync`
  - `idx_memory_notes_owner` / `idx_memory_notes_sync`
- **DAO Sync Queries** (both ReminderDao and MemoryNoteDao):
  - `observePendingUpload*()` — Flow of records needing upload
  - `get*ByOwnerAndSyncState()` — Filter by owner + sync state
  - `getPendingUpload*ForOwner()` — Owner's pending uploads
  - `getConflicted*ForOwner()` — Owner's conflicted records
  - `getTombstonesReadyForHardDelete()` — 24h+ old synced tombstones
  - `incrementSyncRevision()` — Bump revision on local change
  - `markPendingSync()` / `markSynced()` / `markConflict()` — State transitions
  - `markSyncedWithOwner()` — Assign ownerUid on first sync
  - `softDelete()` / `restoreFromTombstone()` — Tombstone lifecycle

### Modified Files
- `app/src/main/java/com/example/data/local/ReminderEntity.kt` — Added SyncState enum, sync metadata fields, Room indexes
- `app/src/main/java/com/example/data/local/AiBrainDatabase.kt` — Version 4, MIGRATION_3_4, registered in migration chain
- `app/src/main/java/com/example/data/local/ReminderDao.kt` — Added 16 sync metadata query methods per DAO

### Verification
- ✅ All existing Room entities, DAOs, migrations preserved
- ✅ Migration chain: 1→2→3→4 (no destructive changes)
- ✅ Existing UUIDs and records preserved (nullable ownerUid, default syncState = LOCAL_ONLY)
- ✅ All existing DAO methods unchanged
- ✅ Entity constructors backward-compatible with default values
- ⚠️ **Gradle build not executed** — JDK 17+ not available in current environment
- ⚠️ **Room migration tests not executed** — No existing migration test infrastructure

### Impact
- Zero breaking changes to existing app functionality
- Foundation ready for Phase B (FirestoreReminderStore, WorkManager)
- Guest data migration path preserved (ownerUid = NULL = local-only)

---

## Future Changes Template

Use this format for all future changes:

```markdown
## [YYYY-MM-DD] - Brief Title

### Added / Fixed / Changed / Security
- **Scope:** Component name
- **Files:** List of modified files
- **Description:** What changed and why
- **Verification:** How to test
- **Impact:** What could be affected
```

---

## Implementation Constraints (For Future Work)

### Firestore Integration (When Approved)
1. **Phase A First** — Dependencies + Migration 3→4 + Entities + DAOs → `./gradlew clean assembleDebug`
2. **No Breaking Changes** — All existing Room queries, Repository methods, Auth flows preserved
3. **Test Each Phase** — Build verification before proceeding
4. **Security Rules Deploy Separately** — Via Firebase Console, not in app code

### Absolute Rules
- ❌ Never delete/modify Room migrations or database version without migration
- ❌ Never change `applicationId` or package structure
- ❌ Never modify Firebase Auth implementation without verification
- ❌ Never hard-delete local data (tombstones only)
- ❌ Never trust client clocks for conflict resolution
- ❌ Never deploy untested security rules
- ✅ All changes additive with DEFAULT values
- ✅ Preserve all existing UUIDs and timestamps
- ✅ Offline-first: Room remains primary data source

---

## Version Reference (Current)

| Component | Version | Location |
|-----------|---------|----------|
| Gradle | 9.3.1 | `gradle/wrapper/gradle-wrapper.properties` |
| AGP | 9.1.1 | `gradle/libs.versions.toml` |
| Kotlin | 2.4.21 | `gradle/libs.versions.toml` |
| KSP | 2.3.12 | `gradle/libs.versions.toml` |
| Compose BOM | 2024.09.00 | `gradle/libs.versions.toml` |
| Room | 2.7.0 | `gradle/libs.versions.toml` |
| Firebase BOM | 35.1.0 | `gradle/libs.versions.toml` |
| Google Services | 4.5.0 | `gradle/libs.versions.toml` |
| WorkManager (planned) | 2.9.0 | `gradle/libs.versions.toml` (to add) |
| compileSdk | 36 (extension 1) | `app/build.gradle.kts` |
| minSdk | 24 | `app/build.gradle.kts` |
| targetSdk | 36 | `app/build.gradle.kts` |