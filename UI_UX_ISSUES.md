# UI/UX Consistency Review

## Inconsistent Labels

1.  **Round Names:**
    *   `dashboards/judge/judge.html`: Uses "**Preliminary Round**" as a hardcoded title.
    *   `js/dashboards/event-manager/scoring-module.js`: Specifically looks for "**prelim**" in the name to categorize it.
    *   `dashboards/event-manager/result-panel.html`: The leaderboard column is labeled "**Prelim**".
2.  **Status Badges:**
    *   Across the system, status badges use classes like `approved`, `pending`, `rejected`. While consistent in styling, the text labels vary (e.g., 'Locked' vs 'Approved', 'Draft' vs 'Pending').

## Redundant Components

1.  **Results Display:** The "**Round Results**" and "**Leaderboard**" tabs in the Result Panel show overlapping data. "Round Results" shows rankings for a specific round, while "Leaderboard" shows an overview of all major rounds. They could be merged or better differentiated.
2.  **Scoring Overview:** The "**Overview**" tab in the Result Panel duplicates the "Round Progression" table which is also visible in the "Manage Rounds" section of the dashboard.

## Poor Information Hierarchy

1.  **Leaderboard Limitation:** The Leaderboard is designed to only show three rounds (Prelim, Semis, Final). If an event has more rounds or uses different naming conventions, the Leaderboard becomes incomplete or misleading.
2.  **Judges Panel:** The judge status view in the main dashboard provides very little information beyond "Active" or "Inactive". It lacks detail on which segments each judge has completed.

## Missing States

1.  **Loading States:** Most dynamic content loaded via `fetch` (like the dashboard sections) lacks a visible loading indicator, leading to a "flash of empty content".
2.  **Empty States:** While some tables have "No data" messages, several cards (like the Activity Feed and Upcoming Tasks) show empty boxes without clear guidance on how to populate them.
3.  **Error States:** If a `fetch` request fails to load an HTML fragment (e.g., `result-panel.html`), there is no error message or fallback UI displayed to the user.

## Hardcoded Data (UX Debt)

1.  **Contestant Names:**
    *   `dashboards/judge/judge.html`: Hardcoded names like Maria Santos, Ana Garcia.
    *   `dashboards/audience/audience.html`: Likely similar hardcoded list (needs dynamic loading from `localStorage`).
2.  **Judge Identifiers:** The Judge UI shows "**Judge 1**" as a static label instead of the actual logged-in user's name or ID.

## File Path References

- `dashboards/judge/judge.html`
- `dashboards/audience/audience.html`
- `js/dashboards/event-manager/scoring-module.js`
- `js/dashboards/event-manager/event-manager.js`
- `dashboards/event-manager/result-panel.html`
