# Refactor Proposal (No Code Changes)

## Component Extraction Opportunities

### UI Components
- **Status Badges**: Create a shared CSS/JS utility for rendering status badges (e.g., `.status-badge.approved`, `.status-badge.pending`). Currently, these are manually constructed in multiple modules (`competition-module.js`, `scoring-module.js`).
- **Data Tables**: Standardize the `data-table` class and its row actions. A shared component could handle empty states, pagination (if needed later), and consistent action button styling.
- **Modal Controller**: Extract a generic modal controller to handle opening, closing, and focus management (ARIA accessibility). The logic is currently repeated across `main.js`, `competition-module.js`, and `user-management-module.js`.

### Logic Modules
- **Data Persistence (Storage Helper)**: Create a `StorageHelper` module to centralize all `localStorage` interactions. This would prevent key naming collisions and provide a single place to handle JSON parsing/error handling.
- **Scoring Engine**: Move the calculation of scores (summing criteria, applying weights) into a standalone `ScoringEngine` module. This logic is currently split and sometimes duplicated between the Judge panel and the Event Manager's Result Panel.

## Naming Standardization

### localStorage Keys
- Adopt a strict prefixing convention: `bpms_<module>_<entity>_<id>`.
- Examples:
    - `bpms_rounds_<eventId>`
    - `bpms_segments_<eventId>_<roundId>`
    - `bpms_scores_<eventId>_<roundId>_<contestantId>`

### CSS Classes
- Use BEM (Block Element Modifier) for dashboard components to avoid style leaks.
- Standardize utility classes for margins, padding, and text alignment across all dashboard-specific CSS files.

## Folder Restructuring

- **Shared JS**: Move common modules (StorageHelper, ModalController) into a `js/shared/` directory.
- **View Templates**: Consider moving HTML fragments for dashboard views into a dedicated `templates/` folder to clarify they are not standalone pages.

## File-by-File Change Suggestions

### `js/dashboards/event-manager/competition-module.js`
- Replace direct `localStorage.getItem` calls with `StorageHelper.get()`.
- Outsource table row rendering to a `TableComponent`.

### `js/dashboards/judge/judge.js`
- Implementation of score persistence using the proposed `StorageHelper`.
- Remove hardcoded contestant data and fetch from `localStorage`.

### `js/dashboards/event-manager/scoring-module.js`
- Use a shared `ScoreCalculator` utility to ensure consistency between real-time judging and the results panel.
- Consolidate redundant tabs into a more unified view.
