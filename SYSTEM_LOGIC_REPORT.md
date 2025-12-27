# SYSTEM_LOGIC_REPORT.md

This report details the implied system logic of the Beauty Pageant Management System (BPMS), as inferred from the frontend codebase. It covers assumed rules, missing logic, conflicting behaviors, and questions for the developer.

## 1. Assumed Rules

### Competition Structure
- **Rounds are the primary containers for competition events.** Each round has a defined name and order.
- **Segments are components of a round.** Each segment has a name, description, scoring method, and a percentage weight that contributes to the round's total score.
- **Criteria are the scoring components of a segment.** Each criterion has a name, description, and a point value.

### Validation and Integrity
- **Segment weights within a round must sum to 100%.**
- **Criteria points within a segment must sum to 100.**
- **A round cannot be locked for scoring until all its segments and criteria are fully defined and correctly weighted.**

### Scoring and Advancement
- **Scores are calculated at the criteria level and rolled up to the segment, then the round.**
- **Advancement is based on a `TopN` rule**, where the top N contestants from a round advance to the next.
- **The leaderboard is hardcoded to display scores for rounds named "prelim," "semi," and "final."**

## 2. Missing Rules

### Audience Voting
- While the UI allows for enabling audience voting, the logic for how these votes are incorporated into the total score is not defined.

### Tie-Breaking
- There is no apparent logic to handle ties in scoring. This could lead to unpredictable results in advancement and final rankings.

### Final Winner Selection
- The final winner is determined by the contestant with the highest score in the "final" round, but this is not explicitly stated or configurable.

## 3. Conflicting UI Behaviors

### Flexible vs. Hardcoded Round Names
- The UI allows event managers to create rounds with any name, but the leaderboard will only function correctly if the rounds are named "prelim," "semi," and "final." This is a significant inconsistency that could lead to confusion and data being displayed incorrectly.

### Ambiguous Advancement Rules
- The advancement rule for the final round is hardcoded to select only the top contestant, which is not transparent to the user and may not be the desired behavior in all pageant scenarios.

## 4. Questions for the Developer

1. **How should audience scores be weighted and combined with judge scores?**
2. **What is the desired logic for breaking ties at the round and final levels?**
3. **Should the leaderboard be updated to dynamically support custom round names, or should the UI be restricted to enforce the "prelim," "semi," and "final" convention?**
4. **Should the final winner selection be configurable, or is the current logic sufficient?**
