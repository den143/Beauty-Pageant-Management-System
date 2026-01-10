# SYSTEM_LOGIC_REPORT.md

This report outlines the inferred system logic, identifies gaps and inconsistencies, and raises questions based on a review of the frontend codebase for the Beauty Pageant Management System (BPMS).

## 1. Assumed Rules & System Behavior

Based on the frontend code, the following logic is assumed:

### a. Competition Structure
-   **Hierarchy**: A competition (`Event`) consists of `Rounds`, which contain `Segments`, which in turn contain `Criteria`.
-   **`localStorage` as Database**: All application state (events, rounds, segments, criteria, contestants, scores) is persisted in the browser's `localStorage`. Data keys are prefixed with `bpms_`.
-   **Round Locking**: An Event Manager can "Lock" a round. This is assumed to signify that the round's structure is finalized and it is ready for scoring. Editing of segments is disabled for locked rounds.
-   **Segment Weighting**: The total weight (`percent`) of all `Segments` within a single `Round` must sum to exactly **100%**.
-   **Criteria Point System**: The total points of all `Criteria` within a single `Segment` must sum to exactly **100 points**.

### b. Scoring & Advancement
-   **Round Progression**: Contestants advance based on rules defined per round. The UI supports a "Top N" (`top_n`) advancement rule, where a specified number of top-scoring contestants from one round move to the next.
-   **Role-Based Dashboards**: The system has distinct UIs for different roles (Event Manager, Judge, Contestant, Audience), implying role-based access and functionality.
-   **Leaderboard Logic**: The main leaderboard is hardcoded to look for rounds named "prelim," "semi," and "final" to display scores in distinct columns.

### c. Judge's Role
-   **Active Round Focus**: The Judge's dashboard is designed to automatically focus on the currently "active" round, which is inferred to be the first round with a "Locked" status.
-   **Score Input**: Judges enter scores for each contestant on a per-segment basis, using sliders for each criterion.

---

## 2. Missing Logic & Rules

Several critical pieces of logic are absent from the current implementation.

### a. Score Persistence & Aggregation
-   **CRITICAL: Judge Scores Are Not Saved**: The `JudgeApp.saveScore()` function in `js/dashboards/judge/judge.js` only logs the captured scores to the console (`console.log`). It **does not write the scores to `localStorage`**. This is a major break in the data flow, as the rest of the application (e.g., `scoring-module.js`) has no data to read.
-   **No Score Aggregation Logic**: There is no code that calculates a contestant's total score for a round. The `scoring-module.js` reads pre-calculated round scores (`bpms_round_scores_...`) and segment scores (`bpms_segment_scores_...`) from `localStorage`, but the logic to *calculate* these aggregated scores from individual criteria scores is missing entirely.
-   **No Final Winner Calculation**: The system loads a final winner from `bpms_final_winner_...`, but there is no logic to determine who this winner is.

### b. Audience Voting
-   **Unimplemented Feature**: The Event Manager can enable "Audience Voting" for a round and select a "Judge + Audience" scoring method. This sets weights (e.g., 80% Judge, 20% Audience). However, there is no interface for the audience to cast votes and no logic to incorporate these votes into any score calculations.

### c. Tie-Breaking
-   **No Tie-Breaking Rule**: The system ranks contestants by sorting their scores in descending order. There is no defined mechanism for handling ties. This makes advancement ambiguous if a tie occurs at the "Top N" cutoff. For example, if N=5 and two contestants are tied for 5th place, it's unclear if one, both, or neither should advance.

---

## 3. Ambiguities & Contradictions

### a. "Judge + Audience" Scoring
-   **Contradictory UI**: The UI allows selecting a "Judge + Audience" scoring method, which is defined with a hardcoded 80/20 weight split. This feature is non-functional and misleading, as the backend logic to support it is completely absent.

### b. Leaderboard Display
-   **Rigid Naming Convention**: The leaderboard in `scoring-module.js` specifically looks for rounds named "prelim," "semi," and "final." If the Event Manager names rounds differently (e.g., "Round 1," "Question and Answer"), the leaderboard will not display their scores correctly. This contradicts the flexibility offered in the round creation UI.

---

## 4. Questions for the Developer

1.  **Score Aggregation Formula**: What is the intended formula for calculating a contestant's total score for a `Segment` from its `Criteria` scores? Is it a simple sum?
2.  **Round Score Formula**: How should a contestant's total score for a `Round` be calculated from their `Segment` scores? Should it be a weighted average based on each segment's `percent`?
3.  **Tie-Breaking**: What is the desired rule for breaking ties? (e.g., highest score in a specific segment, judge's discretion, etc.).
4.  **Final Winner Determination**: What is the logic for determining the final, overall winner of the pageant? Is it based on the "final" round score only, or a cumulative score?
5.  **Audience Voting Mechanics**: How is audience voting intended to work? (e.g., via a public link, SMS, in-app voting?). How are audience votes aggregated and factored into the segment score?
6.  **Data Flow for Scores**: Can you confirm the intended data flow? Is the judge's dashboard supposed to write per-criterion scores to `localStorage`, which then get processed by another script to generate aggregated segment and round scores?
