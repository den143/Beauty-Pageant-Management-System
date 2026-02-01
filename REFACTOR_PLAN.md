# Refactor Proposal - BPMS (No Code Changes)

## 1. Component Extraction Opportunities

### UI Components
- **Status Badge System**: Extract status badge generation into a shared utility function.
    - *Current*: Hardcoded in every `render` function across multiple files.
    - *Proposed*: `UI.createStatusBadge(status, type)` in a `js/shared/ui.js`.
- **Data Table Engine**: Standardize how tables are rendered, including search and sort logic.
    - *Current*: Custom filter/sort logic in `contestant-module.js`, `judge-module.js`, `awards-module.js`.
    - *Proposed*: A generic `DataTable` component that accepts data and column definitions.
- **Modal Controller**: Create a standardized modal handler for open/close and overlay clicks.
    - *Current*: Repetitive event listeners in every module.

### Business Logic Components
- **Scoring Engine**: Move all math (percentage calculations, aggregations, tie-breaking) into a dedicated module.
    - *Current*: Scattered across `scoring-module.js` and `judge.js`.
    - *Proposed*: `js/core/scoring-engine.js`.
- **Storage Wrapper**: Create a wrapper for `localStorage` that handles key prefixing and JSON parsing/stringifying safely.
    - *Current*: Manual `localStorage.getItem` and `JSON.parse` everywhere.
    - *Proposed*: `js/core/storage.js`.

## 2. Naming Standardization

- **LocalStorage Keys**: Standardize on `bpms_<event_id>_<entity>`.
    - *Current*: `bpms_rounds_<id>` vs `bpms_contestants` (some are event-scoped, some are not).
- **CSS Class Names**: Move from role-specific classes to utility-first or component-based naming (e.g., `.judge-avatar` vs `.avatar`).

## 3. Folder Restructuring

```text
js/
├── core/               # Shared business logic
│   ├── scoring-engine.js
│   ├── storage.js
│   └── auth.js
├── shared/             # Shared UI components & utilities
│   ├── ui-utils.js
│   └── constants.js
├── dashboards/         # Role-specific controllers
│   ├── event-manager/
│   ├── judge/
│   ├── contestant/
│   └── audience/
└── main.js             # Entry point
```

## 4. File-by-File Change Suggestions

- **`js/main.js`**: Extract `demoAccounts` and `roleMap` into `constants.js`.
- **`js/dashboards/event-manager/event-manager.js`**: Move `fetch` logic for view loading into a `Router` utility.
- **`js/dashboards/judge/judge.js`**: Implement actual persistence to `localStorage` using the new `Storage Wrapper`.
- **`js/dashboards/event-manager/scoring-module.js`**: Decouple the UI rendering from the data calculation logic by calling `ScoringEngine`.

---
*Note: This plan proposes architectural improvements for future development and backend integration.*
