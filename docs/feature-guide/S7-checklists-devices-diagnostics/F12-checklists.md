# F12 — Checklists

<dl><dd>

- Sprint [S7](README.md) · 12h · skeleton guide — full code is added when this feature starts.
- iOS twin: [iOS F12](https://github.com/DAMHONGDUC/site_log_swift_ui/blob/main/docs/feature-guide/S7-checklists-devices-diagnostics/F12-checklists.md).

</dd></dl>

## Contents

<dl><dd>

1. [Overview](#a-overview)
2. [Target structure](#b-target-structure)
3. [1. Contract — checklist DTOs](#c-contract--checklist-dtos)
4. [2. Domain — checklist types](#d-domain--checklist-types)
5. [3. Fake data — data sources in memory](#e-fake-data--data-sources-in-memory)
6. [4. View models — the checklists screens](#f-view-models--the-checklists-screens)
7. [5. Local — templates and results](#g-local--templates-and-results)
8. [6. Backend — shared](#h-backend--shared)
9. [7. Sync — checklists join the engine](#i-sync--checklists-join-the-engine)
10. [Tests (after the feature works)](#j-tests-after-the-feature-works)
11. [Feature done](#k-feature-done)

</dd></dl>

## A. Overview

<dl><dd>

- **Goal:** pick a template, answer one tap per item, and every Fail opens one prefilled issue.
- **Demo — offline:** “Finishing handover” in a room → “14 of 22” → a Fail creates one issue → done sentence.
- **Demo — signed in:** the run and its results appear on the second device.
- **Spec:** [13](../../feature-docs/01-field-work.md#h-checklist-templates).

| Step | Layer | Hours | Status | What |
|---|---|---|---|---|
| [1](#c-contract--checklist-dtos) | Contract | 1h | not start | Template, item, run, result DTOs |
| [2](#d-domain--checklist-types) | Domain | 1h | not start | Types; `AnswerItemUseCase` (Fail → issue) |
| [3](#e-fake-data--data-sources-in-memory) | Fake data | 1h | not start | Real `ChecklistRepositoryImpl` |
| [4](#f-view-models--the-checklists-screens) | View models | 4h | not start | Picker, run, done |
| [5](#g-local--templates-and-results) | Local | 4h | not start | Built-ins seeded in Room; results |
| [6](#h-backend--shared) | Backend | 0h | not start | Shared checklist tables |
| [7](#i-sync--checklists-join-the-engine) | Sync | 1h | not start | Four tables syncable |

```mermaid
flowchart LR
    K1["K1 picker"] --> K2["K2 run"] --> K4["K4 done"]
    K2 -->|"Fail"| UC["AnswerItemUseCase"] --> Issue["LogIssueUseCase (F08)"]
    UC --> Repo["ChecklistRepositoryImpl"] --> DS["Checklist…LocalDataSourceImpl"]
```

</dd></dl>

## B. Target structure

<dl><dd>

```text
domain/…/entities/checklists/  usecases/checklists/  AnswerItemUseCase, StartRunUseCase, ForkTemplateUseCase, ImportTemplateUseCase
data/…/datasources/local/persistence/ChecklistTemplateLocalDataSource.kt + Impl, ChecklistRunLocalDataSource.kt + Impl
app/src/main/assets/checklists/builtin-*.json                 # built-in templates (same JSON as iOS)
app/…/presentation/checklists/ picker/ run/ done/ templateeditor/
```

</dd></dl>

## C. Contract — checklist DTOs

<dl><dd>

- Four tables per [03-backend §F.III](../../feature-docs/03-backend.md#iii-synced-tables); one live result per `(runId, templateItemId)`.

</dd></dl>

## D. Domain — checklist types

<dl><dd>

- `AnswerItemUseCase`: Pass/Fail/N/A; Fail creates one issue (item text, default severity) through `LogIssueUseCase`; Fail → Pass resolves that issue.

</dd></dl>

## E. Fake data — data sources in memory

<dl><dd>

- Built-in templates loaded from the bundled JSON into memory.

</dd></dl>

## F. View models — the checklists screens

<dl><dd>

| Screen | Job |
|---|---|
| K1 Picker | Recent first, then built-ins; applies-to filter |
| K2 Run | One row per item with segmented `[✓ Pass] [✕ Fail] [– N/A]`; progress “14/22” in the top bar; Fail opens camera if required, then the issue sheet |
| K4 Done | A sentence summary; finish only at 100% answered |

</dd></dl>

## G. Local — templates and results

<dl><dd>

- Room tables from [13](../../feature-docs/01-field-work.md#h-checklist-templates); built-ins copied from `assets/` on first database open (a `RoomDatabase.Callback`), flagged `isBuiltIn`; editing a built-in forks a copy.

</dd></dl>

## H. Backend — shared

<dl><dd>

- [site-log-be F12](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/feature-guide/S7-checklists/F12-checklists.md).

</dd></dl>

## I. Sync — checklists join the engine

<dl><dd>

- Four data sources implement `SyncableLocalDataSource`, in dependency order.

</dd></dl>

## J. Tests (after the feature works)

<dl><dd>

- Fail creates one issue with item text and severity; Fail → Pass resolves it
- Template edit does not alter runs; completion percentage
- JSON import validation; built-ins fork on edit

</dd></dl>

## K. Feature done

<dl><dd>

| Check | How |
|---|---|
| Demo | 22-item run offline, two fails → two issues; kill mid-run resumes |
| Roadmap | F12 steps ticked |

</dd></dl>
