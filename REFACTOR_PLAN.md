# REFACTOR_PLAN.md - Frontend Refactoring Proposal

This document outlines a plan to modularize the BPMS frontend, improve maintainability, and reduce technical debt without altering core functionality.

## 1. Component Extraction (UI)

Current UI components are duplicated across multiple HTML files. These should be extracted into reusable templates or JavaScript-driven components.

### Suggested Components:
*   **`StatusBadge`**: A unified component to handle "Pending", "Approved", "Locked", and "Rejected" states.
    *   *Source Files*: `competition-module.js`, `scoring-module.js`.
*   **`DataTable`**: A standard table wrapper with built-in "Empty State" and "Loading" support.
    *   *Source Files*: `result-panel.html`, `manage-rounds.html`.
*   **`ModalController`**: A shared utility for opening/closing modals, handling overlays, and trapping focus.
    *   *Source Files*: `competition-module.js`, `judge.js`.

## 2. Shared Business Logic (Core)

Logic for score calculation and data access is currently scattered.

### `js/core/scoring-engine.js`:
*   Extract the weighted score calculation logic from `competition-module.js` and `scoring-module.js`.
*   Implement a standard `calculateRoundTotal(contestantId, roundId)` function.

### `js/core/storage-manager.js`:
*   Standardize `localStorage` key generation.
*   Centralize prefix management (`bpms_`).
*   Implement data migration/validation to ensure consistency between versions.

## 3. Naming & Folder Standardization

### Current Structure:
```
js/dashboards/event-manager/
js/dashboards/judge/
dashboards/event-manager/
dashboards/judge/
```

### Proposed Structure (Feature-Based):
```
src/
  components/           # Reusable UI components (JS/CSS)
    badge/
    table/
    modal/
  core/                 # Shared business logic
    scoring/
    storage/
  modules/              # Role-based dashboards
    event-manager/
      event-manager.js
      event-manager.html
    judge/
      judge.js
      judge.html
```

## 4. File-by-File Refactor Suggestions

| File | Action |
| :--- | :--- |
| `js/dashboards/judge/judge.js` | **Implement Persistence**: Update `saveScore()` to write to `bpms_judge_segment_scores_`. |
| `js/dashboards/event-manager/scoring-module.js` | **Dynamic Leaderboard**: Refactor `categorizeRounds()` to use the `order` property instead of hardcoded names like "prelim". |
| `dashboards/judge/judge.html` | **Template Extraction**: Replace hardcoded cards with a container that `judge.js` populates dynamically. |
| `js/main.js` | **Route Guarding**: Centralize authentication checks to prevent direct access to dashboard URLs without a session. |

## 5. Implementation Strategy

1.  **Phase 1**: Create `js/core/` and move `localStorage` logic to `storage-manager.js`.
2.  **Phase 2**: Refactor `judge.js` to use dynamic data and persist scores.
3.  **Phase 3**: Extract UI components (Badges, Tables) into a shared CSS/JS module.
4.  **Phase 4**: Update `scoring-module.js` to use the shared `scoring-engine.js`.
