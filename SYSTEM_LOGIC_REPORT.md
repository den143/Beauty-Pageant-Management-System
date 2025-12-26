# SYSTEM_LOGIC_REPORT.md

This report outlines the assumed system rules, identifies missing logic, and highlights conflicting UI behaviors based on an analysis of the frontend codebase.

## Assumed Rules

*   **Competition Structure**: The competition is structured in a three-level hierarchy: Rounds > Segments > Criteria.
*   **Round Management**: Rounds can be created with a custom name and order. They have a status of either 'Draft' or 'Locked'. A 'Locked' round's structure cannot be modified.
*   **Segment Weighting**: Each segment within a round is assigned a percentage weight, and the sum of all segment percentages in a round must equal 100%.
*   **Criteria Point System**: Each criterion within a segment is assigned a point value, and the sum of all criteria points in a segment must equal 100.
*   **Scoring Calculation**: A contestant's total score for a round is calculated as the weighted sum of their scores from each segment.
*   **Ranking**: Contestants are ranked in descending order based on their total score for a given round.
*   **Advancement**: The system supports a `TopN` advancement rule, where the top N contestants from one round advance to the next.

## Missing Rules

*   **Tie-Breaking Logic**: The system does not have any defined logic for handling ties between contestants with the same score.
*   **Audience Scoring Implementation**: Although the UI allows for selecting "Judge+Audience" scoring and defining weights, the actual implementation for collecting and calculating audience scores is missing.
*   **Final Winner Determination**: The logic for determining the final winner of the competition is not specified.

## Conflicting UI Behaviors

*   **Hardcoded Leaderboard**: The main leaderboard is hardcoded to display scores only for rounds named "prelim," "semi," and "final." This conflicts with the ability to create dynamically named rounds, which will cause the leaderboard to fail if different names are used.
*   **`TopN` vs. Hardcoded Advancement**: The `TopN` advancement rule is defined in the round settings but is overridden by the hardcoded logic in the main leaderboard, which relies on the locked status of the "prelim," "semi," and "final" rounds.

## Questions for the Developer

1.  **Tie-Breaking**: How should the system handle ties in scores? Should there be a tie-breaking rule, or is the current behavior acceptable?
2.  **Audience Scoring**: What is the intended implementation for audience scoring? How should audience scores be collected and integrated with judge scores?
3.  **Final Winner Logic**: What is the process for determining the final winner? Is it based on the final round's score, or is there a different mechanism?
4.  **Hardcoded Round Names**: Should the leaderboard and advancement logic be refactored to support dynamically named rounds instead of relying on hardcoded names?
