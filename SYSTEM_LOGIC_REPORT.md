# System Logic Report

This report details the inferred system rules, identifies missing logic and ambiguities, and raises questions for the developer based on an analysis of the frontend codebase.

## 1. Assumed Rules

These rules are inferred from the structure and code of the `js/dashboards/event-manager/` and `js/dashboards/judge/` modules.

### Competition Structure

*   **Hierarchy:** The competition is structured hierarchically: **Events** contain **Rounds**, Rounds contain **Segments**, and Segments contain **Criteria**.
*   **`localStorage` as Database:** All application state (events, rounds, segments, criteria, contestants, scores) is stored in the browser's `localStorage`. Keys are prefixed with `bpms_`.
*   **Event Scope:** Data is scoped by an `eventId` (e.g., `bpms_rounds_<eventId>`).

### Round & Segment Configuration

*   **Segment Weighting:** The total `percent` value of all Segments within a single Round must sum to exactly **100%**.
*   **Criteria Point System:** The total `points` value of all Criteria within a single Segment must sum to exactly **100**.
*   **Locking Mechanism:** A Round can be "Locked" from the Event Manager dashboard. A round can only be locked if the sum of its segment percentages is 100% and all of its segments have criteria that sum to 100 points. A "Locked" status is interpreted by the Judge dashboard as the round being active and ready for scoring.

### Scoring

*   **Scoring Methods:** Segments can be scored in two ways: "Judge Only" or "Judge + Audience".
*   **Hardcoded Weights:** For "Judge + Audience" segments, the scoring weight is hardcoded to **80% for judges** and **20% for the audience**.
*   **No Audience Input:** There is no mechanism visible in the judge or event manager dashboards for collecting or tallying audience votes.
*   **Judge Score Capture:** The Judge dashboard (`judge.js`) captures scores for each criterion using sliders. However, these scores are only logged to the console (`console.log`) and are **not saved to `localStorage`**. This is a critical break in the data flow.

### Advancement & Ranking

*   **Top N Advancement:** Round progression is based on a "Top N" rule, where a specified number of top-scoring contestants from one round advance to the next.
*   **Hardcoded Leaderboard Rounds:** The main leaderboard in the Event Manager's "Results Panel" is hardcoded to look for rounds specifically named "prelim", "semi", and "final". It does not dynamically adapt to custom round names or structures.
*   **Final Winner:** A "final winner" is referenced and loaded from `localStorage` (`bpms_final_winner_<eventId>`), but the logic for how this winner is determined (e.g., based on the final round score, cumulative score, or a separate judging process) is not implemented.

## 2. Missing Logic & Ambiguities

This section highlights critical gaps and unclear logic in the system.

*   **Missing: Score Persistence:** The most critical missing piece is the persistence of scores from the Judge dashboard. Scores are captured in the UI but are never saved to `localStorage`, which means the Event Manager's scoring and results modules have no data to display.
*   **Missing: Score Aggregation:** There is no logic for aggregating the scores submitted by multiple judges for a single contestant.
*   **Missing: Round Score Calculation:** The logic to calculate a contestant's total score for a round (by combining segment scores according to their weights) is absent. The `scoring-module.js` reads a pre-calculated `totalScore` from `localStorage`, but the calculation itself is never performed.
*   **Missing: Audience Voting System:** While the UI allows for an "Audience" component in scoring, there is no corresponding system to collect, tally, or incorporate audience votes.
*   **Missing: Tie-Breaking Logic:** The system has no defined mechanism for handling ties in scores. This makes the "Top N" advancement rule non-deterministic if a tie occurs at the advancement cutoff.
*   **Ambiguity: Final Winner Determination:** The criteria for selecting the overall pageant winner are undefined. It's unclear if it's based on the final round's score alone, a cumulative total, or another method.
*   **Ambiguity: Judge Assignment:** The system doesn't specify how judges are assigned to score specific rounds or segments. It's assumed all judges can score all active segments.

## 3. Conflicting UI Behaviors

*   **Scoring UI vs. Data Flow:** The Judge dashboard provides a complete UI for scoring contestants, but since the `saveScore` function only logs to the console, it gives the false impression that scores are being submitted and saved.
*   **Results Panel vs. Reality:** The Event Manager's "Results Panel" is fully implemented to display detailed score breakdowns, round results, and a final leaderboard. However, this entire panel will always show "No results available" because the underlying scoring data is never generated or saved.

## 4. Questions for the Developer

1.  **Score Submission:** What is the intended data flow for scores submitted by a judge? Should they be saved to a new `localStorage` key per judge (e.g., `bpms_judge_scores_<eventId>_<judgeId>`)?
2.  **Score Aggregation:** How should scores from multiple judges be combined into a single score for a contestant in a segment? (e.g., average, mean, dropping highest/lowest).
3.  **Audience Voting:** What is the envisioned mechanism for audience voting? Will it be through a separate interface? How are the results to be captured and stored?
4.  **Tie-Breaking:** What is the official rule for breaking ties in scores?
5.  **Final Winner:** How should the overall pageant winner be determined? Is it the winner of the "final" round, or is there a cumulative calculation?
6.  **"Active" Round:** How should the system determine which round is currently active for judges? Is the current "first locked round" logic sufficient, or should there be an explicit "Set Active" button for the Event Manager?
