# System Logic Audit Report

## 1. Assumed Rules

Based on an analysis of the frontend codebase, the following system rules have been inferred:

- **Competition Structure:** The pageant is organized into a hierarchy of Rounds, Segments, and Criteria.
- **Weighting:** Segments within a Round must have their weights sum to 100%. Criteria within a Segment must have their points sum to 100.
- **Round Progression:** Rounds are sequential and must be "Locked" for scores to be considered final.
- **Advancement:** Contestants advance based on a "Top N" rule, where a specified number of top-scoring contestants from a round proceed to the next.
- **Ranking:** Contestants are ranked based on their total score within each round.

## 2. Missing Rules & Ambiguities

The following areas have been identified as lacking clear or complete logic:

- **Tie-Breaking Mechanism:** There is no defined logic for handling ties in scores. This could impact ranking and advancement.
- **Final Winner Determination:** The process for selecting the final winner is not specified. It is unclear if it's based on the final round's score, a cumulative total, or another method.
- **Contestant Status Persistence:** A contestant's status (e.g., "Winner," "Finalist," "Eliminated") is determined dynamically and not stored, which could lead to inconsistencies.

## 3. Conflicting UI Behaviors

The following conflicting behaviors have been noted:

- **Hardcoded vs. Dynamic Rounds:** The Competition Module allows for custom round names, but the Leaderboard in the Scoring Module is hardcoded to look for rounds specifically named "prelim," "semis," and "final." This will cause the Leaderboard to fail if different round names are used.

## 4. Questions for the Developer

To resolve these issues, the following questions need to be addressed:

1.  **Leaderboard Flexibility:** Should the Leaderboard be updated to dynamically display all rounds, or should the round naming be restricted to "prelim," "semis," and "final"?
2.  **Tie-Breaking:** What is the desired method for resolving ties? (e.g., higher score in a specific segment, judge's preference, etc.)
3.  **Final Winner:** How should the final winner be determined?
4.  **Advancement in Case of Tie:** If a tie occurs at the advancement cutoff (e.g., two contestants tied for 10th place in a "Top 10" advancement), should both advance, or should a tie-breaker be applied?
