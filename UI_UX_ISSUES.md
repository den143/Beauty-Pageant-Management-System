# UI/UX Consistency Review

## Inconsistent Labels

1.  **Round Terminology:**
    - **Issue:** The Judge UI refers to "Preliminary Round" (hardcoded in `dashboards/judge/judge.html`), while the Scoring Module (`js/dashboards/event-manager/scoring-module.js`) uses "Prelim" for its internal categorization and leaderboard display.
    - **Location:** `dashboards/judge/judge.html`, `js/dashboards/event-manager/scoring-module.js`.
2.  **Scoring Method Naming:**
    - **Issue:** The competition setup uses "Judge + Audience" as a scoring method label, but the Round Overview tab in the Result Panel displays this as "Audience Voting: Enabled". Standardizing these labels would improve clarity.
    - **Location:** `js/dashboards/event-manager/competition-module.js`, `js/dashboards/event-manager/scoring-module.js`.

## Redundant Components

1.  **Results Display:**
    - **Issue:** The 'Round Results' and 'Leaderboard' tabs in the Event Manager Result Panel present very similar data. 'Round Results' is a filtered view of one round, while 'Leaderboard' is a summary of all major rounds.
    - **Suggestion:** These could be unified into a single "Results & Rankings" view with better filtering options to reduce cognitive load.
    - **Location:** `js/dashboards/event-manager/scoring-module.js`.

## Poor Information Hierarchy

1.  **Judge Dashboard Layout:**
    - **Issue:** The contestant list is a simple vertical stack. For events with many contestants, this requires significant scrolling. There is no quick navigation or filtering by "Scored" vs. "Pending" status.
    - **Location:** `dashboards/judge/judge.html`.
2.  **Event Setup Workflow:**
    - **Issue:** The process of defining Rounds, then Segments, then Criteria is spread across multiple modals and tabs. It's difficult for the Event Manager to see the entire pageant structure at a glance.
    - **Location:** `js/dashboards/event-manager/competition-module.js`.

## Missing States

1.  **Loading States:**
    - **Issue:** Although data is currently loaded from `localStorage`, there is no visual feedback (e.g., skeletons or spinners) when switching between modules or tabs. This will be critical when moving to an asynchronous API.
    - **Location:** System-wide.
2.  **Empty States:**
    - **Issue:** Some views (like the Award Winners modal) show a generic "No winners recorded" text, but others just show an empty table or list without context.
    - **Location:** `js/dashboards/event-manager/awards-module.js`, `js/dashboards/judge/judge.js`.
3.  **Error States:**
    - **Issue:** There is no UI feedback if data fails to save to `localStorage` or if the stored data is in an invalid format.
    - **Location:** System-wide.
