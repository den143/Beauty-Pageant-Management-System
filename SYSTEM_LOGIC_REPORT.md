# SYSTEM_LOGIC_REPORT.md

This report outlines the inferred system rules, identifies missing logic and inconsistencies, and raises questions for the developer based on an analysis of the frontend codebase.

## 1. Assumed Rules

These are the rules that the system appears to follow based on the existing code.

*   **Competition Structure:** The competition is organized hierarchically:
    *   **Rounds:** The main stages of the competition (e.g., Preliminary, Semi-Finals, Finals).
    *   **Segments:** Sub-sections within a round (e.g., Evening Gown, Swimsuit). Segments within a round must have their percentage weights sum to 100%.
    *   **Criteria:** Specific items to be scored within a segment (e.g., Poise, Confidence). Criteria within a segment must have their points sum to 100.
*   **Scoring:**
    *   Scores are captured at the criteria level.
    *   The total score for a segment is the sum of the points awarded for its criteria.
    *   The total score for a round is a weighted average of its segment scores.
*   **Contestant Advancement:**
    *   Contestants advance from one round to the next based on a "Top N" rule, where 'N' is a configurable number of top-scoring contestants.
*   **Data Persistence:**
    *   The application uses the browser's `localStorage` to store all data, including competition structure, contestants, and scores. Data is prefixed with `bpms_`.
*   **Round Locking:**
    *   An Event Manager can "lock" a round, which seems to signify that the round is complete and its results are final.

## 2. Missing Rules & Logic

This section details critical logic that is either completely absent or not fully implemented.

*   **Score Persistence from Judge Dashboard:**
    *   **Observation:** The `saveScore` function in `js/dashboards/judge/judge.js` only logs the captured scores to the console. It **does not** save the scores to `localStorage`.
    *   **Impact:** This is a critical break in the data flow. The Scoring & Results module in the Event Manager dashboard has no data to process, making it impossible to calculate round results or leaderboards.
*   **Audience Voting Implementation:**
    *   **Observation:** The UI in the Event Manager dashboard allows selecting a "Judge + Audience" scoring method for a segment, with a hardcoded 80% judge and 20% audience weighting. However, there is no corresponding logic to capture, store, or aggregate audience votes. The "Audience" user role exists but has no voting functionality.
    *   **Impact:** The "Judge + Audience" feature is currently non-functional.
*   **Tie-Breaking Mechanism:**
    *   **Observation:** There is no defined logic for handling ties in scores. If two contestants have the same score, their ranking is ambiguous, which could affect the "Top N" advancement rule.
    *   **Impact:** The system cannot deterministically select which contestants should advance in the event of a tie, leading to potential fairness issues.
*   **Final Winner Calculation:**
    *   **Observation:** The system calculates scores for each round, but there is no clear logic to determine the overall winner of the pageant. It is unclear how scores from different rounds (e.g., preliminary, semi-finals, finals) are combined to produce a final ranking.
    *   **Impact:** The ultimate goal of the pageant—crowning a winner—is not implemented.

## 3. Conflicting UI Behaviors & Inconsistencies

This section highlights areas where the UI suggests functionality that doesn't exist or where behavior is inconsistent.

*   **"Judge + Audience" Scoring Option:**
    *   **Observation:** The UI allows an Event Manager to select "Judge + Audience" as a scoring method, implying this functionality exists.
    *   **Conflict:** As mentioned in the "Missing Rules" section, the backend logic to support this feature is absent.
*   **Hardcoded Round Names in Leaderboard:**
    *   **Observation:** The leaderboard logic in `js/dashboards/event-manager/scoring-module.js` (specifically, the `categorizeRounds` function) is hardcoded to look for rounds with names containing "prelim," "semi," and "final."
    *   **Conflict:** This implementation is not flexible. If an Event Manager creates rounds with different names (e.g., "Round 1," "Quarter-Finals"), the leaderboard will not display their scores correctly.

## 4. Questions for the Developer

1.  **Tie-Breaking:** What is the desired method for resolving ties? (e.g., higher score in a specific segment, judge's discretion, etc.)
2.  **Final Winner Calculation:** How should the overall pageant winner be determined? Should scores from all rounds be averaged, or does only the final round score matter?
3.  **Audience Voting:** What is the intended workflow for audience voting? How are audience members authenticated, and how are their votes collected and tallied?
4.  **Leaderboard Flexibility:** Should the leaderboard be updated to dynamically display all rounds, rather than relying on hardcoded names like "prelim," "semi," and "final"?
5.  **Score Aggregation:** How are scores from multiple judges aggregated for a single contestant in a segment? (e.g., average, sum, etc.) The current implementation seems to imply a single, aggregated score, but the process for creating that aggregation is missing.
