# BIM Version Control

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2024](https://img.shields.io/badge/Revit%20API-2024-186BFF?style=flat-square)
![WPF](https://img.shields.io/badge/UI-WPF-5C2D91?style=flat-square)
![WebView2 and Three.js](https://img.shields.io/badge/3D%20viewer-WebView2%20%C2%B7%20Three.js-F2A900?style=flat-square)

Stores versions of a Revit model, shows what changed between any two of them, in a table and in a 3D timeline, and restores an older version after taking a safety backup.

*Team graduation project, ITI BIM Automation Developer program. Team of three. Built for Revit 2024.*

![The 3D Timeline Viewer: the slider moves from V001 to V002, each change state is hidden and shown, then one element is picked and boxed](evidence/screenshots/bimvc-demo.gif)

**[▶ Watch the 2-minute walkthrough on YouTube](https://youtu.be/Ogbf9FTEbPg)**: storing versions, the comparison, filters and report, the version tree, the 3D timeline, a restore and an MEP model.

**[Read the full case study](https://ahmed20abozaid24-sudo.github.io/bim-version-control/)** on the portfolio website.

*Short version: [23-second demo clip](evidence/demo/bimvc-demo.mp4).*

## My role

I co-designed the system specification and architecture with the team, carried out about the first 20 of about 30 implementation phases, reviewing each phase and saving a version per phase, and shared testing and bug fixing with the team. Everything below is the team's combined work.

## The problem

Backup folders keep copies of a model, but they do not say what changed at element level, or whether going back to an older copy is safe.

## What it does

- **Stores a version on demand.** `Store Backup Version` records the state of the saved model, keeps a physical RVT backup and hands the heavy work to a background process. Versions are named `V001`, `V002` and so on.
- **Compares any two versions element by element** and sorts every element into Added, Removed, Edited/Moved or Unchanged.
- **Lets the team review the changes:** filters by change type, category, level, room and workset, a search box, a detail panel, `Copy Element IDs` and `Export Filtered Report`.
- **Shows the history** in a version tree, including copies made by a restore.
- **Plays the change in 3D:** a slider moves between the two versions, and any element can be selected in Revit or boxed in a 3D section box.
- **Restores an older version** as the current model, after a safety backup of the current one.

![The Backup & Restore Workspace: V001 compared with V002, the four counts, the filters, the change list and the detail panel](evidence/screenshots/bimvc-workspace.png)

## Result

In the demo structural model, comparing **V001 with V002** gives **14 added, 2 removed, 42 edited or moved and 1,238 unchanged** elements.

The same camera in the 3D timeline, with the slider at each end:

![The same 3D view at V001 and at V002: red elements are removed, green elements are added, blue elements are edited or moved](evidence/screenshots/bimvc-3d-compare.png)

| Comparison | Added | Removed | Edited/Moved | Unchanged |
|---|---|---|---|---|
| Structural model, V001 → V002 | 14 | 2 | 42 | 1,238 |
| Structural model, V001 → V003 | 16 | 19 | 240 | 1,023 |
| MEP model, V001 → V002 | 86 | 85 | 29 | 2,482 |

## The four states

| State | Rule | Colour in 3D |
|---|---|---|
| Added | The element exists only in the second version | Green `#35c46b` |
| Removed | The element exists only in the first version | Red `#ef5350` |
| Edited/Moved | In both versions, with a difference in geometry, location, type, level, room, workset or host | Blue `#42a5f5` |
| Unchanged | In both versions, with no physical difference | Grey `#b0bec5` |

- There is one row per element, matched by its unique ID.
- Geometry is compared in each element's own coordinates, so a moved element is not mistaken for a change in its shape.
- Parameter-only edits are left out of the comparison on purpose.

## Reviewing the changes

The filters narrow the change list. `Export Filtered Report` writes what is on screen to a text report: the comparison, the filters used, a summary by level and the element list.

![The filtered report: 8 walls added on level L1_43_High, with their element IDs](evidence/screenshots/bimvc-report.png)

`Open Version Tree` shows the main history, the details and backup status of each version, and the copies made by a restore (`RC01-V004`, `RC02-V005`).

![The Backup Version Tree with five versions in the main history](evidence/screenshots/bimvc-version-tree.png)

## 3D Timeline Viewer

![The 3D Timeline Viewer comparing V001 and V003: 16 added, 19 removed, 240 edited or moved, 1,023 unchanged](evidence/screenshots/bimvc-3d-timeline.png)

- Pick two versions and click `Compare in 3D`. The slider plays the change: added elements fade in, removed elements fade out, and edited elements move.
- Only the changes load at first. Unchanged elements have their own opacity setting, and the full model loads on demand.
- Each count button shows or hides its state. Camera views, a grid, a background setting and full screen (F11) are included.
- A picked element shows its category, ID, family, type and level. `Bounding Box` frames it in the viewer.

![A picked wall with its details and a bounding box](evidence/screenshots/bimvc-pick-element.png)

`Select in Revit` selects the same element in the model, and `3D Section Box` opens a Revit 3D view boxed around it.

![The 3D section box in Revit, next to the viewer](evidence/screenshots/bimvc-section-box.png)

The same viewer on an MEP model:

![An MEP model in the viewer: 86 added, 85 removed, 29 edited or moved, 2,482 unchanged](evidence/screenshots/bimvc-mep.png)

## Guards

![The save-first message and the six restore steps](evidence/screenshots/bimvc-guards.png)

| Case | What happens |
|---|---|
| A version is stored while the model has unsaved changes | It stops and asks to save first, because the backup is taken from the saved file on disk |
| A restore is requested | The six steps are listed before anything runs: save or synchronize, back up the current model, close it, replace the file with the backup, open a fresh local copy for a central model, refresh |
| The model is central or workshared | The message asks for every user to be out of the model before the restore |
| No comparison has been run yet | The change list stays empty until `Compare` is clicked |

## How it works

![The BIMVC button on its own ribbon tab](evidence/screenshots/bimvc-ribbon.png)

```mermaid
flowchart LR
    A["Store Backup Version"] --> B["Background agent:<br/>backup, records,<br/>change detection"]
    B --> C["Compare two<br/>versions"]
    C --> D["Review in the table<br/>and the report"]
    C --> E["Review in the<br/>3D timeline"]
    D --> F["Restore, with a<br/>safety backup first"]
    E --> F
```

## How it is built

![Architecture: Revit, the add-in, the shared contracts, file storage, the background agent and the tests](evidence/screenshots/bimvc-architecture.png)

| Project | Role |
|---|---|
| `BimGit.RevitAddin` | Ribbon, Revit events, WPF windows, restore and the 3D viewer host |
| `BimGit.Shared` | Contracts: models, enums, the comparison rules and version names |
| `BimGit.Storage` | File storage, locks, atomic writes, backups, the version tree and the inbox |
| `BimGit.BackgroundAgent` | A separate process that does the heavy work outside Revit |
| `BimGit.Tests` | A console test runner |

- **No database.** Everything is stored in a `_BIMChangeTracker` folder next to the project: JSON for metadata, JSONL for streamed records, RVT for backups and GLB for the 3D cache. Writes are atomic and use file locks.
- **The RVT file is what a restore uses.** The JSON records are the evidence for the comparison, and the GLB files are only for display.
- **Revit work stays on Revit's thread.** The WPF windows reach the Revit API through one `ExternalEvent` service.
- **The background agent runs outside Revit,** one instance per project. It watches for jobs and also polls every 5 seconds, up to 25 files per cycle, with 3 retries and a store for failed jobs.
- **Data records are kept automatically** when a model is opened, saved or synchronized.
- **The 3D viewer** is a local Three.js page inside WebView2. It loads the geometry in chunks and maps every object back to its Revit element.
- 479 C# files and 5 XAML files across the 5 projects.

## How it is tested

A console test runner registers 232 entries: 208 single tests and 24 groups. They cover change detection, version comparison, backup and restore, the restore report, the four-state rules, the 3D timeline (GLB chunks, element mapping, the slider, the Revit bridge, performance), packaging and multi-user storage.

## Revit API used

`IExternalApplication` ribbon, `ExternalEvent` with `IExternalEventHandler`, document events (`DocumentOpened`, `DocumentSaving`, `DocumentSaved`, `DocumentSavingAs`, `DocumentSynchronizedWithCentral`, `DocumentChanged`), `FilteredElementCollector`, element geometry (solids and meshes), `BoundingBoxXYZ`, `View3D.SetSectionBox`, `Selection.SetElementIds`, `SaveAsOptions`, `ModelPathUtils`, `OpenAndActivateDocument` and `WorksharingUtils.CreateNewLocal`.

## Limits

- Built and deployed for Revit 2024 only.
- Parameter-only edits are not reported as changes.
- Not a replacement for Revit worksharing or a common data environment, and it does not merge models.
- A restore replaces the whole model file. Worksharing, links and ownership may still need a user's decision, so a restored model should be checked before it is accepted.
- History is kept on disk, so it needs free space and stable paths, and old versions are not cleaned up automatically.
- Some geometry falls back to a bounding box in the 3D view, and a very large full-model view takes longer to load.

## Third-party components

[Three.js](https://threejs.org/) r184 (MIT licence) and [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
