# UI/UX Consistency Review

## Inconsistent Labels
- **Round Naming**:
    - Event Manager: "Prelim", "Semi", "Final" (used for logic mapping).
    - Judge Dashboard: "Preliminary Round" (hardcoded in HTML).
    - Result Panel: "Prelim" in table headers, but "Preliminary" in dropdowns.
- **Action Buttons**: Some buttons use "Save" while others use "Submit" for similar persistence actions.

## Redundant Components
- **Round Results vs. Leaderboard**: The "Round Results" tab and "Leaderboard" tab in the `Result Panel` show overlapping information. The Leaderboard could be a summary view of all rounds, while Round Results focuses on a specific round, but currently, they feel redundant.
- **Navigation**: "Manage Segments" and "Manage Rounds" are separate menu items, but segments are tightly coupled to rounds, potentially causing unnecessary navigation back and forth.

## Poor Information Hierarchy
- **Result Panel**: The panel uses multiple tabs (Overview, Round Results, Leaderboard, Breakdown, Export). Some of these (like Overview and Leaderboard) could be combined to provide a more holistic view.
- **Judge Modal**: The scoring modal for judges is quite long if there are many criteria, lacking a clear summary or visual progress of total score during input.

## Missing States
- **Loading States**: No visual feedback when switching between dashboard views or when data is being "saved" (even if to `localStorage`).
- **Empty States**: Some modules (like Activities) show an empty table or a simple "No data" text, but lack a clear call-to-action (CTA) to create the first item.
- **Error States**: Form validation errors are present in some places (Event Creation) but missing in others (Criteria definition often allows invalid totals before submission).

## File Path References
- `dashboards/judge/judge.html`: Hardcoded contestant data.
- `js/dashboards/event-manager/scoring-module.js`: Redundant tab views.
- `js/dashboards/event-manager/competition-module.js`: Inconsistent label usage for rounds.
