# System Logic Report

This document outlines the inferred system rules, identifies missing logic and inconsistencies, and poses questions to the developer based on an analysis of the frontend codebase.

## Assumed Rules

Based on the analysis of `competition-module.js`, `scoring-module.js`, and `judge.js`, the following system rules are inferred:

### Competition Structure
1.  **Hierarchy:** The competition is structured hierarchically: an **Event** contains multiple **Rounds**, each Round contains multiple **Segments**, and each Segment contains multiple **Criteria**.
2.  **Round Progression:** Rounds are ordered, and advancement is based on a `Top N` rule, where a specified number of top-scoring contestants move to the next stage.
3.  **Segment Weighting:** Segments within a Round are weighted by percentage, and the sum of all Segments must equal 100% before a Round can be "locked."
4.  **Criteria Weighting:** Criteria within a Segment are weighted by points, and the sum of all Criteria must equal 100 before a Round can be "locked."
5.  **Round Locking:** A Round’s status can be set to "Locked," which prevents further changes to its structure and signifies it is ready for scoring.

### Scoring
1.  **Scoring Methods:** Segments can be scored by "Judge only" or "Judge + Audience." When "Judge + Audience" is selected, the scores are weighted 80% for judges and 20% for the audience.
2.  **Score Input:** Judges enter scores for each Criterion using a slider, and the total score for a Segment is the sum of the points from all its Criteria.
3.  **Data Storage:** All application data, including competition structure, contestants, and scores, is stored in the browser's `localStorage`.

### Advancement
1.  **Top N Advancement:** The `advancement_rule` in a Round is set to `TopN`, indicating that the top N contestants with the highest scores advance.
2.  **Final Winner:** The system includes a concept of a "Final Winner," but the logic for determining this winner is not explicitly defined in the code.

## Missing Rules & Logic

The following critical components and behaviors are missing from the current implementation, leading to ambiguity and a non-functional scoring system:

1.  **Score Aggregation:** There is no logic to aggregate scores from individual judges into a consolidated segment score for each contestant. The `judge.js` file saves scores to the console but does not store them in `localStorage` where the `scoring-module.js` expects to find them.
2.  **Tie-Breaking Mechanism:** The system lacks a defined process for handling ties. If multiple contestants have the same score, their ranking is not deterministic, making it unclear who should advance.
3.  **Final Winner Determination:** The logic for identifying the overall pageant winner is absent. While the UI displays a "Final Winner," there is no implementation to calculate and store this result.
4.  **Audience Voting Implementation:** Although the UI allows selecting "Judge + Audience" as a scoring method, there is no interface for audience members to submit votes or any logic to incorporate audience scores into the results.

## Conflicting UI Behaviors & Inconsistencies

1.  **Hardcoded Leaderboard:** The Leaderboard in `scoring-module.js` is hardcoded to look for rounds named "prelim", "semi", and "final". This is inflexible and will break if the user names their rounds differently.
2.  **Disconnected Scoring:** The Judge dashboard (`judge.js`) appears to be a fully functional interface for inputting scores, but these scores are only logged to the console (`console.log`). They are never saved to `localStorage`, so the Event Manager dashboard's Results Panel and Leaderboard will never display any data.
3.  **Ambiguous Round Status:** The Judge dashboard assumes a "Locked" round is the active one for scoring. However, the system allows multiple rounds to be "Locked" simultaneously, creating ambiguity about which one judges should be scoring. There is no clear "active for judging" state.
4.  **Static Advancement Rule:** The `advancement_rule` is limited to a "Top N" contestants, with no clear way to define a single final winner from a "final" round. The UI shows a winner, but the logic to select one from the final set of contestants is missing.

## Questions for the Developer

To resolve these ambiguities and define a clear system logic, the following questions need to be answered:

1.  **Score Aggregation:** What is the formula for aggregating scores from multiple judges? Should it be a simple average, a weighted average, or something else?
2.  **Tie-Breaking:** What is the desired tie-breaking rule? Should it be based on a specific segment's score, judge’s preference, or another metric?
3.  **Final Winner Logic:** How should the final winner be determined? Is it the contestant with the highest score in the final round, or a cumulative total of all rounds?
4.  **Audience Voting:** How should audience scores be collected and calculated? What is the intended user flow for an audience member?
5.  **Active Round:** How should the system determine which round is currently active for judging? Should there be an explicit "Set Active" button in the Event Manager dashboard?
