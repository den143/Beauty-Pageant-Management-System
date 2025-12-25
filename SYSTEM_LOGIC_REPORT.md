# System Logic Report

## Assumed System Rules

Based on analysis of `js/dashboards/event-manager/competition-module.js` and `js/dashboards/event-manager/scoring-module.js`, the following system rules are inferred:

### 1. Competition Structure
- **Events are the top-level container.** All competition data is scoped to a specific event.
- **Rounds define stages of competition.**
    - Each round has a unique name and an order of execution.
    - Rounds can be in a 'Draft' or 'Locked' state. Segments and criteria can only be edited in the 'Draft' state.
- **Segments are the building blocks of a round.**
    - Each segment contributes a percentage to the round's total score. The sum of all segment percentages in a round must equal 100%.
- **Criteria are the basis for scoring within a segment.**
    - The sum of points for all criteria within a segment must equal 100.

### 2. Scoring & Advancement
- **Scores are calculated on a per-round basis.** A contestant's total score for a round is the weighted sum of their scores in that round's segments.
- **Advancement is determined by the 'Top N' rule.** A specified number of top-scoring contestants from a round advance to the next.
- **The system recognizes specific round names** for the main leaderboard: 'prelim', 'semi', and 'final'.

### 3. Data Management
- **All application state is stored in the browser's local storage.** This includes event structure, contestant data, and scores.
- **Data is keyed with the event ID,** allowing for multiple events to be managed in the same browser.

## Missing or Ambiguous Rules

The following areas of logic appear to be missing or are not clearly defined in the existing codebase:

- **Tie-Breaking:** The system does not have an explicit rule for handling ties in scores. This could lead to inconsistent advancement if multiple contestants have the same score.
- **Score Normalization:** There is no apparent logic to normalize scores between different judges. This could result in discrepancies if some judges score more harshly or leniently than others.
- **Audience Voting Integration:** While the UI allows for enabling audience voting, the scoring module does not include logic for how these scores are collected or weighted into the final results.
- **Handling of Inactive Segments:** The system allows segments to be marked as "inactive," but it is unclear if these segments are excluded from score calculations.

## Conflicting UI Behaviors

The following UI elements or behaviors may conflict with the system's underlying logic:

- **Audience Voting:** The round configuration UI allows "Audience Voting" to be enabled. However, the scoring logic does not seem to incorporate audience scores, potentially misleading the event manager.
- **Leaderboard Round Naming:** The main leaderboard is hardcoded to display rounds named "prelim," "semi," and "final." If the user creates rounds with different names (e.g., "Round 1," "Top 10"), the leaderboard will not function as expected, even though the UI for round creation is flexible.
- **Inactive Segments:** The UI allows segments to be marked as "inactive," but the scoring calculations do not appear to check this status. This could lead to scores being calculated with data from segments that the user believes have been disabled.

## Questions for the Developer

To ensure the system aligns with the project's requirements, please clarify the following:

1.  **Tie-Breaking:** What is the intended method for resolving ties? Should it be based on a specific judge's score, a subsequent performance, or another metric?
2.  **Score Auditing:** Should there be a feature to normalize scores between judges to ensure fairness?
3.  **Audience Voting:** How should audience scores be collected and weighted? Is there a plan to implement this feature in the near future?
4.  **Flexible Round Naming:** Should the leaderboard be updated to dynamically display scores from any named round, rather than being limited to "prelim," "semi," and "final"?
5.  **Inactive Segments:** Should inactive segments be excluded from score calculations, and should this be reflected in the UI?
