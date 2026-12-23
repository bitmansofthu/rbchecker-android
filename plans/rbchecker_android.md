# OneLibrary Reader — Implementation Plan

**Target stack:** Kotlin · Jetpack Compose (Material 3) · MVVM with ViewModel + `StateFlow` · Room · Media3 · SQLCipher for Android
**Reference (format/schema only):** [`dylanljones/pyrekordbox`](https://github.com/dylanljones/pyrekordbox) (MIT, actively maintained) — authoritative for OneLibrary schema, database key, and ANLZ parsing. Pin a specific commit SHA in the project-local skill and cite the exact files/lines used. **Do not depend on or port from `enginetoo`.** The Android implementation is native Kotlin (Room/SQLCipher/Compose); pyrekordbox is the spec/reference, not a runtime dependency.
- Key facts: `pyrekordbox/onelibrary/database.py` (key, SQLCipher access), `pyrekordbox/onelibrary/models.py` (schema), `docs/source/formats/onelibrary.md`, `pyrekordbox/anlz` + `docs/source/formats/anlz.md`.
**Format facts:** OneLibrary (`exportLibrary.db`, SQLCipher-encrypted with a fixed shared key for all drives) · track paths, artwork (`image.path`), and `analysisDataFilePath` come from the OneLibrary DB, relative to the drive root · ANLZ files are `ANLZ0000.DAT` / `.EXT` / `.2EX` in the same folder.

---

## 1. Scope

### In scope (MVP)

- Read a Rekordbox OneLibrary USB drive through SAF.
- Import the OneLibrary database into Room (single transaction).
- Browse **Tracks**, **Playlists**, **History**, **Favorites**.
- Tracks: search across all tracks with a clear button, alphabetical order.
- Playlists and History: index (tab) → **detail screen** with back header, navigation transition, and an in-place filter bar with a clear button.
- Favorites: local Room list, swipe-to-delete with undo, bulk clear from the overflow menu, survives drive swaps.
- **Track detail screen** with metadata, artwork, Media3 playback, half waveform fitted to screen, tap-to-seek, hot cue markers, plain `Slider` fallback when ANLZ is missing.
- Offline use of the last imported library while the USB is disconnected, with a clear stale-data warning.
- **Localization-ready UI:** all user-facing text in Android string resources, locale-aware number/date formatting, RTL support, and per-app language selection (English default; more locales added by translation files only). See §7.11.

### Out of scope

- Any write to the USB drive (hard invariant, see §2).
- Favorites drag-reorder (Phase 2, seam only in Phase 1).
- Rekordbox `export.pdb` (Device Library) support — OneLibrary only.
- Export, conversion, cue editing, waveform zoom, EQ, crossfader.
- Network access. Fully offline; no telemetry.

### Phase 2 (documented here, not built)

- Favorites drag-reorder. Seam: `// Phase 2: drag reorder` marker on the Favorites screen and a `position` column already maintained.
- Library: `sh.calvin.reorderable:reorderable` 2.x (pure Compose, handle-only drag). Fallback: custom `detectDragGesturesAfterLongPress`. Do not add the dependency in Phase 1.

---

## 2. Hard invariants

A single violation is a release blocker.

1. **Never write to the USB drive.** No file creation, no sidecar creation, no renames; SAF permission is requested read-only. The only source access is opening document URIs for reading / copying to app-private storage.
2. **Never write through the USB database URI.** The USB DB is never opened read-write or in place by SQLite/SQLCipher. Only the app-private temp copy is opened; it may be opened read-write solely to checkpoint a copied WAL, otherwise read-only with `PRAGMA query_only=ON`. App-private storage is writable — the drive is not.
3. **No `MANAGE_EXTERNAL_STORAGE`.** All file access goes through SAF (`ACTION_OPEN_DOCUMENT_TREE` + persisted read permission).
4. **App-private storage only for the temp copy, caches and Room DB.** All derived data lives in app storage and is disposable: caches are cleared on disconnect, `volumeId` change, and successful import.
5. **Room is the source of truth** after import. The OneLibrary DB is never the live query source for the UI.

---

## 3. Stack and dependencies

Pin all versions in `gradle/libs.versions.toml`.

| Concern | Choice | Notes |
|---|---|---|
| Language | Kotlin 2.1+ | Compose compiler Gradle plugin |
| Build | AGP 8.7+ (pin a version compatible with Android Studio 2026.2 / JDK 25), KSP, Gradle wrapper committed | `minSdk 26`, `compileSdk 35/36`, `targetSdk 35/36` |
| UI | Jetpack Compose + Material 3 | Compose BOM latest stable |
| DI | Hilt | First-party |
| Navigation | Navigation Compose 2.8+, `@Serializable` routes | Type-safe routes |
| App database | Room 2.7+ (KSP) | Library mirror + favorites |
| OneLibrary DB | `net.zetetic:sqlcipher-android` 4.x | SQLCipher 4 (4096-byte pages, PBKDF2-HMAC-SHA512 256k, AES-256-CBC, HMAC-SHA512) with the fixed OneLibrary key documented in `pyrekordbox/onelibrary/database.py` (`BLOB` → `deobfuscate`). Open the app-private copy only (`SQLiteDatabase`, `query_only`). Third-party, kept deliberately for tested SQLCipher interop |
| Playback | Media3 ExoPlayer 1.5+ | First-party AndroidX |
| Embedded artwork fallback | Media3 `MetadataRetriever` + `kotlinx-coroutines-guava` | Used only when the OneLibrary artwork file is missing |
| Image loading | None | Artwork only on the detail screen; `BitmapFactory` off-main-thread is enough. Do **not** add Coil/Glide |
| Localization | Android string/plural resources + `localeConfig` | `values/strings.xml`, `<plurals>`, `stringResource`, `supportsRtl`; no third-party i18n library |
| Drag-reorder (Phase 2) | `sh.calvin.reorderable:reorderable` 2.x | Not added in Phase 1 |

---

## 4. Skills to install (before Phase 0)

Install into both `.github/skills/` (Copilot / Gemini) and `.claude/skills/` (Claude Code) so the agent loads them automatically.

| Skill | Repository | Why |
|---|---|---|
| `android-architecture`, `android-viewmodel`, `android-data-layer`, `compose-ui`, `compose-navigation`, `android-accessibility` | `new-silvermoon/awesome-android-agent-skills` | Best overall match for MVVM + Compose + Room; `StateFlow` UI state, repository pattern, stateless composables, type-safe navigation, accessibility |
| `kotlin-android` (UDF layered architecture) | `ericrisco/rsc-harness` → `skills/kotlin-android/SKILL.md` | ViewModel/StateFlow, Hilt, Room, coroutines, type-safe Navigation, Gradle/AGP |
| `android-developer` | `zeroes-ones/Skills` → `skills/05-development/android-developer/SKILL.md` | Lifecycle playbook; Room migrations, MVVM/MVI |
| `compose-performance-skills` | `skydoves/compose-performance-skills` | `LazyColumn` performance, stable keys, skipping |

### Project-local skill (required)

Create `.github/skills/onelibrary/SKILL.md` capturing the domain facts so the agent never re-derives them:

- Reference: pinned `pyrekordbox` commit (repo URL + SHA), with links to the exact files used. No other parser is a dependency or source of truth.
- OneLibrary DB key: fixed shared key for all drives, stored obfuscated as `BLOB` in `pyrekordbox/onelibrary/database.py`; `utils.deobfuscate` (base85 + repeating-key XOR + zlib) yields the passphrase. SQLCipher 4 parameters and the fact that there is no per-drive key derivation. Any change to key/params is detected by `PRAGMA` / open failure and surfaced as a typed “unsupported library” error.
- OneLibrary tables in use, per `pyrekordbox/onelibrary/models.py` and `docs/source/formats/onelibrary.md`: `content`, `artist`, `album`, `genre`, `key`, `label`, `color`, `image`, `playlist`, `playlist_content`, `history`, `history_content`, `cue`, `hotCueBankList`, `hotCueBankList_cue`, `property` (dbVersion / deviceName). Column names and units: `bpmx100`, `length` in **ms**, `inUsec`/`outUsec`, `masterContentId`, `analysisDataFilePath`, `titleForSearch`, `nameForSearch`, `attribute` (`PlaylistType`: 0 playlist, 1 folder, 4 smart playlist). `playlist_content`/`history_content` PK is `(parent_id, content_id)` — verify duplicate handling; `cue_id`, `hotCueBankList` are separate tables.
- DB path: `/PIONEER/rekordbox/exportLibrary.db` (documented by pyrekordbox; resolve via SAF case-insensitively). Do not hardcode artwork/ANLZ folder patterns: resolve `image.path` and `content.analysisDataFilePath` as stored in the DB relative to the drive root, with normalized leading slash and case-insensitive SAF lookup. ANLZ siblings are derived from the analysis file path (`.DAT` ↔ `.EXT` ↔ `.2EX`); ANLZ filename may be `ANLZ0001.*` etc.
- ANLZ: follow `docs/source/formats/anlz.md` and `pyrekordbox/anlz`. File header `PMAI`; tags have 4-char id + `len_header` + `len_tag`; parse by walking tags, skipping unknown ones safely. Waveform tags: PWV6 and PWV7 in `.2EX`; PWV5/PWV3/PWV4 in `.EXT`; PWV2/PWAV in `.DAT`. Entry width and count come from the tag header (`len_entry_bytes`, `len_entries`) — never assume 1200 columns. .2EX is the primary waveform source; support PWV6 **and** PWV7; fall back to `.EXT` PWV5 if present. Bus mode maps three bytes/entry (low/mid/high amplitude bands) to bar height; verify byte order against pyrekordbox model docs.
- Cues: `cue.kind` values and semantics per pyrekordbox `Cue` model (`0` cue, `3` load, `4` loop; treat unknown as non-rendered); hot cues come from `hotCueBankList_cue` → `cue` (banks/lists with `sequenceNo`); `colorTableIndex` stored verbatim, map to display colours via a local palette table documented in the skill (index 0 = unassigned; unknown index = neutral colour). Never infer colours from arbitrary DB values.
- `PlaylistType` / `History.attribute`: 0 = playlist, 1 = folder, 4 = smart playlist. Smart playlists have no `playlist_content` rows and are not evaluated in Phase 1.
- The hard invariants from §2.

---

## 5. Architecture

Single-module app. Package-level layering; no Gradle module split.

```text
app/
  data/
    usb/          UsbVolumeResolver, LibrarySyncManager, LibraryStateStore
    onelibrary/   OneLibraryReader (SQLCipher), OneLibraryMapper, OneLibrarySchema
    anlz/         AnlzLocator, AnlzParser, WaveformParser (PWV6/PWV7, PWV5 fallback)
    db/           AppDatabase, entities, DAOs, converters
    repository/   LibraryRepository, FavoritesRepository, PlaybackRepository
    cache/        ArtworkCache, AnlzCache  (LRU, app cache dir)
  domain/model/   Track, Playlist, HistorySession, Cue, Favorite, LibraryState, SyncState
  playback/       PlayerController (Media3)
  ui/
    theme/        Color, Type, Theme
    navigation/   Routes, AppNavHost
    components/   SearchBar, TrackRow, DetailHeader, CachedBanner, WaveformCanvas, SeekSlider, EmptyState
    main/         MainViewModel, MainScreen
    tracks/       TracksViewModel, TracksScreen
    playlists/    PlaylistsViewModel, PlaylistsScreen, PlaylistDetailViewModel, PlaylistDetailScreen
    history/      HistoryViewModel, HistoryScreen, HistoryDetailViewModel, HistoryDetailScreen
    favorites/    FavoritesViewModel, FavoritesScreen
    trackdetail/  TrackDetailViewModel, TrackDetailScreen
```

### Data flow

```text
USB (SAF)
  └─ LibrarySyncManager
        ├─ temp copy → SQLCipher read-only → OneLibraryReader → OneLibraryMapper
        │                                        └─ Room import (single transaction)
        └─ delete temp dir on success and on failure
  LibraryStateStore (Connected / Stale / Empty)  ◄── SAF probe + media broadcasts
        │
  Repository Flows ──► ViewModel (StateFlow<UiState>) ──► Compose
        │
  On-demand (detail screen only):
    Room path + persisted SAF tree URI ──► SAF child
        ├─ artwork file   ──► ArtworkCache (LRU, byte-capped)
        └─ ANLZ .2EX/.EXT ──► AnlzCache  (LRU, byte-capped) ──► WaveformParser
```

### Key decisions

- **No persistent cache of `exportLibrary.db`.** SQLCipher needs a real file path, so the DB is copied to a short-lived temp directory for the duration of the import and deleted afterwards, on both success and failure. Check free space first; the copy is streamed.
- **Room is the only durable library state.** After import, `LibraryMetaEntity` is the only record that a library was ever imported; `syncedAt` drives the stale banner.
- **Import is clear-and-insert in one transaction.** See §6.2.
- **Favorites are app-local and never touched by the import.** They live in their own table with a key and display snapshot. See §6.5.
- **Media files stay on the USB.** Audio, artwork, ANLZ are resolved via SAF child document URIs. On-demand caches hold only small derived data while the drive is connected and are cleared on disconnect, `volumeId` change, and successful import. When the drive is not connected, artwork and waveform are not displayed.
- **Stable favorite key (always a non-empty string, SHA-256 hex with a source prefix):**
  - `mc:<masterContentId>` when `masterContentId` is present (pyrekordbox `content.masterContentId`);
  - else `f:<sha256(normalize(fileName) + "\u0000" + fileSize)>` when fileName and fileSize are present;
  - else `t:<sha256(normalize(title) + "\u0000" + normalize(artist))>` (last resort; collisions possible).
  Normalization is NFC, trimmed, `Locale.ROOT` lowercase. Never use `Kotlin.hashCode()`; hash each alternative explicitly, not with a chained Elvis expression. The same function runs for `FavoriteEntity.stableKey`, `TrackEntity.stableKey`, and the Track detail route.
- **Detail screens are proper destinations.** Playlist detail, History detail, and Track detail are NavHost destinations (not inline tab content) so they have their own back stack and transitions. See §7.1.
- **No user-facing strings in code.** Composables read `stringResource(...)`; ViewModels expose typed state/errors with `@StringRes` ids and format args, never resolved text. See §7.11.

---

## 6. Data layer

### 6.1 Sync pipeline

1. User picks the USB root with `ACTION_OPEN_DOCUMENT_TREE` requesting only read permission; persist it with `takePersistableUriPermission` using only the read flag. `volumeId` = persisted tree document id (stable across replug for the same volume); `volumeName` = root document display name (fallback to last path segment).
2. Resolve the DB child URI `/PIONEER/rekordbox/exportLibrary.db` via case-insensitive SAF child lookup (FAT32/exFAT casing differs from DB). Missing DB → typed `LibraryNotFound` error.
3. **Preflight:** query the DB document size; check `cacheDir` usable space > size + headroom; fail with typed `InsufficientStorage` before copying. Copy the DB into a fresh `cacheDir/import-tmp/` directory (delete any stale temp dir first). If the source has a non-empty `-wal` sibling, copy `-wal` too (never copy `-shm`; SQLite rebuilds it). Record progress (bytes copied / total) as `SyncState.Copying`.
4. **Open temp copy with SQLCipher** using the fixed OneLibrary key from pyrekordbox. If a WAL was copied, open the temp copy read-write briefly to `PRAGMA wal_checkpoint(TRUNCATE)`, close, then reopen read-only with `PRAGMA query_only=ON`; never open anything through the USB URI. Run `PRAGMA quick_check` (not full `integrity_check` unless that fails) and a `SELECT COUNT(*) FROM content` sanity check. `property.dbVersion` is read and stored.
5. Import to Room in a single transaction (§6.2), chunked per entity (see §6.2) and emitting progress (`SyncState.Importing`) as `done/total` rows.
6. Delete `cacheDir/import-tmp/`, clear on-demand caches, update `LibraryMetaEntity` (volumeId, volumeName, syncedAt, dbVersion, trackCount) — the meta update is part of the import transaction, so step 6's deletion is cleanup only and cannot fail the import.
7. On any failure before commit: delete the temp dir, leave Room and favorites untouched, set `SyncState.Failed(typedError)`, show localized error toast. The previous library stays browsable.

**Connectivity probe (cheap, not opening the DB).** `LibraryStateStore` probes by `DocumentsContract` metadata query / `openFileDescriptor`+close on the persisted tree (and DB child if resolvable); no DB copy, no SQLCipher open. Run it on app start, on `ON_RESUME`, after permission changes, and when a dynamically registered receiver sees `ACTION_MEDIA_MOUNTED` / `ACTION_MEDIA_UNMOUNTED` (broadcasts are only a trigger; unreliable on some devices). A full DB read happens only for Rescan/first import and reports its own progress; unplug during sync fails the import and keeps the old library.

### 6.2 Room import — clear-and-insert, transactional

```kotlin
database.withTransaction {
    libraryDao.clearAll()          // tracks, playlists, crossrefs, history, crossrefs, cues, hot cue bank links, artwork, meta
    libraryDao.insertTracks(...)   // chunked, same transaction
    libraryDao.insertPlaylists(...)
    libraryDao.insertHistory(...)
    libraryDao.insertCues(...)
    libraryDao.insertHotCueLinks(...)
    libraryDao.insertArtwork(...)
    libraryMetaDao.upsert(meta)    // includes syncedAt/trackCount/dbVersion
}
```

Why a single transaction:

- **Atomic.** Failure mid-import rolls back and the user keeps the previous library, still browsable. Delete-then-insert would leave a half-empty list.
- **Invisible mid-state.** `Flow` observers see old data → new data with no gap.
- **Idempotent.** Same drive reconnected → same end state. Different drive → library reflects exactly that drive.

The importer never touches `favorites` (§6.5).

**Chunking and progress.** Chunk size is per entity and derived from column count so each `INSERT` stays well under SQLite's bind-variable limit (e.g. 100–200 rows for `TrackEntity`, 500 for narrow crossrefs); assert the limit in a DAO test. Progress counts source rows/mapped rows per stage (tracks, playlists, history, cues, artwork) and is emitted to `LibraryStateStore` as `SyncState.Importing(done, total)`; it does not write to Room's transaction from another connection. On commit, Room invalidation delivers old → new to every `Flow` in one step. Cache clearing happens after a successful commit: on-demand caches are cleared on every successful import, on `volumeId` change, and on disconnect.

### 6.3 Room schema

| Entity | Source | Notes |
|---|---|---|
| `TrackEntity` | `content` + `artist` + `album` + `key` | `stableKey` (see §5); `bpmx100 / 100.0`; `length` in ms; `titleForSearch` plus normalized `titleForMatch`/`artistForMatch` (see §7.11); store `masterContentId`, `fileName`/`filePath`, `fileSize`, `imageId`, `imagePath`, `analysisDataFilePath` |
| `PlaylistEntity` | `playlist` | `sequenceNo`, `playlist_id_parent`, `attribute` (0 playlist / 1 folder / 4 smart playlist) |
| `PlaylistTrackCrossRef` | `playlist_content` | PK `(playlist_id, content_id)` per pyrekordbox schema; import keeps source `sequenceNo`; verify whether duplicate content rows can exist and if so add `sequenceNo` to PK |
| `HistoryEntity` | `history` | `sequenceNo`, `history_id_parent`, `attribute` |
| `HistoryTrackCrossRef` | `history_content` | PK `(history_id, content_id)` as per pyrekordbox; ordered by `sequenceNo` |
| `CueEntity` | `cue` | PK `cue_id`; `contentId`, `kind`, `inUsec`, `outUsec`, `colorTableIndex`, `cueComment`, `isActiveLoop`, `beatLoopNumerator/Denominator`, `in150FramePerSec` |
| `HotCueBankLinkEntity` | `hotCueBankList_cue` (+ `hotCueBankList`) | `hotCueBankListId`, `cueId`, `sequenceNo`; joins cues to hot cue banks A–H |
| `ArtworkEntity` | `image` | `image_id`, `path` |
| `LibraryMetaEntity` | app-only | singleton row: `volumeId`, `volumeName`, `syncedAt`, `trackCount`, `dbVersion` |
| `FavoriteEntity` | app-only | separate table: `stableKey` PK, `position`, `addedAt`, snapshot columns for the row: `titleSnapshot`, `artistSnapshot`, `bpmSnapshot`, `keySnapshot`, `ratingSnapshot` |

Indexes: `TrackEntity(stableKey)` unique, `TrackEntity(titleForSearch COLLATE NOCASE)`, `TrackEntity(titleForMatch)`, `PlaylistTrackCrossRef(playlist_id, sequenceNo)`, `HistoryTrackCrossRef(history_id, sequenceNo)`, `CueEntity(contentId)`, `HotCueBankLinkEntity(hotCueBankListId, sequenceNo)`, `FavoriteEntity(position)`.

**Search.** Match against normalized `titleForMatch`/`artistForMatch` with escaped `LIKE '%' || escape(:q) || '%' ESCAPE '\'` (escape `%`, `_`, `\` in the ViewModel/DAO) and `ORDER BY titleForSearch COLLATE NOCASE`. SQLite `LIKE`/`NOCASE` only fold ASCII; the normalization columns (NFC, diacritic strip, `Locale.ROOT` lowercase) cover most non-ASCII matching, and locale collation remains a documented limitation (§7.11). Add FTS later if a library routinely exceeds ~20k tracks; the repository interface stays unchanged.

**Cue kinds and hot cues.** Follow `pyrekordbox/onelibrary/models.py`: `cue.kind` documents memory cue / load / loop (0, 3, 4; unknown kinds are imported but not drawn); hot cues are the entries linked from `hotCueBankList_cue` to a cue, ordered by `sequenceNo`. `colorTableIndex` is stored verbatim; map to display colours with a local palette table (0/unknown = neutral). Cue letters A–H follow the hot cue bank sequence.

### 6.4 What gets cleared, what survives

| Table | On connect | Why |
|---|---|---|
| Library tables (`TrackEntity`, playlists, crossrefs, history, cues, artwork, `LibraryMetaEntity`) | **Cleared** in the import transaction | Belongs to the connected drive |
| `FavoriteEntity` | **Kept** — never touched by import | App-local user data; survives drive swaps |
| `ArtworkCache`, `AnlzCache` | **Cleared on disconnect, `volumeId` change, and every successful import** | Never show stale derived data; artwork/waveform are not shown when the drive is absent |

### 6.5 Favorites

```kotlin
@Entity(tableName = "favorites")
data class FavoriteEntity(
    @PrimaryKey val stableKey: String,   // §5 key, same as TrackEntity.stableKey
    val position: Long,                  // 0..n-1, dense; compacted on delete
    val addedAt: Long,
    // Snapshot so the Favorites row renders without the USB or a matching library row
    val titleSnapshot: String,
    val artistSnapshot: String?,
    val bpmSnapshot: Double?,
    val keySnapshot: String?,
    val ratingSnapshot: Int?
)
```

- **Separate app-local table** (`favorites`), never joined/cleared by the library importer. Rows are rendered entirely from the snapshot columns plus `TrackRow` star hidden; this is why the list works while disconnected or with a different drive.
- Insert appends with `position = max(position) + 1`; if a track with the same `stableKey` is already favorited, toggle is a no-op (the star reflects existing state).
- Delete-and-compact is one transaction (delete + rewrite positions from the deleted index onwards) so the undo path is deterministic. Undo re-inserts the saved row at its saved position and re-compacts.
- Bulk clear is one `DELETE FROM favorites` in a transaction (no undo — confirmation dialog guards it). It also invalidates any Snackbar undo token still pending, so a stale “Undo” cannot resurrect a row after a clear.
- Resolution: `exists = trackDao.existsByStableKey(stableKey)`. Resolved rows open `TrackRoute(stableKey)` on tap. Unresolved rows show the snapshot row + a muted “not in current library” caption, are **not clickable** (no detail destination), non-playable, and still swipe-deletable. Resolution is a `Flow` so the caption/tap state updates reactively when a drive with that track is re-imported or a different drive is connected.

### 6.6 On-demand caches (detail page only)

- `ArtworkCache`: resolves `image.path` (case-insensitive SAF lookup from the persisted tree) → JPEG, downsamples with `inSampleSize` on `Dispatchers.IO`, stores the small JPEG under `cacheDir/onDemand/artwork/<volumeId>/<stableKey>` (decoded bitmaps only in an in-memory LRU, never as files). If `image.path` is missing/unresolvable the UI shows the placeholder; embedded-artwork fallback (§7.9) is only attempted while the audio file is reachable on the connected drive.
- `AnlzCache`: resolves `content.analysisDataFilePath` via SAF and copies the available siblings (`.2EX`, `.EXT`, `.DAT`) into `cacheDir/onDemand/anlz/<volumeId>/<stableKey>/`. Waveform source order: `.2EX` (PWV6 **or** PWV7), then `.EXT` (PWV5), then `.DAT` (PWV2/PWAV preview only, used if nothing better exists). Each file is parsed by walking `PMAI` tags; entry width/count come from the tag header, never a fixed 1200 columns.
- Both LRU with per-cache byte caps (64 MB each) plus a shared running total; evict least-recently-used entries when over cap. Clear on `onTrimMemory` pressure only in memory; disk entries are cleared on disconnect, `volumeId` change, and successful import.
- Populated on demand when Track detail opens **only while the drive is connected and the file exists**. In `Stale` state nothing is read from the drive and none of these cached derivatives are shown (artwork placeholder, disabled seek `Slider`); the caches are purged on disconnect. Returning from Stale after reconnecting re-populates on demand.

### 6.7 Room migrations

Library tables can always be rebuilt by rescanning the drive, but `favorites` is user data in the same Room database. Therefore:

- **Never** use `fallbackToDestructiveMigration()` / `fallbackToDestructiveMigrationOnDowngrade()`. Every schema version bump ships an explicit `Migration` (or Room auto-migration with a test) covering all tables.
- A migration test asserts favorites rows (including `position` and snapshots) survive an upgrade; library rows may be cleared on a schema-incompatible upgrade only if surfaced to the user as “rescan required” while favorites remain intact.
- `favorites` schema changes are additive where possible; renaming/dropping snapshot columns requires a data-preserving migration.

---

## 7. UI specification

### 7.1 Navigation

Single `MainActivity`, one `NavHost`, edge-to-edge (`enableEdgeToEdge()`). With targetSdk 35 edge-to-edge is enforced, so the `Scaffold`/`TopAppBar`/tab row/`SearchBar`/lists and detail screens must consume `WindowInsets` (status bar, navigation bar, IME for the search field) explicitly — no content under system bars; verify with gesture and 3-button navigation.

```kotlin
@Serializable data object MainRoute
@Serializable data class PlaylistRoute(val playlistId: Long)
@Serializable data class HistoryRoute(val historyId: Long)
@Serializable data class TrackRoute(val stableKey: String)
```

**Screen map:**

| Screen | Where it lives | Route |
|---|---|---|
| Tracks tab (all tracks) | Inline tab content in `MainScreen` | — |
| **Playlists index** (list of all playlists) | Inline tab content in `MainScreen` | — |
| **Playlist detail** (tracks in a playlist) | **New screen** | `PlaylistRoute(playlistId)` |
| **History index** (list of sessions) | Inline tab content in `MainScreen` | — |
| **History detail** (tracks in a session) | **New screen** | `HistoryRoute(historyId)` |
| **Track detail** (metadata, artwork, waveform, playback) | **New screen** | `TrackRoute(stableKey)` |
| Favorites tab | Inline tab content in `MainScreen` | — |

- `MainRoute` hosts the four tabs as **in-screen state** (not destinations), so switching tabs does not grow the back stack. Persist selected tab via `SavedStateHandle`.
- Playlist detail, History detail, and Track detail are top-level destinations. Their header is a `TopAppBar` with `navigationIcon = ArrowBack` — the back button on the left of the detail header.
- Transitions: `slideInHorizontally { it / 3 } + fadeIn()` on enter, `slideOutHorizontally { it / 3 } + fadeOut()` on exit.

### 7.2 Main screen

```text
TopAppBar("OneLibrary")                              [⋮]
LinearProgressIndicator (only while SyncState is Copying/Importing)  // directly below the header
CachedBanner (only in Stale state)
PrimaryTabRow: [Tracks] [Playlists] [History] [Favorites]   // icon + text
Content for selected tab
```

**Sync progress (below the header):**

- A thin Material 3 `LinearProgressIndicator` sits directly below the `TopAppBar`, above the banner/tabs, while `SyncState` is `Copying` or `Importing`. It is **determinate** (`progress = done / total`) during import and copy once sizes/counts are known; indeterminate during the initial probe/connection validation. It is not a modal overlay: the previously imported library remains browsable and tappable during the sync; only actions that start a second sync are disabled.
- Add a short localized status line/`contentDescription` (e.g. “Importing library… 42%”) for accessibility. The existing tab content does not shrink or jump when the bar appears/disappears (reserve the 4 dp bar height).
- On success: bar disappears and a `Toast` shows a localized success message with the track count (e.g. “Library imported — 1,234 tracks”). On failure: bar disappears, a localized `Toast` shows the typed error message; library and favorites are unchanged. Toast copy is a resource string with the count argument (plurals for tracks).
- `Clear favorites` in the overflow is disabled when there are no favorites; enabled in both `Connected` and `Stale` otherwise.

**Overflow menu (main TopAppBar):**

- **Rescan USB** — disabled when no drive is connected.
- **Clear favorites** — always enabled (works in `Stale` too). Opens a confirmation `AlertDialog`: title “Clear all favorites?”, text “This removes every favorited track from the app. The USB drive is not affected.”, confirm “Clear”, dismiss “Cancel”, delete icon. No undo after confirm.
- Menus are in the overflow, not top-level actions — rare and/or destructive.

**`CachedBanner`** — persistent, non-dismissable, shown in `Stale` state:

> Showing cached library — pendrive "NAME" is not connected. Last synced *<relative time>*.

Driven by `LibraryState.Stale`, name and timestamp from `LibraryMetaEntity`.

### 7.3 Shared `SearchBar` component

Both search surfaces (Tracks tab and detail-screen filter bars) use one shared composable in `ui/components/SearchBar.kt`:

```kotlin
@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    placeholder: String,
    modifier: Modifier = Modifier
)
```

- Use Material 3 **`OutlinedTextField`** (not the expandable M3 `SearchBar` surface — this is an inline always-visible field). First-party only.
- **Leading** icon: `Icons.Default.Search`.
- **Trailing** icon: `Icons.Default.Close` (`AutoMirrored` N/A, close is symmetric), visible **only when `query.isNotEmpty()`**, with a localized content description (e.g. “Clear search”), tapping clears the query and calls `onQueryChange("")`. This is the required clear button.
- Keyboard: `imeAction = ImeAction.Search`, `singleLine = true`; submit hides the keyboard (no extra behaviour).
- **Debounce lives in the ViewModel** (a raw `MutableStateFlow<String>` feeding a debounced query), not in the composable. The composable just emits every change.
- **Clearing is immediate:** the ViewModel's query pipeline must clearly bypass the 200 ms debounce when the new query is empty (e.g. `raw.flatMapLatest { if (it.isEmpty()) flowOf("") else flowOf(it).debounce(200) }`), in both the DB search and the in-memory detail filters.

### 7.4 `TrackRow` (shared everywhere)

```kotlin
@Composable
fun TrackRow(
    track: TrackUiModel,
    isFavorite: Boolean,
    onToggleFavorite: (() -> Unit)?,   // null ⇒ hide the star
    onClick: (() -> Unit)? = null,
    // Phase 2: dragHandle slot
)
```

Layout:

```text
Row {
  Column(weight 1f) {
    Text(title, maxLines = 1, ellipsis)
    Text(artist, bodySmall, maxLines = 1, ellipsis)
    Row { Text("${bpm} BPM"), Text(key), Spacer, optional rating }
  }
  if (onToggleFavorite != null) IconButton(star)  // filled = favorite, outlined = not
}
```

- **Browsers (Tracks tab, Playlist detail, History detail):** star visible, tap toggles favorite.
- **Favorites tab:** `onToggleFavorite = null` — **no star**. Rows are tappable to track detail.

### 7.5 Tracks tab

- `SearchBar(query, onQueryChange, placeholder = "Search tracks")` at the top, **with clear button per §7.3**.
- Debounced 200 ms, searches title and artist across all tracks.
- `LazyColumn` ordered by `titleForSearch COLLATE NOCASE`, keyed by `stableKey`.
- Empty states: “No tracks in this library”, “No tracks match ‘query’”.
- Star visible; tap toggles favorite; state updates reactively across all tabs.
- Row tap → `TrackRoute(stableKey)`.

### 7.6 Playlists tab

**Index (inline tab content):**

- List rows: playlist name + subtitle “N tracks” (count from `playlist_content`).
- Tap → `PlaylistRoute(id)` with the slide/fade transition.

**Detail (new screen, `PlaylistRoute`):**

```text
TopAppBar("Playlist name")                 [← back]
SearchBar("Filter this playlist")          [x]
LazyColumn of TrackRow (filtered, sequenceNo order)
```

- Back header with playlist name.
- **`SearchBar` filter bar** directly under the header, same component as §7.3 — search icon on the left, clear `x` on the right visible only when non-empty.
- **In-memory filter in the ViewModel**, not a DB query. `combine(playlistTracksFlow, filterQueryFlow) { ... }`; instant at playlist scale. Debounce 200 ms for non-empty input; clearing via the SearchBar `×` is immediate.
- Matches normalized title/artist (same fields as the Tracks search), case-insensitive `contains`.
- Filter state is **local to the detail screen's ViewModel (scoped to the `PlaylistRoute` back-stack entry)**. It **survives navigating forward to Track detail and back**; it is not hoisted to `MainViewModel`. It resets when the user clears it with the SearchBar `×`/“Clear filter” button, or when the detail destination is popped off the back stack (ViewModel cleared). No other navigation resets it.
- Empty state: “No tracks match ‘query’” with a small “Clear filter” text button calling `onQueryChange("")`.
- `TrackRow` list in `sequenceNo` order; star visible (browsers only).
- Row tap → `TrackRoute(stableKey)`.

**Folder / smart-playlist handling (decision, resolved in P4-1):** pyrekordbox's `Playlist.attribute` is a `PlaylistType`: `0` playlist, `1` folder, `4` smart playlist. For MVP the index **flattens folders**: every non-folder playlist is listed in tree order, with its full folder path as a muted prefix/subtitle when it has ancestors (e.g. “Crates / Warmup”), so names stay unambiguous. Empty playlists are still listed with “0 tracks” (opened detail shows the empty state). Smart playlists (`attribute == 4`) have no `playlist_content` rows in OneLibrary and are not evaluated in MVP; tapping one shows a localized `AlertDialog` (“Smart playlists aren’t supported yet”) and does not navigate. `history.attribute` uses the same values and is handled identically (§7.7).

### 7.7 History tab

Same UX as Playlists (§7.6), including the filter bar:

**Index (inline tab content):** list rows with name and track count.

**Detail (new screen, `HistoryRoute`):**

- `TopAppBar(history session name)` + back button
- `SearchBar("Filter this session")` with clear button
- `LazyColumn` of `TrackRow` filtered in-memory by the same fields, ordered by `sequenceNo`
- Filter persists across Track detail navigation and resets only via SearchBar clear/pop (§7.6)
- Row tap → `TrackRoute(stableKey)`

`history_id_parent` and `history.attribute` are handled exactly as playlist parents/folders/smart lists (§7.6); history index rows show the session name and track count, and empty sessions are listed (0 tracks) rather than dropped.

### 7.8 Favorites tab

- `LazyColumn` of `TrackRow` ordered by `FavoriteEntity.position`, rendered from the `favorites` table's snapshot columns (title, artist, BPM, key, rating) so rows display without the USB drive or a matching library row.
- **No star.** Unfavorite only via swipe-to-delete.
- **Resolved** (`stableKey` exists in the current library's `TrackEntity`): row tap → `TrackRoute(stableKey)`; the detail screen loads metadata/playback from the current library.
- **Unresolved**: the snapshot row is non-clickable (no Track detail destination), shows a muted “not in current library” caption, is non-playable, and is still swipe-deletable. Resolution is reactive — when a drive containing that key is re-imported, the row becomes tappable and the caption disappears.
- `SwipeToDismissBox` (Material 3, `DismissDirection.EndToStart` only) → delete + Snackbar “Removed from favorites” with **Undo** (restores the snapshot at its original index). Undo tokens are invalidated by a bulk clear (§6.5).
- Empty state: “No favorites yet — tap the star on any track.”
- Bulk clear via the overflow menu (§7.2).
- `// Phase 2: drag reorder` marker on the screen.
- Row body only supports swipe; no drag gesture in Phase 1.

### 7.9 Track detail screen (`TrackRoute`)

The screen is a **scrollable** column (`LazyColumn`/`verticalScroll`) so artwork + metadata + waveform + controls + hot cue chips fit in landscape and at 200% font scale. Top to bottom:

1. Back header with track title (scrolls or pinned `TopAppBar`; pinned is fine and simpler).
2. Artwork: shown only if a real artwork source loads from the connected drive; otherwise a fixed-size placeholder box with `Icons.Default.MusicNote` (no image). Height capped (e.g. 40% of viewport, max 320 dp) and never a fixed pixel size that breaks small/landscape screens.
3. Title, artist, album, BPM, key, rating, duration.
4. Waveform area (§7.10) — only when a waveform file is available on the connected drive; otherwise the `Slider` fallback.
5. Transport: play/pause, current time / duration.
6. Hot cue chips (A–H) if present (the primary tap targets for cues).
7. If the track disappears from the library while this screen is open (drive swap/re-import), pop back or show a localized “not in current library” state — no crash, no stale data.

**Artwork resolution order (only while `Connected` and the file exists on the drive):**

1. `content.image_id → image.path` file on the USB (primary; resolve path via SAF, case-insensitive, normalized).
2. `album.image_id` if the content image is absent.
3. Media3 `MetadataRetriever` embedded artwork from the audio file on the USB (rare fallback; `ListenableFuture.await()` from `kotlinx-coroutines-guava`; verify the Media3 artifact/version supports it, otherwise use platform `MediaMetadataRetriever` on a file descriptor).
4. Placeholder `Icons.Default.MusicNote`.

In `Stale` state (drive disconnected) the chain is not attempted: no artwork is displayed (placeholder only), even if a cache existed earlier — caches are cleared on disconnect (§6.6).

**Playback:** Media3 `ExoPlayer` with the SAF child document URI of the audio file. Configure audio attributes (usage media, content type music) and audio focus handling; pause/stop on headphone unplug; release in `ViewModel.onCleared()` (also stop when leaving the detail destination — no background playback in MVP). In `Stale` state, disable play and show “Connect the USB drive to play this track”.

### 7.10 Waveform

- Parse the ANLZ tag stream (`PMAI` header; tags with `fourcc`, `len_header`, `len_tag`) per `pyrekordbox/anlz`. Waveform source order: `.2EX` (PWV6 or **PWV7**), then `.EXT` (PWV5), then `.DAT` (PWV2/PWAV tiny preview as last resort). **Never hardcode 1200 columns**: read `len_entry_bytes` and `len_entries` from the tag header and validate `len_entry_bytes * len_entries <= len_tag - len_header` (also enforce a sane max file size). Unknown tags are skipped via `len_tag`; malformed/truncated files fail gracefully to the Slider.
- PWV6/PWV7 entries are 3 bytes each (low, mid, high amplitude bands per `pyrekordbox/anlz` model docs; confirm byte order in tests against a real `.2EX` fixture). Derive bar amplitude from the entry (max of bands) and downsample to `widthPx / barWidthPx` buckets taking the max per bucket. PWV5 2-byte entries (if used as fallback) decode height/color bits per ANLZ docs.
- Draw a **half waveform** on Compose `Canvas`: bars rise from the bottom edge; `drawRect` per bucket. No waveform library.
- Fit to the available width; height fixed by the composable. Pin the waveform axis to `LayoutDirection.Ltr` (§7.11).
- Tap-to-seek: `pointerInput { detectTapGestures { offset -> player.seekTo((offset.x / size.width * durationMs).toLong()) } }` only while playback is enabled.
- Playhead: vertical line driven by the player position, sampled every ~50 ms while playing.
- Hot cue markers: small coloured ticks at `inUsec / durationUs * width` (non-interactive decoration). **Tap targets are the hot cue chips** below the transport (≥48 dp, localized labels/descriptions) — avoid tiny marker hit areas and gesture conflict with tap-to-seek.
- **Missing-ANLZ / Stale contract:** if `analysisDataFilePath` is null, the drive is disconnected (`Stale`), the file is absent, or parsing fails → **do not display a waveform**; render a plain Material 3 `Slider` bound to the same seek callback. In `Stale` the Slider and play button are disabled. In `Stale` no cache lookup is performed at all. Same fallback code path in all cases.

**Caches:** while connected, the detail screen triggers `ArtworkCache` and `AnlzCache` on `Dispatchers.IO`; both return `Result` and never crash the screen; on disconnect/volume change/import they are cleared (§6.6).

### 7.11 Localization and text

All English UI strings quoted in §7 are resource entries, not hardcoded literals. The app ships with `res/values/strings.xml` (English default) and is structured so additional locales need only translated `values-<locale>/` files.

- **No hardcoded user-facing text.** Every label, placeholder, dialog title/body/button, Snackbar, banner, error, empty state, tab title and content description lives in string resources. ViewModels expose typed state/errors carrying `@StringRes` ids and format args; resolution happens in the composable via `stringResource` / `pluralStringResource`, so a locale change takes effect without recreating ViewModels. Lint `HardcodedText` / `SetTextI18n` is clean.
- **Plurals, not string concatenation.** “N tracks” uses `<plurals>` (1 track / N tracks); all formatted strings use positional arguments (`%1$s`, `%2$d`) so translators can reorder them.
- **Locale-aware formatting.** BPM decimals, durations, ratings and timestamps use `NumberFormat` / `String.format(Locale.getDefault(), …)` or `DateUtils`/`java.time` formatters with the current locale — never `toString()` on a float or hardcoded `"."`/`","` separators. The relative “last synced” time is re-evaluated while visible and localized.
- **RTL.** `android:supportsRtl="true"`, only `start`/`end` (not `left`/`right`) padding and alignment, `AutoMirrored` icons for back/arrows, `DismissDirection.EndToStart` (already RTL-aware for swipe-to-delete). The waveform time axis is explicitly pinned to `LayoutDirection.Ltr` — audio time runs left-to-right regardless of UI direction; hot cue compute uses the same axis.
- **Per-app language.** Declare `res/xml/locales_config.xml` (`en` plus any shipped locales) and `android:localeConfig` in the manifest so Android 13+ shows the system per-app language picker. AppCompat is not added for this; pre-13 follows the system locale.
- **Text expansion.** No fixed-height text containers; buttons/dialog actions wrap; `TrackRow` keeps `maxLines = 1` + ellipsis; the Track detail screen is scrollable (see review note about fixed 40% artwork height); verify with German/Finnish-length strings and at 200% font scale.
- **Domain data is not translated.** Track/artist/album/playlist/cue names come from the Rekordbox library verbatim (they are user data). Only app chrome is localized. Cue letters A–H stay as-is; hot cue labels/chips use localized descriptions.
- **Search and sort are language-aware where it matters.** Store `titleForSearch`/`artistForSearch` normalized with `Locale.ROOT` (never the display locale) plus case/diacritic folding for matching; display keeps the original text. SQLite `NOCASE`/`LIKE` only case-folds ASCII, so full locale collation is not available from SQL — sorting by a normalized key is the MVP contract, documented as a known limitation rather than silently mis-sorting. Do not call `lowercase()` without an explicit locale.
- **Test locales.** Use the Android pseudo-locales (`en-XA` for accented/expanded text, `ar-XB` for RTL) in development builds/screenshots; a real RTL locale (e.g. `ar`) in the manual matrix.

---

## 8. Task breakdown

Tasks are written for an agent to execute in order. Each has a verifiable acceptance criterion.

### Phase 0 — Bootstrap

| ID | Task | Acceptance |
|---|---|---|
| P0-1 | Create the project as a standard Gradle/AGP scaffold at the repo root: Compose, Material 3, Hilt, Room (KSP), Navigation Compose, Media3, SQLCipher, committed `gradlew` wrapper, `libs.versions.toml`. Pin an AGP/Gradle/Kotlin/KSP set compatible with Android Studio 2026.2's bundled JDK 25 (or document pointing Studio's Gradle JDK at 21). Create headlessly via CLI — Android Studio is not required to generate it. The repo must open in Android Studio at the root (extra `plans/`, `.github/skills/`, `.claude/skills/` are ignored by Gradle). | `./gradlew assembleDebug` passes; an empty app launches on a physical device over `adb` (no emulator image is installed on the dev machine — launch verification is device-only unless one is installed) |
| P0-2 | Install skills into `.github/skills/` and `.claude/skills/`; write the project-local `onelibrary` skill | Agent reports the skill is loaded; §2 invariants documented |
| P0-3 | Theme, `MainActivity`, `AppNavHost`, `MainScreen` with four-tab `PrimaryTabRow` and placeholder content. Set up localization baseline: `values/strings.xml` for all placeholder/tab/overflow text, `<plurals>` example, `supportsRtl`, `res/xml/locales_config.xml` + `android:localeConfig`, `stringResource` usage, no literals in composables | Tabs switch; state survives rotation; locale change (system or per-app language on API 33+) re-renders without restart; `en-XA` pseudo-locale renders without clipped text |
| P0-4 | `AGENTS.md` with architecture rules, package map, §2 invariants, §7.11 localization rules (no hardcoded strings, ViewModels expose `@StringRes` ids); `.gitignore` covering `.idea/`, `local.properties`, `build/`, `.gradle/` and a local fixture dir such as `testdata/local/` (real OneLibrary exports/USB fixtures must never be committed) | Committed; repo opens and syncs cleanly in Android Studio 2026.2 |

### Phase 1 — USB sync and library state

| ID | Task | Acceptance |
|---|---|---|
| P1-1 | `UsbVolumeResolver`: SAF tree picker, persist permission, find DB, read volume label and tree document id | Returns `UsbVolume` or a typed error |
| P1-2 | `LibrarySyncManager`: atomic temp-dir copy of DB + `-wal`/`-shm`, integrity probe, cleanup on both paths | Temp dir always deleted; failure never leaves Room in a bad state |
| P1-3 | `LibraryStateStore` + `LibraryState` (`Connected`, `Stale`, `Empty`); probe + media broadcasts | Unplug → `Stale`; replug → `Connected` |
| P1-4 | `CachedBanner` and an “Empty library” screen with a “Choose USB drive” action | Banner matches §7.2 text and shows the volume name |

### Phase 2 — OneLibrary reader and Room import

| ID | Task | Acceptance |
|---|---|---|
| P2-1 | `OneLibraryReader`: open the app-private temp copy read-only with SQLCipher using the fixed OneLibrary key (pyrekordbox `BLOB`/`deobfuscate`, SQLCipher 4 params); implement key decode + `SQLiteDatabase` open in one isolated class | Opens a real export fixture from the gitignored `testdata/local/` dir (user-provided); returns typed “unsupported library / wrong key / corrupt DB” on failure; no write to the USB URI |
| P2-2 | Queries and cursor mappers for `content`, `artist`, `album`, `key`, `image`, `playlist`, `playlist_content`, `history`, `history_content`, `cue` | Unit tests against a generated fixture DB; optional smoke test against local gitignored real export when present |
| P2-3 | Room entities, DAOs, `AppDatabase`, converters, indices from §6.3 | DAO tests pass with in-memory DB |
| P2-4 | `LibraryImporter`: single `withTransaction` doing `clearAll()` + chunked inserts + meta upsert, per §6.2 | Import failure leaves previous library intact; success is visible atomically |
| P2-5 | `SyncState` in `LibraryStateStore` (`Idle`/`Copying(done,total)`/`Importing(done,total)`/`Failed`/`Success`); progress events emitted from copy+importer | Progress bar below header updates during copy+import; success shows localized Toast with track count; failure shows localized Toast; commit flips data in one shot |
| P2-6 | Cache invalidation on disconnect, `volumeId` change, and successful import | No artwork/waveform shown when disconnected; caches empty after import/drive switch; favorites untouched |
| P2-7 | `LibraryRepository` exposing `Flow` for tracks, playlists, history, cues, counts | UI can collect without touching SQLCipher |

### Phase 3 — Tracks tab

| ID | Task | Acceptance |
|---|---|---|
| P3-1 | `SearchBar` shared composable per §7.3: leading search icon, trailing clear `x` visible only when non-empty, `ImeAction.Search`, single-line; debounce in the ViewModel | Clear button hidden when empty; shown and functional when non-empty; clearing fires immediately |
| P3-2 | `TrackRow` per §7.4 with `onToggleFavorite: (() -> Unit)?` | Previews render all states (favorite / not / no-star) |
| P3-3 | `TracksViewModel`: `searchQuery: MutableStateFlow<String>` debounced 200 ms, sorted list | Typing filters without jank |
| P3-4 | `TracksScreen` with `SearchBar`, `LazyColumn`, empty states | Search, clear button, scroll, rotation all work |
| P3-5 | Favorite toggle wired to `FavoritesRepository` | Star state consistent across all tabs |

### Phase 4 — Playlists and History

| ID | Task | Acceptance |
|---|---|---|
| P4-1 | Playlists index with item counts; folder-handling decision documented per §7.6 | Counts match DB |
| P4-2 | `PlaylistRoute` detail screen: back header, **`SearchBar` filter bar under the header**, transition, `TrackRow` list in `sequenceNo` order, row tap → track detail | Filter narrows live; clear button restores; filter persists when navigating to Track detail and back, resets only on clear or when popped; empty state shows “No tracks match ‘query’” + Clear filter action; back returns to Playlists tab |
| P4-3 | `HistoryRoute` detail mirroring P4-2 including the filter bar | Same acceptance as P4-2 |

### Phase 5 — Favorites (Phase 1 scope)

| ID | Task | Acceptance |
|---|---|---|
| P5-1 | `FavoriteEntity` with `position`; DAO: insert-append, delete-and-compact, `clearAll()`, `observeAll()` ordered by `position` | DAO tests cover append, mid-delete compaction, bulk clear |
| P5-2 | `FavoritesScreen` using `TrackRow(onToggleFavorite = null)` — **no star**; rows rendered from favorite snapshot; resolved rows tappable to track detail, unresolved rows non-tappable with “not in current library” caption and non-playable | No star rendered; swipe-only unfavorite; unresolved row does not navigate |
| P5-3 | `SwipeToDismissBox` (EndToStart) → delete + Snackbar undo | Swipe deletes; undo restores at original index |
| P5-4 | Overflow menu item “Clear favorites” with confirmation dialog per §7.2, wired to `vm.clearFavorites()` | Dialog confirms before clearing; list empties reactively |
| P5-5 | Favorites survive a library re-import (drive swap) | Import task never touches `favorites`; verified with a fixture |
| P5-6 | `// Phase 2: drag reorder` marker on the Favorites screen | Seam visible; no drag code |

### Phase 6 — Track detail, playback, waveform

| ID | Task | Acceptance |
|---|---|---|
| P6-1 | `TrackRoute` screen with back header and metadata block | Opens from any track row |
| P6-2 | `ArtworkCache` + `TrackArtwork` with the fallback chain per §7.9; **only when Connected and file exists** | Connected: file artwork/embedded fallback works; missing/unavailable => placeholder. Disconnected/Stale: no artwork shown (placeholder only), no drive read |
| P6-3 | `PlayerController` wrapping ExoPlayer; prepare/play/pause/seek/release; audio focus/headphone unplug | Audio plays from SAF URI; release on `onCleared`/screen exit; disabled in Stale |
| P6-4 | `AnlzLocator` + `AnlzParser` + `WaveformParser` (PWV6/PWV7, PWV5 fallback) per pyrekordbox ANLZ docs; copy `.2EX`/`.EXT`/`.DAT` siblings to `AnlzCache` | Unit tests on synthetic PWV6/PWV7 bytes and a real fixture; unknown tags skipped; malformed file returns `Result` failure |
| P6-5 | `WaveformCanvas`: downsample, draw (LTR), tap-to-seek, playhead, hot cue tick markers + cue chips as tap targets | Tap position maps to correct time; cue chip seeks; no waveform rendered when unavailable |
| P6-6 | Missing-ANLZ / unavailable / Stale => plain disabled-or-enabled `Slider` (per state), **no waveform/artwork shown when drive unavailable** | Contract verified for missing analysis file, parse failure, and disconnected Stale state |
| P6-7 | LRU byte caps for both caches; clear on disconnect, volume change, successful import | Cache stays under configured cap; no stale artwork/waveform after disconnect/import |

### Phase 7 — Polish and QA

| ID | Task | Acceptance |
|---|---|---|
| P7-1 | Localization + accessibility pass: move any remaining strings to resources, plumb `@StringRes` error states, add plurals and locale-aware number/date formatting, RTL (`ar-XB`) and pseudo-locale (`en-XA`) layout check, localized content descriptions, touch targets, dark theme | Lint `HardcodedText`/`SetTextI18n` clean; `en-XA` and `ar-XB` screenshots have no clipped/overlapping text; accessibility scan clean |
| P7-2 | Localized error surfaces: corrupt DB, permission revoked, import failure (typed errors → `@StringRes` + args) | User sees an actionable, localized message in the current locale |
| P7-3 | Performance: stable keys, `derivedStateOf`, no main-thread I/O | 10k-track list scrolls at 60 fps |
| P7-4 | Tests + README with setup, USB layout assumptions, key derivation notes, localization guide (how to add a locale) | Build/tests green (CI config only if a CI runner is set up; otherwise local equivalent documented) |

---

## 9. Testing strategy

- **Unit:** mapper (fake cursors), stable-key derivation, PWV6 downsampling, cue-kind mapping.
- **Room:** in-memory DAO tests for search, playlist counts, ordering, favorite append/delete-compact/clear.
- **Fixture DB:** generate a tiny SQLCipher `exportLibrary.db` from a script for CI/local tests. Real rekordbox exports/USB fixtures go in a gitignored local dir (e.g. `testdata/local/`) and are never committed.
- **Instrumented/UI:** tab switching, search filtering with clear button, playlist drill-down and back, detail filter bar (persists across track-detail back/forward, clears only via ×), stale banner, progress bar + success/failure toast, missing-ANLZ Slider fallback, no-artwork/no-waveform when disconnected, favorites swipe+undo, clear-favorites dialog, unresolved favorite not tappable, empty-search clear, locale switch re-render, RTL layout smoke test (`ar-XB`).
- **Localization checks:** lint `HardcodedText`/`SetTextI18n`; pseudo-locales `en-XA` and `ar-XB` screenshots; plural forms (1 vs N tracks); BPM/duration/date formatting under a comma-decimal and an RTL locale; 200% font scale.
- **Manual matrix:** FAT32/exFAT drive · drive with no artwork · drive with no ANLZ · drive with zero playlists · unplug during sync · drive swap while viewing `Stale` · long-text locale (e.g. German) · RTL locale (e.g. Arabic) · real OneLibrary export fixture (sanity check against pyrekordbox output).

---

## 10. Risks and open questions

| Risk | Mitigation |
|---|---|
| OneLibrary key / SQLCipher params / schema drift across Rekordbox versions | Implement key+open in one isolated class following pyrekordbox's fixed key/SQLCipher-4 contract; verify `property.dbVersion`; surface a clear localized “unsupported library version / cannot open” error; test against fixtures and a real export |
| `-wal` sidecar mishandling corrupts the temp copy | Always delete stale sidecars in the temp dir before copying the new set |
| `content_id` instability breaks favorites across drives | `stableKey` per §5 (masterContentId / file+size / title+artist, SHA-256 hex); snapshot columns per §6.5 so rows render without the library |
| SAF picker does not expose the USB on some OEMs | Detect and show guidance; do **not** fall back to `MANAGE_EXTERNAL_STORAGE` |
| Large libraries slow the import | Chunked transactions, progress UI, keep old data visible until commit |
| Playlist/history parent hierarchy | Decide flatten vs. folder rows in P4-1 and document it |
| Artwork path casing and leading slash | Case-insensitive child resolution; normalize `/PIONEER/...` |
| ANLZ path points to `.DAT` but waveform lives in `.2EX` | Locator always resolves siblings; parser tries `.2EX` → `.EXT` → `.DAT` |
| Playback of large files through SAF | Stream via `content://`; do not copy audio to cache |
| `stableKey` collisions / drift across drives | Key on-demand caches by `volumeId + stableKey`; clear on disconnect/volume change/import; stableKey uses explicit SHA-256 hex with source prefix; favorites keep snapshot data |
| Undo correctness on swipe-delete / bulk clear | Delete-and-compact is transactional; undo restores saved snapshot+position; bulk clear invalidates pending undo token; covered by P5-1 DAO tests |
| Detail filter state accidentally reset | Filter `StateFlow` lives in the route-scoped detail ViewModel (not hoisted); it survives forward nav to Track detail and back, resets only on explicit clear or when the detail route is popped |

---

## 11. Definition of done (MVP)

A user can:

1. Pick a OneLibrary USB drive once through SAF.
2. Browse **Tracks**, **Playlists**, **History**, **Favorites**.
3. Search all tracks with a clear button on the right of the search bar (shown only when there is text).
4. Star/unstar tracks in the browser tabs; the Favorites tab reflects it.
5. Open Playlist and History **detail screens** with a back header, a navigation transition, and a **filter bar with a clear button** under the header.
6. Swipe-delete a favorite with undo, and bulk-clear favorites from the overflow menu.
7. Open a **Track detail screen** with artwork, Media3 playback, a tappable half waveform (or a plain `Slider` when ANLZ is missing), and hot cue markers.
8. Disconnect the drive and still browse the library, with a stale-data banner, favorites intact, playback disabled, and **no artwork/waveform shown** (placeholder/Slider only) because the drive is unavailable.
9. Reconnect a different drive and see the library replaced, favorites preserved, caches invalidated; unavailable artwork/waveform reappear only when loaded from a connected drive.
10. Use the app in the system language (and, on Android 13+, pick a per-app language): every app label/error/empty state is translated from resources, numbers/dates use locale formatting, and an RTL locale mirrors the UI (waveform time axis stays left-to-right).

And the app has never written a single byte to the drive.