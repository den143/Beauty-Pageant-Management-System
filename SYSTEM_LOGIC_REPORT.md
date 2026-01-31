# SYSTEM_LOGIC_REPORT.md - Frontend Logic Audit

This report outlines the implied system rules, missing logic, and inconsistencies identified within the Beauty Pageant Management System (BPMS) frontend codebase.

## Assumed Rules

### 1. Pageant Hierarchy
The system follows a strict hierarchical structure:
*   **Event**: The top-level container.
*   **Round**: A major stage of the competition (e.g., Preliminary, Semi-final, Final).
*   **Segment**: A specific category within a round (e.g., Evening Gown, Swimsuit, Q&A).
*   **Criteria**: Specific scoring items within a segment (e.g., Poise, Confidence, Intelligence).

### 2. Scoring & Weighting
*   **Segment Weights**: The sum of all active segments' percentages within a single round must equal **100%**.
*   **Criteria Points**: The sum of all criteria points within a segment must equal **100**.
*   **Weighted Scoring**:
    *   **Segment Score** = Sum of points awarded for each criterion.
    *   **Weighted Segment Score** = Segment Score × (Segment Percentage / 100).
    *   **Round Total Score** = Sum of all Weighted Segment Scores.
*   **Scoring Methods**:
    *   **Judge only**: 100% of the score comes from judges.
    *   **Judge + Audience**: Hardcoded to 80% Judge weight and 20% Audience weight (`js/dashboards/event-manager/competition-module.js`).

### 3. Round Progression & Advancement
*   **Status Workflow**: Rounds start as `Draft` and must be `Locked` to enable scoring.
*   **Advancement Rules**:
    *   **Top N**: A specific number of contestants with the highest scores advance to the next round.
    *   **Final (1)**: Only one winner is selected (typically the last round).
*   **Ordering**: Rounds are processed sequentially based on an `order` property.

### 4. Data Persistence
The application uses `localStorage` for all state management, using keys prefixed with `bpms_`. Data is often scoped by event ID (e.g., `bpms_rounds_<eventId>`).

---

## Missing Rules

1.  **Tie-breaking Mechanism**: There is no logic defined for handling tied scores in rankings or advancements.
2.  **Audience Vote Integration**: While a "Judge + Audience" method exists, there is no mechanism to collect, aggregate, or import audience votes into the scoring engine.
3.  **Overall Pageant Winner**: The logic for determining the final winner across multiple rounds (if applicable) is not explicitly defined beyond the "Final" round results.
4.  **Judge Normalization**: No logic exists to normalize scores between different judges (e.g., handling "tough" vs "easy" graders).

---

## Conflicting UI Behaviors

1.  **Static vs. Dynamic Contestants**:
    *   The **Event Manager** dashboard manages contestants dynamically via `localStorage`.
    *   The **Judge** and **Audience** dashboards contain hardcoded contestant names (e.g., Maria Santos, Ana Garcia) in their HTML, ignoring the dynamic data.
2.  **Leaderboard Round Naming**:
    *   The Leaderboard module (`js/dashboards/event-manager/scoring-module.js`) uses hardcoded string matching (`prelim`, `semi`, `final`) to categorize rounds for display. If a user names rounds differently (e.g., "Round 1"), the leaderboard may fail to display data correctly.
3.  **Score Persistence Gap**:
    *   The **Judge Dashboard** (`js/dashboards/judge/judge.js`) calculates scores in the UI and logs them to the console but does **not** save them to `localStorage`, making it impossible for the Result Panel to display actual judge input.

---

## Questions for the Developer

1.  How should ties be handled in the Top N advancement?
2.  Is there a plan to implement a "Live" audience voting portal that updates `localStorage` in real-time?
3.  Should the "Judge + Audience" weights (80/20) be configurable per round/segment?
4.  How should the system handle rounds where only a subset of judges is assigned?
