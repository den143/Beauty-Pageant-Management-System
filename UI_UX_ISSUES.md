# UI/UX Consistency Review - BPMS

## 1. Inconsistent Labels & Naming

- **Round Naming**:
    - The Judge UI refers to rounds as "Round 1", "Round 2", etc., in some labels, while the Event Manager and Result Panel use descriptive names like "Preliminary Round" or "Prelim".
    - **Path**: `dashboards/judge/judge.html` vs `js/dashboards/event-manager/scoring-module.js`.
- **Status Badges**:
    - The label "Approved" (CSS class `.approved`) is used for multiple semantically different states: "Locked", "Active", "Confirmed", and "Awarded".
    - The label "Pending" (CSS class `.pending`) is used for "Draft", "Rescheduled", and "0/5 Complete".
    - **Path**: `css/style.css` (status-badge classes) and throughout dashboard JS modules.
- **Scoring Weight Labels**:
    - In the Segment modal, it's called "Scoring Method", but in the Round modal, it's implied via "Audience Voting" checkbox.

## 2. Redundant Components

- **Results vs. Leaderboard**:
    - The "Round Results" tab and "Leaderboard" tab in the Result Panel display nearly identical information (Contestant name, Score, Status). The Leaderboard simply aggregates the three "core" rounds.
    - **Path**: `js/dashboards/event-manager/scoring-module.js`.
- **Search Bars**:
    - Search bars are implemented independently in almost every module (Contestant, Judge, Award, Activity) with slight variations in styling and behavior.

## 3. Poor Information Hierarchy

- **Result Panel Navigation**:
    - With five tabs (Overview, Round Results, Leaderboard, Breakdown, Export), the most "critical" information (the current rankings) is buried at the same level as detailed "Breakdown" and "Export" functions.
    - **Path**: `dashboards/event-manager/result-panel.html`.
- **Judge Scoring Modal**:
    - The total score is displayed at the top, but the "Weight" of the segment (which determines the score's actual impact) is small and less prominent.
    - **Path**: `dashboards/judge/judge.html`.

## 4. Missing UI States

- **Loading States**:
    - When switching between dashboard views (which uses `fetch` to load HTML fragments), there is no "loading" indicator. On slower connections, the UI appears unresponsive until the fragment is injected.
    - **Path**: `js/dashboards/event-manager/event-manager.js` (`renderRegisterContestantView`, etc.).
- **Empty States**:
    - Many empty states (e.g., "No segments yet") are simple text divs. They lack visual cues (icons or "Add" call-to-action buttons) to guide the user.
    - **Path**: `js/dashboards/event-manager/competition-module.js`.
- **Error States**:
    - Form validation errors are inconsistent. Some use `alert()`, some use red text, and some use `classList.add('invalid')` without clear messaging.

## 5. Mobile Responsiveness Issues

- **Data Tables**:
    - The wide `data-table` used for Rounds, Segments, and Results will likely overflow on mobile devices without a scroll container or card-based fallback.
    - **Path**: `css/style.css`.
