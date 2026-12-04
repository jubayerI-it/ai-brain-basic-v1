# AI BRAIN - Master Context Document

## Project Overview

**App Name:** AI BRAIN
**Platform:** Android (Kotlin + Jetpack Compose + Material 3)
**Target SDK:** 36 (Android 14)
**Min SDK:** 24 (Android 7.0)
**Application ID:** `com.dayease.ai`
**Kotlin Source Package:** `com.example`

## Brand Identity & Design System

### Colors
| Name | Hex | Usage |
|------|-----|-------|
| Dark Forest | `#071A12` | Primary background, app bar |
| Deep Emerald | `#0D5B40` | Primary actions, gradients |
| Tiya Lime Green | `#A8D92F` | Accent, primary buttons, active states |
| Soft Mint | `#E8F5ED` | Secondary backgrounds, cards |
| Background | `#F7FBF8` | Main screen background |
| Main Text | `#172B24` | Primary text color |

### Typography
- **English:** Inter (regular, medium, semi-bold, bold)
- **Bangla:** Hind Siliguri (regular, medium, semi-bold, bold)
- Font files: `app/src/main/res/font/inter.ttf`, `hind_siliguri.ttf`

### Logo
- **Asset:** `app/src/main/res/drawable/ic_aibrain_logo.png`
- **Usage:** Splash screen, auth screens, assistant header, navigation
- **Preserve exactly** — do not redesign

## Existing Features (Verified Working)

### 1. Design System
- Material 3 theme with custom color palette
- Light/Dark/System theme modes
- Comprehensive component library (buttons, cards, text fields, badges, chips)
- RTL-ready layouts

### 2. Home Dashboard
- Today/Upcoming reminder filters (All/Pending/Completed)
- Progress ring for daily completion
- Quick actions: Add Reminder, Voice Assistant, Create Note
- Reminder list with category, priority, repeat indicators
- Swipe actions: Complete, Snooze, Edit, Delete

### 3. Authentication (Firebase Auth - Email/Password)
- **Login Screen:** Email/password, remember me, forgot password, create account
- **Sign Up Screen:** Full name, email, password, confirm, terms acceptance
- **Forgot Password:** Email input, reset email sent confirmation
- **Email Verification:** Resend, check verification, continue as guest, back navigation
- **Splash Screen:** Animated logo, auto-navigation to auth or home
- **Auth State Management:** Reactive `Flow<AuthUser?>` with manual sync trigger

### 4. Reminder Management
- Create/Edit reminders with full form:
  - Title (En/Bn), Description (En/Bn)
  - Category: Personal, Health, Work, Finance, Errands, Shopping
  - Date/Time picker with timezone awareness
  - Repeat: None, Daily, Weekly, Monthly, Custom (every N days/weeks)
  - Priority: Normal, Important, Urgent
  - Notifications toggle
- Local notifications via AlarmManager (exact alarms)
- Snooze (configurable 5/15/30/60 min)
- Completion toggle
- Boot/timezone receivers for alarm persistence

### 5. Calendar Screen
- Month view with reminder indicators
- Day selection → filtered reminders
- Navigation: Previous/Next month, Jump to Today
- Add reminder for specific date

### 6. Voice Assistant
- Speech recognition (Android SpeechRecognizer)
- Languages: Auto-detect, Bangla (bn-BD), English (en-US)
- Live partial results display
- Animated microphone with RMS waveform
- Multi-reminder extraction from transcript
- Confirmation cards before saving
- Sample bilingual prompts
- Clear all transcript with confirmation

### 7. Memory Notes
- Create/Edit notes with title, body, category, pin
- Categories: Personal, Health, Work, Finance, Errands, Shopping
- Search, filter by category, sort (Newest/Oldest/A-Z/Pinned)
- Pinned notes section
- Swipe actions: Pin, Edit, Delete

### 8. Profile & Settings
- Theme mode: Light/Dark/System
- Language: English/Bangla
- Master reminder notifications toggle
- Default reminder notification, priority, snooze duration
- User profile (display name, email) — local + Firebase sync
- Data management: Clear all notes/reminders, Restore demo data
- Auth actions: Sign in/out, Verify email
- Notification permission status with fix actions

### 9. Local Database (Room)
- **Database:** `aibrain_reminders.db` (version 3)
- **Entities:** `ReminderEntity`, `MemoryNoteEntity`
- **DAOs:** `ReminderDao`, `MemoryNoteDao`
- **Migrations:** 1→2, 2→3
- **Offline-first:** All reads/writes go through Room

### 10. Notifications
- Exact alarms with `setExactAndAllowWhileIdle`
- Notification channels
- Actions: Mark Done, Snooze
- Battery optimization warnings
- Exact alarm permission handling

---

## Room Database Architecture

### Current Version: 4

#### Entity: ReminderEntity (`reminders` table)
```kotlin
@Entity(
    tableName = "reminders",
    indices = [
        Index(value = ["ownerUid", "syncState", "deletedAtMillis"]),
        Index(value = ["ownerUid"])
    ]
)
data class ReminderEntity(
    @PrimaryKey val id: String,                    // UUID v4
    val titleEn: String,
    val titleBn: String,
    val descriptionEn: String,
    val descriptionBn: String,
    val category: String,                          // ReminderCategory enum name
    val dateEpochMillis: Long,                     // UTC midnight for date
    val hour24: Int,                               // 0-23
    val minute: Int,                               // 0-59
    val repeatFrequency: String,                   // RepeatFrequency enum name
    val customRepeatRule: String,                  // e.g., "Every 3 days"
    val priority: String,                          // ReminderPriority enum name
    val notificationsEnabled: Boolean,
    val isCompleted: Boolean,
    val snoozedTriggerAtMillis: Long? = null,
    val lastNotifiedTriggerMillis: Long? = null,
    val createdAtMillis: Long,
    val updatedAtMillis: Long,
    // Sync metadata (Phase A)
    val ownerUid: String? = null,                  // Firebase UID (null = guest/local-only)
    val deletedAtMillis: Long? = null,             // Tombstone timestamp (null = active)
    val syncRevision: Long = 0,                    // Local revision counter
    val lastSyncedRevision: Long = 0,              // Last confirmed server revision
    val syncState: String = SyncState.LOCAL_ONLY.name  // LOCAL_ONLY, PENDING, SYNCED, CONFLICT
)
```

#### Entity: MemoryNoteEntity (`memory_notes` table)
```kotlin
@Entity(
    tableName = "memory_notes",
    indices = [
        Index(value = ["ownerUid", "syncState", "deletedAtMillis"]),
        Index(value = ["ownerUid"])
    ]
)
data class MemoryNoteEntity(
    @PrimaryKey val id: String,                    // UUID v4
    val titleEn: String,
    val titleBn: String,
    val bodyEn: String,
    val bodyBn: String,
    val tagEn: String,
    val tagBn: String,
    val timestampEn: String,
    val timestampBn: String,
    val createdAtMillis: Long,
    val category: String = NoteCategory.PERSONAL.name,
    val isPinned: Boolean = false,
    val updatedAtMillis: Long = createdAtMillis,
    // Sync metadata (Phase A)
    val ownerUid: String? = null,
    val deletedAtMillis: Long? = null,
    val syncRevision: Long = 0,
    val lastSyncedRevision: Long = 0,
    val syncState: String = SyncState.LOCAL_ONLY.name
)
```

#### SyncState Enum
```kotlin
enum class SyncState {
    LOCAL_ONLY,  // Local data not yet assigned to cloud account
    PENDING,     // Changes waiting for cloud synchronization
    SYNCED,      // Successfully synchronized
    CONFLICT     // Synchronization conflict requiring resolution
}
```

#### Migrations
| Version | Changes |
|---------|---------|
| 1 → 2 | `ALTER TABLE reminders ADD COLUMN lastNotifiedTriggerMillis INTEGER` |
| 2 → 3 | `ALTER TABLE memory_notes ADD COLUMN category TEXT NOT NULL DEFAULT 'PERSONAL'`<br>`ALTER TABLE memory_notes ADD COLUMN isPinned INTEGER NOT NULL DEFAULT 0`<br>`ALTER TABLE memory_notes ADD COLUMN updatedAtMillis INTEGER NOT NULL DEFAULT 0`<br>`UPDATE memory_notes SET updatedAtMillis = createdAtMillis WHERE updatedAtMillis = 0` |
| 3 → 4 | **Sync Metadata Migration (Phase A — IMPLEMENTED & FIXED)**<br>**Rebuild `reminders` table** to match Room schema exactly (no DEFAULT values, correct index names):<br>`CREATE TABLE reminders_new (...)` with all columns including sync metadata (no DEFAULT on NOT NULL)<br>`INSERT INTO reminders_new SELECT ..., NULL as ownerUid, NULL as deletedAtMillis, 0 as syncRevision, 0 as lastSyncedRevision, 'LOCAL_ONLY' as syncState FROM reminders`<br>`DROP TABLE reminders`<br>`ALTER TABLE reminders_new RENAME TO reminders`<br>`CREATE INDEX index_reminders_ownerUid ON reminders(ownerUid)`<br>`CREATE INDEX index_reminders_ownerUid_syncState_deletedAtMillis ON reminders(ownerUid, syncState, deletedAtMillis)`<br>**Rebuild `memory_notes` table** similarly:<br>`CREATE TABLE memory_notes_new (...)` with all columns<br>`INSERT INTO memory_notes_new SELECT ..., NULL as ownerUid, NULL as deletedAtMillis, 0 as syncRevision, 0 as lastSyncedRevision, 'LOCAL_ONLY' as syncState FROM memory_notes`<br>`DROP TABLE memory_notes`<br>`ALTER TABLE memory_notes_new RENAME TO memory_notes`<br>`CREATE INDEX index_memory_notes_ownerUid ON memory_notes(ownerUid)`<br>`CREATE INDEX index_memory_notes_ownerUid_syncState_deletedAtMillis ON memory_notes(ownerUid, syncState, deletedAtMillis)`<br>**Fixed issues:** Removed DEFAULT from SQL schema (Kotlin defaults are code-only), corrected index names to match Room expectations |

#### DAOs
- **ReminderDao:** observeAllReminders (Flow), getAllRemindersOnce, getReminderById, countReminders, upsertReminder(s), updateCompletion, updateSnooze, updateLastNotifiedTrigger, deleteReminderById, deleteAllReminders
  - **Sync Queries (Phase A):** observePendingUploadReminders, getRemindersByOwnerAndSyncState, getPendingUploadRemindersForOwner, getConflictedRemindersForOwner, getTombstonesReadyForHardDelete, incrementSyncRevision, markPendingSync, markSynced, markConflict, markSyncedWithOwner, softDelete, restoreFromTombstone
- **MemoryNoteDao:** observeAllNotes (Flow), getNoteById, countNotes, upsertNote(s), updateNotePinned, deleteNoteById, deleteAllNotes
  - **Sync Queries (Phase A):** observePendingUploadNotes, getNotesByOwnerAndSyncState, getPendingUploadNotesForOwner, getConflictedNotesForOwner, getTombstonesReadyForHardDelete, incrementSyncRevision, markPendingSync, markSynced, markConflict, markSyncedWithOwner, softDelete, restoreFromTombstone

#### Repository Pattern
- `ReminderLocalStore` interface + `RoomReminderLocalStore` implementation
- `ReminderRepository` — single source of truth for UI, wraps local store + alarm scheduler + settings
- `AiBrainGraph` — singleton factory for Repository and AuthRepository

---

## Firebase Authentication Status

### Configuration
- **Project ID:** `ai-brain-4af37`
- **Project Number:** `587279699539`
- **Package Name:** `com.dayease.ai` (registered in Firebase Console)
- **google-services.json:** Present at `app/google-services.json` (valid)
- **Google Services Plugin:** `4.5.0` (configured in root and app build.gradle.kts)

### Dependencies
```kotlin
// app/build.gradle.kts
implementation(platform(libs.firebase.bom))  // 35.1.0
implementation(libs.firebase.auth)           // Firebase Auth
implementation(libs.firebase.appcheck.recaptcha)
implementation(libs.firebase.appcheck.debug)
```

### Implementation
- **AuthRepository interface** + **FirebaseAuthRepository** implementation
- **Operations:** signInWithEmail, signUpWithEmail, sendPasswordResetEmail, resendVerificationEmail, reloadAndCheckEmailVerified, updateDisplayName, signOut
- **Auth State:** `Flow<AuthUser?>` combining Firebase AuthStateListener + manual sync
- **AuthViewModel** — manages all auth UI flows, validation, error mapping
- **Integration:** HomeViewModel observes auth state for user profile

### Verified Working
- ✅ User registration with email verification email sent
- ✅ Login with email/password
- ✅ Forgot password → reset email sent
- ✅ Email verification check (reload)
- ✅ Sign out
- ✅ Auth state persistence across app restarts

---

## Phase A Implementation Summary (2026-11-29)

### Changes Made
| File | Changes |
|------|---------|
| `ReminderEntity.kt` | Added `SyncState` enum, 5 sync metadata fields with defaults, Room `@Index` annotations |
| `MemoryNoteEntity.kt` | Added 5 sync metadata fields with defaults, Room `@Index` annotations |
| `AiBrainDatabase.kt` | Version 3→4, `MIGRATION_3_4` with ALTER TABLE + CREATE INDEX |
| `ReminderDao.kt` | 16 new sync query methods |
| `MemoryNoteDao.kt` | 16 new sync query methods |

### SyncState Enum
| Value | Description |
|-------|-------------|
| `LOCAL_ONLY` | Guest/local data, no cloud owner assigned |
| `PENDING` | Local changes awaiting cloud upload |
| `SYNCED` | Successfully synchronized with cloud |
| `CONFLICT` | Local/cloud divergence, needs resolution |

### Migration Defaults (Safe for Existing Data)
- `ownerUid = NULL` — No forced Firebase UID assignment
- `deletedAtMillis = NULL` — Active record
- `syncRevision = 0` — Fresh revision counter
- `lastSyncedRevision = 0` — Nothing synced yet
- `syncState = 'LOCAL_ONLY'` — Guest data by default

### Verification Status
- ✅ Migration chain preserved: 1→2→3→4 (no destructive changes)
- ✅ All existing entity fields, DAO methods, Repository logic unchanged
- ✅ UUIDs and timestamps preserved
- ⚠️ Gradle build not verified in this environment (JDK 17+ unavailable)
- ⚠️ No existing Room migration test infrastructure to execute

## Firestore Architecture (Proposed — NOT YET IMPLEMENTED)

### Status: **Design Phase Only — Awaiting Approval**

### Data Structure (User-Scoped Collections)
```
/users/{uid}/reminders/{reminderId}
/users/{uid}/memoryNotes/{noteId}
```

### Document Schema (Mirror Room Entities + Sync Metadata)
```json
{
  "id": "uuid-from-room",
  "ownerUid": "firebase-uid",
  "revision": 42,                           // Server-side monotonic revision
  "deletedAtMillis": 0,                     // 0=active, >0=tombstone
  "titleEn": "...", "titleBn": "...",
  "descriptionEn": "...", "descriptionBn": "...",
  "category": "PERSONAL",
  "dateEpochMillis": 1700000000000,
  "hour24": 9, "minute": 30,
  "repeatFrequency": "NONE",
  "customRepeatRule": "",
  "priority": "NORMAL",
  "notificationsEnabled": true,
  "isCompleted": false,
  "snoozedTriggerAtMillis": null,
  "lastNotifiedTriggerMillis": null,
  "createdAtMillis": 1700000000000,
  "updatedAtMillis": 1700000000000,
  "serverTimestamp": FieldValue.serverTimestamp()
}
```

### Sync Architecture (Offline-First)
| Layer | Responsibility |
|-------|----------------|
| **Room** | Primary data source, instant UI, offline writes |
| **FirestoreReminderStore** | Transactional CRUD, snapshot listeners, revision tracking |
| **ReminderRepository** | Sync orchestration: upload PENDING, download remote, conflict resolution, guest migration |
| **SyncWorker (WorkManager)** | Background periodic sync (15min), connectivity-triggered sync |
| **AuthViewModel** | Triggers guest→user migration on sign-in |

### Sync State Model (Room Additions — Migration 3→4 — IMPLEMENTED)
```sql
-- Both tables get (nullable ownerUid, default LOCAL_ONLY):
ownerUid TEXT,                              -- Firebase UID (NULL = guest/local-only)
deletedAtMillis INTEGER,                    -- Tombstone timestamp (NULL = active)
syncRevision INTEGER NOT NULL DEFAULT 0,    -- Local revision counter
lastSyncedRevision INTEGER NOT NULL DEFAULT 0,  -- Last confirmed server revision
syncState TEXT NOT NULL DEFAULT 'LOCAL_ONLY'    -- LOCAL_ONLY, PENDING, SYNCED, CONFLICT
```

**SyncState Enum Semantics:**
| State | Meaning |
|-------|---------|
| `LOCAL_ONLY` | Record created locally, no cloud account assigned yet (guest data) |
| `PENDING` | Local changes waiting for cloud upload |
| `SYNCED` | Record matches cloud (lastSyncedRevision == syncRevision) |
| `CONFLICT` | Local and cloud versions diverged, requires resolution |

### Conflict Resolution
- **Server-side revision** via Firestore transactions (atomic read-modify-write)
- **Upload:** Transaction compares local `syncRevision` with server; conflict if mismatch
- **Download:** Snapshot listener applies remote changes; marks CONFLICT if local PENDING
- **Merge:** Field-level last-write-wins using `serverTimestamp`; immutable fields (id, createdAtMillis, ownerUid) preserved

### Tombstone Lifecycle
```
ACTIVE → PENDING_DELETE (deletedAtMillis=now, syncState=PENDING)
    → SYNCED_TOMBSTONE (upload succeeded, syncState=SYNCED)
    → HARD_DELETE after 24h grace period AND revision confirmed
```

### Security Rules (Key Points)
- Verified email required (`request.auth.token.email_verified`)
- UID ownership validated (`resource.data.ownerUid == request.auth.uid`)
- Revision must increment by exactly 1 (`newRev == oldRev + 1`)
- OwnerUid immutable on update
- Document ID must match path
- Full field validation (type + required fields)
- Hard delete forbidden (tombstone only)

---

## Important Technical Decisions

| Decision | Rationale |
|----------|-----------|
| **Offline-first (Room primary)** | Instant UI, works without network, preserves existing architecture |
| **User-scoped Firestore collections** | Natural security boundary, simple rules, easy migration |
| **Preserve Room UUIDs as Firestore doc IDs** | No ID mapping, zero data loss, bidirectional sync |
| **Server-side revision (not client version)** | Deterministic conflict resolution, no clock dependency |
| **SyncState enum (SYNCED/PENDING/CONFLICT)** | Clear upload eligibility, prevents infinite loops |
| **Tombstones with 24h retention** | Prevents stale restoration, allows multi-device acknowledgment |
| **WorkManager for background sync** | Battery-friendly, survives app kill, respects constraints |
| **Guest data migration on first auth** | Seamless upgrade, no data loss for anonymous users |
| **Verified email in security rules** | Defense-in-depth, prevents unverified account access |

---

## Strict Rules for Preserving Existing Functionality

### DO NOT MODIFY (Without Explicit Approval)
1. **Room database version, entities, migrations** — Data loss risk
2. **Firebase Auth implementation** — Working, verified
3. **AlarmManager notification scheduling** — Critical for reminders
4. **Application ID (`com.dayease.ai`)** — Firebase registration
5. **Package structure (`com.example`)** — All imports depend on this
6. **Brand colors, logo, typography** — Brand identity
7. **Existing UI screens and navigation** — User-tested features
8. **Bilingual string resources** — English/Bangla support

### ADDITIVE CHANGES ONLY
- New columns with DEFAULT values (migration-safe)
- New DAO methods (existing queries unchanged)
- New Repository methods (existing CRUD preserved)
- New Worker classes (no impact on foreground)
- New Application class (initialization only)

### TESTING REQUIREMENTS BEFORE ANY MERGE
1. Clean build: `./gradlew clean assembleDebug`
2. Unit tests: `./gradlew testDebugUnitTest`
3. Verify existing data persists after migration
4. Verify notifications still fire
5. Verify auth flows work end-to-end
6. Test offline → online sync scenarios

---

## Project File Structure (Key Files)

```
ai-brain/
├── AI_BRAIN_MASTER_CONTEXT.md       # This file
├── AI_BRAIN_PROGRESS.md             # Progress tracking
├── AI_BRAIN_CHANGELOG.md            # Change history
├── build.gradle.kts                  # Root build (plugins, KSP fix)
├── settings.gradle.kts               # Project name: "AI BRAIN"
├── gradle.properties                 # Gradle/JVM config
├── gradle/libs.versions.toml         # Version catalog
├── gradle/wrapper/gradle-wrapper.properties  # Gradle 9.3.1
├── app/
│   ├── build.gradle.kts              # App build (deps, signing, KSP)
│   ├── google-services.json          # Firebase config (valid)
│   ├── src/main/
│   │   ├── AndroidManifest.xml       # Permissions, receivers
│   │   ├── java/com/example/
│   │   │   ├── MainActivity.kt       # Entry point, Firebase init
│   │   │   ├── data/
│   │   │   │   ├── auth/
│   │   │   │   │   ├── AuthRepository.kt
│   │   │   │   │   └── FirebaseAuthRepository.kt
│   │   │   │   ├── local/
│   │   │   │   │   ├── AiBrainDatabase.kt
│   │   │   │   │   ├── ReminderDao.kt
│   │   │   │   │   ├── ReminderEntity.kt
│   │   │   │   │   └── MemoryNoteEntity.kt
│   │   │   │   └── repository/
│   │   │   │       └── ReminderRepository.kt
│   │   │   ├── notifications/        # AlarmManager, receivers
│   │   │   ├── ui/
│   │   │   │   ├── auth/             # Login, SignUp, Forgot, Verify, Splash
│   │   │   │   ├── home/             # Dashboard, ViewModel, sheets
│   │   │   │   ├── screens/          # Assistant, Calendar, Notes, Profile
│   │   │   │   ├── assistant/        # Voice recognizer, draft extractor
│   │   │   │   ├── components/       # Design system components
│   │   │   │   ├── theme/            # Colors, Type, Shape, Theme
│   │   │   │   ├── i18n/             # Strings, languages
│   │   │   │   └── navigation/       # App root, nav rail/bar
│   │   │   └── model/                # Data models, enums
│   │   ├── res/                      # Drawables, fonts, values, xml
│   │   └── proguard-rules.pro
│   └── proguard-rules.pro
└── output/AI_BRAIN_debug.apk         # Pre-built debug APK
```