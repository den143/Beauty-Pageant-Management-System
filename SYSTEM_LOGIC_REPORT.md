# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the existing codebase, the following system rules are inferred:

*   **Competition Structure:** The pageant is organized hierarchically, with **Rounds** containing one or more **Segments**, and each Segment containing multiple **Criteria**.
*   **Weight and Point Distribution:**
    *   The sum of all Segment `percent` values within a single Round must equal exactly 100%.
    *   The sum of all Criteria `points` within a single Segment must equal exactly 100.
*   **Contestant Advancement:** The progression of contestants from one round to the next is determined by a "Top N" rule, where 'N' is a configurable number of top-scoring contestants who advance.
*   **Scoring Method:**
    *   The primary scoring method is performed by judges.
    *   An optional "Judge + Audience" scoring method can be enabled. When active, the UI suggests a hardcoded weight of 80% for the judge's score and 20% for the audience's score.
*   **Data Storage:** The application uses `localStorage` as its primary data store to share state between different user dashboards (Event Manager, Judge, etc.). Data is scoped by an `eventId`.

## 2. Missing Rules

The following critical logic is missing from the system, preventing it from functioning as intended:

*   **Score Persistence:** The Judge dashboard (`js/dashboards/judge/judge.js`) captures score inputs from judges, but the `saveScore` function only logs these scores to the console. The scores are **never saved to `localStorage`**, breaking the data flow to the rest of the application.
*   **Score Aggregation and Calculation:** There is no logic to process the raw scores from judges. The system lacks the implementation to:
    1.  Aggregate scores for each criterion.
    2.  Calculate a weighted total score for each segment.
    3.  Calculate a weighted total score for each round.
    The `scoring-module.js` expects a `totalScore` for each contestant, but the calculation for this value is completely absent.
*   **Audience Voting Mechanism:** While the UI allows enabling audience voting, there is no corresponding implementation to:
    1.  Collect votes from the audience dashboard.
    2.  Incorporate audience scores into the contestants' total scores.
*   **Tie-Breaking Logic:** The system has no defined mechanism to resolve ties between contestants. This will lead to ambiguity in ranking and non-deterministic advancements.
*   **Final Winner Determination:** The process for identifying the overall pageant winner is undefined. It's unclear if it's based on the final round's score or a cumulative total.

## 3. Conflicting UI Behaviors

There are several instances where the UI implies functionality that doesn't exist:

*   **Misleading "Saved!" Confirmation:** The Judge dashboard displays a "Saved!" confirmation after a judge submits a score. This is misleading, as the data is not persisted and is immediately lost.
*   **Non-Functional Results Panel:** The Event Manager's "Result Panel" and "Leaderboard" UIs suggest that scores are being tracked and aggregated. However, these panels will always remain empty because the scoring data is never saved or processed.
*   **Hardcoded Leaderboard Columns:** The leaderboard is specifically designed to display scores for rounds named "prelim," "semi," and "final." This suggests a rigid structure that may not align with user-defined round names and is non-functional regardless.

## 4. Questions for the Developer

To ensure the system is built to meet its requirements, the following questions need to be answered:

1.  **Data Flow:** What is the intended data flow for scores from the Judge's dashboard? Should individual judge scores be stored, or should they be aggregated immediately?
2.  **Score Calculation:** What are the precise formulas for:
    *   Aggregating criteria scores into a segment score?
    *   Aggregating segment scores into a round score?
    *   Combining judge and audience scores?
3.  **Tie-Breaking:** What is the desired tie-breaking rule if two or more contestants have the same score? (e.g., highest score in a specific segment, judge's preference, etc.)
4.  **Final Winner:** How is the overall winner determined? Is it based on the final round's score alone, or a cumulative score from all rounds?
5.  **Audience Voting:** How are audience votes collected and calculated? Is it a simple vote count, a rating, or something else?