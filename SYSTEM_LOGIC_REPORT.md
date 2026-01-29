# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are inferred:

*   **Competition Structure:** The pageant is structured hierarchically:
    *   **Rounds:** The highest level (e.g., Preliminary, Semi-Finals, Finals).
    *   **Segments:** Each round consists of one or more segments (e.g., Evening Gown, Swimsuit). The sum of segment weights within a round must equal 100%.
    *   **Criteria:** Each segment is judged based on a set of criteria (e.g., Poise, Confidence). The sum of criteria points within a segment must equal 100.
*   **Scoring:**
    *   Judges score contestants based on the defined criteria for each segment.
    *   The system supports two scoring methods: "Judge Only" and "Judge + Audience".
    *   The "Judge + Audience" method has a hardcoded weight of 80% for the judge's score and 20% for the audience's score.
*   **Advancement:**
    *   Contestants advance from one round to the next based on a "Top N" rule, where 'N' is a configurable number of top-scoring contestants.
*   **Data Persistence:** The application state, including competition structure, contestants, and scores, is persisted in the browser's `localStorage`. This allows data to be shared between the different user dashboards (Event Manager, Judge, etc.).
*   **Leaderboard:** The main leaderboard is designed to display scores for rounds specifically named "prelim", "semi", and "final".

## 2. Missing Rules & Logic

The following critical pieces of logic are missing from the system:

*   **Score Persistence from Judge Dashboard:** The most critical missing piece is that the Judge dashboard **does not save scores to `localStorage`**. The `saveScore` function in `js/dashboards/judge/judge.js` only logs the scores to the console. This breaks the entire data flow, as the Scoring and Results modules have no data to process.
*   **Audience Voting Mechanism:** While the UI allows for an "Audience" role and a "Judge + Audience" scoring method, there is no implementation for collecting or tallying audience votes.
*   **Score Aggregation and Calculation:** The `scoring-module.js` is responsible for *displaying* scores, but the logic for *calculating* the aggregated scores (e.g., applying weights, combining judge and audience scores) is not present in the codebase.
*   **Tie-Breaking Mechanism:** There is no defined logic for handling ties in scores. This will lead to ambiguity in ranking and advancement.
*   **Final Winner Determination:** The system lacks the logic to determine the final, overall winner of the pageant.

## 3. Conflicting UI Behaviors

The UI implies the existence of functionality that is not implemented, leading to a confusing user experience:

*   **"Judge + Audience" Scoring:** The Event Manager can select this option, but it has no effect on the actual score calculation since the audience voting mechanism is missing.
*   **Leaderboard and Results:** The UI for the leaderboard and round results is present, but it will never display any data because the scores are not being saved.

## 4. Questions for the Developer

1.  **Score Submission:** Was the intention for the `saveScore` function in `judge.js` to save the scores to `localStorage`? If so, what is the intended data structure for the saved scores?
2.  **Audience Voting:** How is the audience voting intended to work? Will it be a simple vote count, a rating system, or something else?
3.  **Score Calculation:** Where should the score aggregation and calculation logic reside? Should it be in the `scoring-module.js` or a new, dedicated module?
4.  **Tie-Breaking:** What is the desired method for breaking ties (e.g., highest score in a specific segment, judge's preference)?
5.  **Final Winner:** How should the final winner be determined? Is it based on the final round's score, or a cumulative score from all rounds?