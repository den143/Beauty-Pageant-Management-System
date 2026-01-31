# REFACTOR PROPOSAL - Architectural Clean-up

**Date:** Weekly Proposal
**Scope:** Frontend Codebase Refactoring (No direct code changes)

## 1. Component Extraction Opportunities

The current architecture duplicates many UI elements in raw HTML or template strings. I propose extracting the following into a shared `UIComponent` library:

- **Status Badge Component:** A single function `renderStatusBadge(status, type)` to handle consistent CSS classes (`approved`, `pending`, `rejected`) and labels.
- **Data Table Module:** A reusable table generator that handles sorting, filtering, and empty states automatically.
- **Modal Controller:** A unified service to handle opening, closing, and ARIA attributes for all modals, replacing the fragmented logic in each dashboard.

## 2. Naming Standardization

- **Storage Keys:** Standardize all `localStorage` keys to use a consistent prefix and schema:
  - Current: `bpms_rounds_`, `bpms_active_event`, `bpms_session`.
  - Proposed: `bpms.v1.event.{id}.rounds`, `bpms.v1.auth.session`.
- **Variable Casing:** Move towards strictly `camelCase` for JavaScript variables and `snake_case` for data objects (to mirror potential backend JSON). Currently, `active_event` and `activeEvent` are used interchangeably.

## 3. Folder Restructuring

I propose reorganizing the `js/` directory to separate core logic from UI controllers:

```text
js/
├── core/
│   ├── storage.js      (Data persistence & retrieval)
│   ├── auth.js         (Authentication logic)
│   └── scoring.js      (The aggregate math engine)
├── ui/
│   ├── components/     (Badges, Tables, Modals)
│   └── notifications.js (Toast/Error messages)
└── dashboards/
    ├── event-manager/  (Dashboard-specific controllers)
    └── judge/
```

## 4. File-by-File Change Suggestions

### `js/main.js`
- **Current:** Handles both auth logic and DOM manipulation for the landing page.
- **Refactor:** Extract `authenticateUser` and `demoAccounts` into `core/auth.js`.

### `js/dashboards/event-manager/scoring-module.js`
- **Current:** Contains both the math for leaderboard aggregation and the DOM logic for rendering tabs.
- **Refactor:** Move score calculation logic into `core/scoring.js` so it can be reused by the Judge and Audience panels without duplication.

### `dashboards/judge/judge.html`
- **Current:** Contains hardcoded contestant cards.
- **Refactor:** Clear the `contestant-list-container` and use a `renderContestantCard()` function in `judge.js` to build the list dynamically from `localStorage`.

### `js/dashboards/judge/judge.js`
- **Current:** Logs scores to `console.log`.
- **Refactor:** Implement `storage.js` to save scores using a unique key: `bpms_scores_{eventId}_{judgeId}_{contestantId}_{segmentId}`.
