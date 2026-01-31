# UI_UX_ISSUES.md - UI/UX Consistency Review

This report identifies UI/UX inconsistencies, redundant components, and areas for improvement within the BPMS frontend.

## Inconsistent Labels & Terminology

| Issue | Location(s) | Description |
| :--- | :--- | :--- |
| **Round Naming** | `dashboards/judge/judge.html` vs `js/dashboards/event-manager/scoring-module.js` | Judge UI uses "Preliminary Round" (hardcoded), while the Leaderboard logic specifically looks for "prelim", "semi", or "final" (case-insensitive) to categorize data. |
| **Action Buttons** | `dashboards/event-manager/manage-segments-and-criteria.html` | Some buttons use "Define Criteria" while others in similar contexts use "Add Row". Standardization to "Manage Criteria" is recommended. |
| **Status Badges** | Multiple | "Locked" status is sometimes shown with an `approved` CSS class, but the label varies between "Locked" and "Active" in different modules. |

## Redundant Components

*   **Result Panel Tabs**: The "Round Results" and "Leaderboard" tabs in `dashboards/event-manager/result-panel.html` display highly overlapping information (contestant rankings and scores).
*   **Segment Selection**: Both the "Breakdown" and "Round Results" tabs require selecting a round, but they use separate `<select>` elements that don't synchronize state.

## Information Hierarchy Issues

*   **Leaderboard Table**: The leaderboard table attempts to show Prelim, Semis, and Final scores all at once. If an event has more or fewer rounds, the table headers do not adapt, leading to empty or misleading columns.
*   **Mobile View (Judge Panel)**: The contestant cards in `dashboards/judge/judge.html` are quite large. On smaller mobile screens, only 2-3 contestants are visible at a time, requiring excessive scrolling.
*   **Result Panel Breakdown**: The "Breakdown" view provides a deep dive into criteria scores but lacks a high-level summary of the segment total relative to the overall round score.

## Missing States

| State | Location | Current Behavior |
| :--- | :--- | :--- |
| **Loading** | All Dashboards | Dynamic data from `localStorage` is injected instantly, but if moved to an API, the UI would lack loading spinners or skeletons. |
| **Empty** | `tab-leaderboard` | Shows "No data available" in a plain table row. Needs a more descriptive empty state with instructions (e.g., "Rounds must be locked to generate leaderboard"). |
| **Error** | Scoring Forms | Errors (like criteria not summing to 100) are shown as simple text labels. They lack prominent styling or toast notifications for better visibility. |

## Hardcoded Data (Critical Debt)

*   **`dashboards/judge/judge.html`**: Contains 5 hardcoded contestant cards with names like "Maria Santos".
*   **`dashboards/audience/audience.html`**: Contains 4 hardcoded candidate cards with Unsplash image URLs.
*   **`js/dashboards/judge/judge.js`**: `state.eventId` is hardcoded to `'default'`.

## UX Recommendations

1.  **Search/Filter**: Add a search bar to the contestant list in the Event Manager and Judge panels.
2.  **Navigation Breadcrumbs**: Add breadcrumbs (e.g., Event > Round > Segment) to help users keep track of their location in the hierarchy.
3.  **Real-time Validation**: As a judge moves a slider, the "Total" should update with a color-coded indicator if it's nearing a "perfect" score.
