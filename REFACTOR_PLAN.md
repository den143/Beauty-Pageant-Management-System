# Refactor Proposal - BPMS

## Core Architecture Improvements

### 1. Centralized Storage Manager
Currently, `localStorage` keys are hardcoded and concatenated with strings throughout multiple files (e.g., `bpms_rounds_`, `bpms_segments_`).
- **Proposal**: Create `js/core/storage.js` to handle all interactions with `localStorage`.
- **Benefits**: Prevents key collisions, provides a single point for data migration/validation, and simplifies the code.

### 2. Standardized UI Components
Several UI patterns (Status Badges, Data Tables, Modals) are replicated across modules with slightly different HTML/CSS.
- **Proposal**:
  - Extract a `UI` namespace with methods like `UI.createBadge(status)`, `UI.renderTable(container, config, data)`.
  - Adopt a BEM (Block Element Modifier) naming convention for CSS to improve encapsulation.

### 3. State Management Consistency
Modules currently use a mix of `this.state` and global application objects.
- **Proposal**: Implement a consistent `init(initialState)` and `setState(newState)` pattern for all modules to make data flow more predictable.

---

## File-by-File Refactoring Suggestions

### `js/main.js`
- **Extract Auth Logic**: Move `demoAccounts` and authentication methods to `js/core/auth.js`.
- **Cleanup DOM Cache**: Use a more robust selector pattern or a dedicated `View` manager to handle UI updates.

### `js/dashboards/event-manager/event-manager.js`
- **Modularize Dashboard Views**: Instead of using `fetch` to load HTML fragments inside the JS file, use a dedicated `Router` or `ViewManager` to handle dashboard navigation.
- **Decouple Data Loading**: Move `loadMockDashboardData` to a dedicated `DataService`.

### `js/dashboards/event-manager/scoring-module.js`
- **Logic Extraction**: Move the score aggregation and leaderboard calculation logic out of the UI module and into a `ScoringService`.
- **Componentize Tabs**: Refactor the tab switching logic into a reusable `TabController`.

### `js/dashboards/judge/judge.js`
- **Persistence Layer**: Implement actual `localStorage` saving in the `saveScore` function using the proposed `StorageManager`.
- **Dynamic Rendering**: Replace hardcoded HTML contestant cards with a dynamic rendering loop that pulls from `bpms_contestants`.

---

## Proposed Folder Structure
```text
/js
  /core
    storage.js     # LocalStorage wrappers
    auth.js        # Authentication & Session
    utils.js       # Date formatting, string helpers
  /components
    badge.js       # Status badge component
    table.js       # Generic data table
    modal.js       # Standardized modal controller
  /services
    scoring.js     # Score calculation logic
    competition.js # Rules for rounds/advancement
  /dashboards
    /event-manager
    /judge
    /audience
  main.js          # Entry point
```

## Implementation Strategy
1. **Phase 1**: Infrastructure (Storage & Auth Managers).
2. **Phase 2**: UI Standardization (Badges & Tables).
3. **Phase 3**: Logic Decoupling (Scoring & Competition Services).
4. **Phase 4**: Dashboard Refactoring (Applying new patterns).
