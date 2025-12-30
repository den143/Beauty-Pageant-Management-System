# System Logic Report

## 1. Assumed Rules

Based on an analysis of the frontend codebase, the following system rules are inferred:

### 1.1. Competition Structure

*   **Hierarchy:** The competition is structured hierarchically: **Rounds** contain **Segments**, and **Segments** contain **Criteria**.
*   **Rounds:**
    *   Define the major stages of the competition (e.g., Preliminary, Semi-Finals, Finals).
    *   Have a defined `order` to control progression.
    *   Must be `Locked` before scoring can begin. Once locked, the structure of the round (its segments and criteria) cannot be changed.
*   **Segments:**
    *   Represent distinct parts of a round (e.g., Swimsuit, Evening Gown).
    *   Each segment is assigned a `percent` weight, and the sum of all segment percentages within a single round must equal **100%**.
*   **Criteria:**
    *   Represent the specific elements judges score on within a segment (e.g., Poise, Confidence).
    *   Each criterion is assigned a `points` value, and the sum of all criteria points within a single segment must equal **100**.

### 1.2. Scoring

*   **Data Storage:** All application data, including competition structure, contestants, and scores, is stored in the browser's `localStorage`. Data keys are consistently prefixed with `bpms_`.
*   **Scoring Method:**
    *   The UI allows for two scoring methods per segment: "Judge only" and "Judge + Audience".
    *   For the "Judge + Audience" method, a hardcoded weight of **80% for judge scores** and **20% for audience scores** is defined in the UI.
*   **Score Input:** Judges input scores for each criterion for each contestant.

### 1.3. Advancement & Ranking

*   **Advancement Rule:** Round progression is determined by a "Top N" rule, where a specified number of the highest-scoring contestants from one round advance to the next.
*   **Leaderboard Logic:** The main leaderboard is hardcoded to specifically recognize and display rounds named "prelim", "semi", and "final".
*   **Final Winner:** The system is designed to display a single final winner of the event.

## 2. Missing Rules & Logic

The most critical issue is that the system **lacks the core logic to calculate and persist scores**, rendering the results and leaderboard displays non-functional. The judge's inputs are captured but never saved to `localStorage`, breaking the data flow.

### 2.1. Score Persistence & Aggregation

*   **Judge Score Persistence:** The judge dashboard (`js/dashboards/judge/judge.js`) captures score inputs but only logs them to the console. It **does not save the scores to `localStorage`**, which is the application's central data store.
*   **Segment Score Aggregation:** No logic exists to calculate a contestant's total score for a segment by summing the points from each criterion.
*   **Round Score Calculation:** No logic exists to calculate a contestant's total score for a round. This would require applying the defined percentage weights to each segment score and summing the results.
*   **Multi-Judge Consensus:** The system allows for multiple judges, but there is no mechanism to collect, average, or otherwise aggregate scores from more than one judge to produce a single consensus score.

### 2.2. Audience Voting

*   **Vote Collection:** There is no interface or logic for the "audience" dashboard to submit votes.
*   **Score Integration:** No logic exists to incorporate audience votes into a segment's score using the defined 80/20 weighting.

### 2.3. Ranking & Advancement

*   **Tie-Breaking:** The system lacks a defined tie-breaking mechanism. If two or more contestants have the same score, their ranking is ambiguous. This is especially problematic for the "Top N" advancement rule when a tie occurs at the cutoff point.
*   **Final Winner Determination:** The `scoring-module.js` looks for a "final winner" in `localStorage`, but there is no logic to determine who the winner is. The rule for winning (e.g., highest score in the final round, highest cumulative score) is not defined or implemented.

## 3. Conflicting UI Behaviors

*   **"Judge + Audience" Scoring:** The Event Manager dashboard allows the selection of a "Judge + Audience" scoring method for any segment. However, since there is no implementation for collecting or incorporating audience votes, this UI option is misleading and non-functional.
*   **Results & Leaderboard Panels:** The `scoring-module.js` is designed to display detailed results, rankings, and a final leaderboard. Because no scoring data is ever saved, these panels will always be empty or show "No results available," which conflicts with the UI's implication that scoring is functional.
*   **Static Judge Dashboard:** The judge's dashboard (`judge.html`) displays a static list of contestants. This list is not dynamically populated from the contestants defined in the Event Manager dashboard, leading to a disconnect between the two modules.

## 4. Questions for the Developer

To resolve these ambiguities and inform the backend implementation, the following questions need to be answered:

1.  **Scoring & Aggregation:**
    *   When multiple judges score the same segment, should their scores be averaged, summed, or aggregated in some other way?
    *   Should the system prevent a judge from scoring the same contestant in the same segment multiple times? If not, how should duplicate scores be handled?

2.  **Tie-Breaking:**
    *   What is the desired rule for breaking ties in the rankings? (e.g., highest score in a specific segment, judge's preference, etc.)
    *   How should this be handled at the "Top N" cutoff if a tie spans the advancement threshold?

3.  **Final Winner:**
    *   What is the precise logic for determining the final winner? Is it the contestant with the highest score in the "final" round, or is it based on a cumulative score across all rounds?
    *   If it is cumulative, are the scores from all rounds weighted equally?

4.  **Audience Voting:**
    *   What is the intended workflow for audience voting? How will votes be collected and authenticated?
    *   Is the 80/20 (judge/audience) weighting fixed, or should this be configurable?

5.  **Data Flow:**
    *   Is the current `localStorage`-based architecture intended to be the final design, or is it a placeholder for a future backend?
    *   How should the system handle a "reset" or "start new event" scenario to clear out old `localStorage` data?