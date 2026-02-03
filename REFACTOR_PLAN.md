# REFACTOR_PLAN

## Overview
This plan outlines a strategy for modularizing the BPMS frontend codebase to improve maintainability, reduce redundancy, and prepare for future backend integration.

## 1. Component Extraction (UI)

### Standardized Status Badges
Extract status badge generation into a reusable utility function.
- **Current State:** Hardcoded HTML strings or manual class toggling in `competition-module.js`, `scoring-module.js`, and `event-manager.js`.
- **Target:** `UIUtils.createStatusBadge(status)` which returns a standardized DOM element or HTML string.

### Modal Controller
Create a shared Modal Controller to handle common logic for overlays, close buttons, and ARIA attributes.
- **Current State:** Each module (`CompetitionModule`, `EventManagerDashboard`) implements its own modal open/close/overlay logic.
- **Target:** `UIUtils.toggleModal(modalId, show, options)` to centralize behaviors like scroll-locking and focus management.

### Data Table Generator
Standardize the rendering of data tables (Rounds, Segments, Organizers).
- **Current State:** Manual `map()` and template literals for table rows in every module.
- **Target:** A shared `DataTable` component that accepts column definitions and data arrays.

## 2. Naming Standardization

### localStorage Keys
Standardize all `localStorage` keys to use a consistent prefix and scoping pattern.
- **Proposed Pattern:** `bpms_<resource>_<eventId>_<subResourceId>`
- **Example Changes:**
  - `bpms_contestants` -> `bpms_contestants_<eventId>` (to allow multiple events)
  - Ensure all segment/criteria keys follow the same hierarchy.

### Event Names
Standardize internal event naming for custom events (if implemented) or callback patterns to ensure consistent communication between modules.

## 3. Architecture & Data Flow

### Central Data Manager (`js/core/data-manager.js`)
Introduce a central `DataManager` class to handle all interactions with `localStorage`.
- **Benefits:**
  - Provides a single source of truth.
  - Easier to swap `localStorage` for an API/Database later.
  - Can implement basic data validation and default values.
  - Handles the complex key generation logic in one place.

### Routing & View Management
Refine the SPA architecture in `event-manager.js`.
- **Proposal:** Instead of raw `fetch()` calls inside the dashboard object, create a `ViewLoader` utility that handles loading, caching, and error handling for HTML fragments.

## 4. Folder Restructuring

```text
js/
  core/
    data-manager.js     (New: Central data logic)
    view-loader.js      (New: UI fragment loading)
    ui-utils.js         (New: Shared UI components)
  dashboards/
    event-manager/
      modules/          (Move sub-modules here)
        competition.js
        scoring.js
        ...
    judge/
    audience/
  main.js
```

## 5. File-by-File Change Suggestions

- **`js/dashboards/event-manager/event-manager.js`**: Delegate view loading to `ViewLoader` and data access to `DataManager`.
- **`js/dashboards/judge/judge.js`**: Replace hardcoded contestant logic with a call to `DataManager.getContestants(eventId)`.
- **`js/dashboards/event-manager/competition-module.js`**: Use `UIUtils` for modal and badge management.
