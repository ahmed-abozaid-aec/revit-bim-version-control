# BIM Version Control

**C# and Revit API · WPF interfaces and ExternalEvent dispatch · Background processing**

## Overview

A Revit model-versioning graduation project combining model data capture, file-based history and desktop change-review workflows.

## Team Context

ITI graduation project developed by a team of three engineers. Ahmed Abozaid was a team contributor; the features below describe the combined team implementation rather than individual ownership of every component.

## What It Does

- Captures element data from Revit and processes structured state and change information outside the host.
- Stores model-scoped versions, history, backup requests and Inbox records.
- Provides WPF change filtering, version comparison, restore preview and recovery workflows.
- Includes 3D review/marker actions, selected-change IFC workflows and Power BI export preparation.
- Presents a timeline through WebView2 using local viewer assets.

## How It Works

1. Capture or process the current model data and stored records.
2. Review changes and compare available versions in the desktop interface.
3. Preview a supported recovery operation before requesting a model-changing action.

## Technical Highlights

- C# and Revit API
- WPF interfaces and ExternalEvent dispatch
- Background processing
- File-based contracts and storage
- WebView2 timeline

## Scope and Limitations

- Recovery depends on the stored data and supported element/parameter operations; not every element can be reconstructed.
- The application is not a replacement for Revit worksharing or a conflict-free model-merging system.
- Some UI actions, including saving a reusable spatial-filter library, remain future features.

**Model or data impact:** Data capture and comparison read model data and write external records. Explicit recovery and review actions can modify model elements or views.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
