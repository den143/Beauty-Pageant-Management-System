# System Logic Audit Report

This report details the inferred system rules, identifies logical inconsistencies, and raises questions based on an analysis of the frontend codebase.

## 1. Assumed Rules (Inferred from UI & Code)

*   **Competition Structure:** The pageant structure is hierarchical:
    *   **Rounds:** Top-level containers (e.g., "Preliminary," "Semi-Finals").
    *   **Segments:** Sub-components of a Round (e.g., "Evening Gown," "Swimsuit"). The sum of segment percentages within a round **must equal 100%**.
    *   **Criteria:** Individual scoring points within a Segment (e.g., "Poise," "Confidence"). The sum of criteria points within a segment **must equal 100**.

*   **Round Progression & Advancement:**
    *   The UI displays a "Top N" advancement rule for each round, implying that a specified number of top-scoring contestants from one round move to the next.
    *   The main leaderboard is hardcoded to recognize and display rounds named "prelim," "semi," and "final," suggesting a fixed progression structure.

*   **Scoring:**
    *   The system supports two scoring methods: "Judge" only and "Judge + Audience."
    *   When "Judge + Audience" is selected, the UI hardcodes an 80% weight for judge scores and 20% for audience scores.

*   **Data Storage:**
    *   The application uses `localStorage` as its primary data store. All application state, including event structure, scores, and contestant data, is stored in keys prefixed with `bpms_`.

## 2. Missing Rules & Logical Gaps

*   **Judge Score Persistence:**
    *   **Critical Issue:** The Judge Dashboard (`js/dashboards/judge/judge.js`) captures score inputs but **only logs them to the console**. It **does not save the scores to `localStorage`**, which breaks the entire data flow.
    *   **Impact:** The Scoring & Results module has no data to display, rendering the leaderboard and advancement logic non-functional.

*   **Score Aggregation & Calculation:**
    *   The `scoring-module.js` reads pre-calculated round scores from `localStorage` (e.g., `bpms_round_scores_...`), but the logic for calculating these scores is **entirely missing**. There is no code that:
        *   Aggregates criteria scores into a segment score.
        *   Applies segment weights to calculate a final round score for each contestant.
        *   Combines judge and audience scores based on the 80/20 rule.

*   **Contestant Advancement Mechanism:**
    *   While the UI displays a "Top N" rule, there is **no implementation** to actually identify and advance the top-scoring contestants to the next round.

*   **Audience Voting:**
    *   The UI allows enabling audience voting, but there is **no mechanism for collecting or recording audience votes**.

*   **Tie-Breaking:**
    *   There is no defined logic for handling ties in scores, which could lead to non-deterministic rankings and ambiguity in advancement.

*   **Final Winner Determination:**
    *   The system lacks any logic to determine a final, overall pageant winner.

## 3. Conflicting UI Behaviors

*   **Hardcoded Audience Weighting:** The UI presents an 80/20 judge-audience split as a fixed rule, but since the underlying logic is missing, this is purely cosmetic.
*   **Leaderboard Round Names:** The leaderboard is hardcoded to look for rounds named "prelim," "semi," and "final." If the event manager names the rounds differently (e.g., "Round 1," "Round 2"), the leaderboard will fail to display any scores.

## 4. Questions for the Developer

1.  **Score Submission:** What is the intended workflow for judges to submit scores? Should scores be saved in real-time as sliders are adjusted, or should there be an explicit "Submit" button for each segment?
2.  **Tie-Breaking:** How should ties be handled? Should there be a specific tie-breaker criterion, or is it acceptable for multiple contestants to share the same rank?
3.  **Audience Voting:** What is the envisioned mechanism for audience voting? Will it be a separate interface? How will votes be tallied and associated with contestants?
4.  **Final Winner:** How should the overall winner be determined? Is it based on the final round score, or a cumulative score across all rounds?
5.  **Round Naming:** Should the leaderboard be made more flexible to accommodate custom round names, or should the event manager be constrained to specific names like "prelim," "semi," and "final"?
