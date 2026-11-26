# F03 — Projects, sessions, locations

<dl><dd>

- Sprint [S1](README.md) · 32h · skeleton guide — full code is added when this feature starts.
- iOS twin: [iOS F03](https://github.com/DAMHONGDUC/site_log_swift_ui/blob/main/docs/feature-guide/S1-auth-projects/F03-projects.md).

</dd></dl>

## Contents

<dl><dd>

1. [Overview](#a-overview)
2. [Target structure](#b-target-structure)
3. [1. Contract — project, session, location DTOs](#c-contract--project-session-location-dtos)
4. [2. Domain — sync-ready entities, interfaces, use cases](#d-domain--sync-ready-entities-interfaces-use-cases)
5. [3. Fake data — data sources in memory](#e-fake-data--data-sources-in-memory)
6. [4. View models — wire the Projects screens](#f-view-models--wire-the-projects-screens)
7. [5. Local — Room](#g-local--room)
8. [6. Backend — shared](#h-backend--shared)
9. [Tests (after the feature works)](#i-tests-after-the-feature-works)
10. [Feature done](#j-feature-done)

</dd></dl>

## A. Overview

<dl><dd>

- **Goal:** projects, sessions and locations end to end on the phone, with every field the sync engine (F04) needs.
- **Demo — offline:** project → 80 generated locations → walkthrough, in airplane mode, kept after process death.
- **Demo — signed in:** the same flow; data moves between devices in F04.
- **Spec:** [01](../../feature-docs/01-field-work.md#b-projects-sessions-locations), [00 §D](../../feature-docs/00-overview.md#d-data-model), [03-backend §F.III](../../feature-docs/03-backend.md#iii-synced-tables).

| Step | Layer | Hours | Status | What |
|---|---|---|---|---|
| [1](#c-contract--project-session-location-dtos) | Contract | 1h | not start | `@Serializable` DTOs |
| [2](#d-domain--sync-ready-entities-interfaces-use-cases) | Domain | 4h | not start | Entities, interfaces, use cases |
| [3](#e-fake-data--data-sources-in-memory) | Fake data | 2h | not start | Real repositories over in-memory data sources |
| [4](#f-view-models--wire-the-projects-screens) | View models | 10h | not start | Projects screens |
| [5](#g-local--room) | Local | 15h | not start | Room entities, DAOs, database v1, exported schema |
| [6](#h-backend--shared) | Backend | 0h | not start | Shared tables on staging |
| — | Sync | — | — | Done in F04 |

```mermaid
flowchart LR
    Screens["P1–P7, R1"] --> UC["Projects use cases"]
    UC --> Repo["Project · Session · Location<br/>RepositoryImpl"]
    Repo --> DS["…LocalDataSourceImpl<br/>memory → Room"]
    DTO["DTOs (step 1)"] -.->|"F04 sync"| BE[("projects · locations · sessions")]
```

</dd></dl>

## B. Target structure

<dl><dd>

```text
domain/…/entities/projects/  repositories/  usecases/projects/            # 2
data/…/models/remote/ProjectDTO.kt, LocationDTO.kt, SessionDTO.kt         # 1
data/…/repositories/*RepositoryImpl.kt                                    # 3
data/…/mappers/                                                           # 1 · 3 · 5
data/…/datasources/local/persistence/*LocalDataSource.kt + Impl           # 3: memory · 5: Room DAOs
data/…/models/local/ProjectModel.kt, …Dao.kt, schema/SiteLogDatabase.kt   # 5
data/schemas/com.dd.sitelog.data.models.local.schema.SiteLogDatabase/1.json  # 5 (generated, committed)
app/…/presentation/projects/ projectlist/ newproject/ projectdetail/ startsession/
                             survey/ room/ bulklocations/ clonetree/ endsession/   # 4
```

</dd></dl>

## C. Contract — project, session, location DTOs

<dl><dd>

#### 1. Overview

<dl><dd>

| Row | Business fields | Sync fields (every row) |
|---|---|---|
| Project | `name`, `address`, `clientName`, `createdAt` | `id` (UUID string), `rev`, `clientUpdatedAt`, `deletedAt` |
| Location | `projectId`, `parentId`, `code`, `kind`, `sortIndex` | same |
| Session | `projectId`, `startedAt`, `endedAt`, `surveyorName`, `note`, `state` | same |

- `Instant` fields use the shared `IsoInstantSerializer` (milliseconds, `Z`); enums lowercase with `@SerialName`.
- **Check:** a DTO round-trips the JSON sample from site-log-be byte for byte (field order aside).

</dd></dl>

</dd></dl>

## D. Domain — sync-ready entities, interfaces, use cases

<dl><dd>

#### 1. Overview

<dl><dd>

| File | Holds |
|---|---|
| `entities/projects/` | `Project`, `Session` (state machine), `Location` (depth ≤ 3), `SyncState`; each with `id: UUID`, `updatedAt`, `deletedAt`, `syncState` |
| `repositories/` | `ProjectRepository`, `SessionRepository`, `LocationRepository` |
| `usecases/projects/` | `CreateProjectUseCase`, `StartSessionUseCase`, `EndSessionUseCase`, `GenerateLocationsUseCase`, `CloneLocationTreeUseCase`, `LoadSurveyRowsUseCase`, … |

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> ACTIVE: start
    ACTIVE --> CLOSED: end
    CLOSED --> EXPORTED: report
```

</dd></dl>

#### 2. Steps

<dl><dd>

1. `GenerateLocationsUseCase` is pure: `"{floor}-{unit:02}"` → preview (first 5, last 3, total); cap 2000; depth 3; duplicates rejected.
2. Survey rows come from one call that returns counts for all locations (`LocationRow`).
3. Repositories expose `Flow` reads (`observeProjects(): Flow<List<Project>>`) so lists update after a write without reloading.

</dd></dl>

</dd></dl>

## E. Fake data — data sources in memory

<dl><dd>

#### 1. Overview

<dl><dd>

| File | Holds |
|---|---|
| `datasources/local/persistence/<Noun>LocalDataSource.kt` + `Impl` | `MutableStateFlow<List<<Noun>Model>>` per aggregate until step 5 |
| `repositories/*RepositoryImpl.kt` | Real: rules, mapping, `catch` → `Outcome`, logs |
| `debug/di/DevDataModule.kt` | Seed: “Riverside Tower B”, 37 of 82 rooms, 4 sessions |

- **Check:** dev menu seeds and deletes; the walkthrough runs on seeded data.

</dd></dl>

</dd></dl>

## F. View models — wire the Projects screens

<dl><dd>

#### 1. Overview

<dl><dd>

| Folder | View model work |
|---|---|
| `projectlist/` | P1: projects + walkthrough in progress |
| `newproject/` | P2: create through `CreateProjectUseCase` |
| `projectdetail/` | P3: Sessions · Locations tabs, sentence summary (`@AssistedInject` with `projectId`) |
| `startsession/` | P4: start through `StartSessionUseCase` |
| `survey/` | P5: rooms per unit, filter chips, badge counts |
| `room/` | P7: room detail, photos, checklist row |
| `bulklocations/` | P6: template form + preview |
| `clonetree/` | Copy a location tree |
| `endsession/` | R1: session summary |

```mermaid
flowchart LR
    P1["P1 list"] --> P3["P3 detail"]
    P1 --> P2["P2 new"]
    P3 --> P4["P4 start"] --> P5["P5 survey"] --> P7["P7 room"]
    P3 --> P6["P6 bulk"]
    P5 --> R1["R1 end session"]
```

</dd></dl>

#### 2. Steps

<dl><dd>

1. Each screen: `@HiltViewModel` with use cases in the constructor; a route id arrives through `@AssistedInject` + `hiltViewModel<VM, VM.Factory> { it.create(route.projectId) }`.
2. Pushes go through `LocalNavigationCoordinator.current.push(ProjectsRoute…)`.
3. Collect repository `Flow`s with `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), Loading)`.
4. Remove this feature's types from `fakes/FakeData.kt` once nothing uses them.
5. A 500-row survey `LazyColumn` uses `key` and stable rows; check with Layout Inspector recomposition counts.

</dd></dl>

</dd></dl>

## G. Local — Room

<dl><dd>

#### 1. Overview

<dl><dd>

- **Goal:** the data source `Impl`s keep their types and methods; inside they use Room DAOs.
- **Spec:** [00 §D.IV](../../feature-docs/00-overview.md#iv-schema-versioning).

| Action | File | Holds |
|---|---|---|
| <b class="tag-new">New</b> | `models/local/ProjectModel.kt`, `LocationModel.kt`, `SessionModel.kt` | `@Entity` with foreign keys `CASCADE`, unique `(projectId, code)` on locations |
| <b class="tag-new">New</b> | `models/local/ProjectDao.kt`, … | Suspend writes, `Flow` reads, one grouped count query |
| <b class="tag-new">New</b> | `models/local/schema/SiteLogDatabase.kt` | `@Database(version = 1, exportSchema = true)`, `TypeConverters` for `Instant`, `UUID`, enums |
| <b class="tag-replace">Replace</b> | `datasources/local/persistence/*LocalDataSourceImpl.kt` | Same types, now over DAOs; bulk generation in `withTransaction` |
| <b class="tag-new">New</b> | `app/…/startup/steps/DatabaseStep.kt` | Opens the database; blocks launch on failure |
| <b class="tag-edit">Edit</b> | `data/build.gradle.kts` | `id("sitelog.room")` |

```mermaid
flowchart LR
    Repo["*RepositoryImpl<br/>unchanged"] --> DS["*LocalDataSourceImpl"]
    DS --> DAO["DAOs"] --> DB[("SiteLogDatabase v1")]
    Start["StartupSequence"] --> Step["DatabaseStep"] --> DB
```

- **Check:** process death keeps everything; `git diff` shows no change under `repositories/` or `presentation/`; `data/schemas/…/1.json` committed.

</dd></dl>

</dd></dl>

## H. Backend — shared

<dl><dd>

| Backend piece | The app | Check |
|---|---|---|
| Tables `projects`, `locations`, `sessions` ([site-log-be F03](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S1-auth-projects/F03-projects.md)) | DTO fields match | Nothing to call until F04 |

</dd></dl>

## I. Tests (after the feature works)

<dl><dd>

- Domain: `CLOSED` rejects `addCapture`; depth 4 rejected; generate: 1 floor, 1 unit, collisions, cap
- View models: bulk preview first 5 / last 3 / total (Turbine)
- Room (Robolectric, in-memory DB): cascade delete leaves no orphans; unique code per project
- Migration test harness ready (`MigrationTestHelper`), first real use at version 2

</dd></dl>

## J. Feature done

<dl><dd>

| Check | How |
|---|---|
| Demo | Airplane mode: project → 80 locations → walkthrough; `adb shell am kill` keeps everything |
| Tests | `./gradlew testDebugUnitTest` green |
| Roadmap | F03 steps ticked |

</dd></dl>
