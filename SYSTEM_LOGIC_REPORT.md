# System Logic Report

This document outlines the inferred system logic, identifies missing rules and conflicting behaviors, and poses clarifying questions based on an analysis of the frontend codebase.

## Assumed Rules

These rules are inferred from the existing structure and code in `js/dashboards/`.

1.  **Competition Hierarchy**: The pageant structure is strictly hierarchical: **Events** contain **Rounds**, which contain **Segments**, which contain **Criteria**.
    *   *Source*: `js/dashboards/event-manager/competition-module.js`

2.  **State Management**: All application state (event details, competition structure, contestants, scores) is stored in the browser's `localStorage`. Keys are prefixed with `bpms_` and are often scoped by an `eventId`.
    *   *Source*: `js/dashboards/event-manager/event-manager.js`, `competition-module.js`

3.  **Contestant Advancement**: Contestants advance from one round to the next based on a **"Top N"** rule. The event manager defines 'N' for each round. This implies a ranking system is necessary at the end of each round.
    *   *Source*: `js/dashboards/event-manager/event-manager.js` (UI for rule selection)

4.  **Scoring Weights**:
    *   The sum of **Segment** percentages within a single **Round** must equal 100%.
    *   The sum of **Criteria** points within a single **Segment** must equal 100.
    *   *Source*: `js/dashboards/event-manager/competition-module.js`

5.  **Audience Voting**: The system has a UI option to enable audience voting. When enabled, the scoring is assumed to be a weighted average: **80% Judge Score** and **20% Audience Score**.
    *   *Source*: `js/dashboards/event-manager/competition-module.js` (Hardcoded weights)

6.  **Leaderboard Logic**: The main leaderboard is hardcoded to look for and display scores from rounds specifically named "prelim", "semi", and "final".
    *   *Source*: `js/dashboards/event-manager/scoring-module.js`

## Missing Rules

This section identifies critical logic that is either incomplete or entirely missing.

1.  **Score Aggregation and Calculation**: **This is the most critical missing piece.**
    *   The `Judge` dashboard (`js/dashboards/judge/judge.js`) captures score inputs but only logs them to the console. It **does not save the scores** to `localStorage`.
    *   The `ScoringModule` (`js/dashboards/event-manager/scoring-module.js`) is built to *display* pre-calculated scores from `localStorage`, but the logic to calculate and persist those scores in the first place does not exist. The entire data flow for scoring is broken.

2.  **Audience Vote Collection & Persistence**:
    *   The `Audience` dashboard (`js/dashboards/audience/audience.js`) has a UI for voting, but the `castVote` function only logs to the console and provides visual feedback. It **does not store the vote** anywhere.
    *   There is no mechanism to aggregate audience votes into a score that can be used in the 80/20 split.

3.  **Tie-Breaking Mechanism**: There is no defined or implemented logic for handling ties between contestants in any round. This makes the "Top N" advancement rule non-deterministic and could lead to an incorrect number of contestants advancing.

4.  **Overall Pageant Winner Determination**: The system has a placeholder to display a "Final Winner," but there is no logic to determine who this is. It's unclear if it's the winner of the "final" round or based on a cumulative score.

## Conflicting UI Behaviors

1.  **Scoring and Results vs. Reality**: The Event Manager's "Result Panel" provides a detailed UI for viewing scores, leaderboards, and breakdowns. This UI gives the strong impression of a fully functional scoring system, when in reality, no scores are ever being saved or aggregated.

2.  **"Judge + Audience" Scoring Method**: The UI allows an Event Manager to select this scoring method for a segment. However, since audience votes are not collected or calculated, selecting this option has no actual effect on the outcome.

## Questions for the Developer

1.  **Score Aggregation**: What is the formula for calculating a segment's total score from its criteria? Is it a simple sum, an average, or something else?
2.  **Tie-Breaking**: What should the tie-breaking rule be? (e.g., use a specific segment's score, judge's preference, etc.)
3.  **Overall Winner**: How is the final, overall pageant winner determined? Is it based solely on the final round's score, or a cumulative total of all rounds?
4.  **Audience Score Calculation**: How should raw audience votes be translated into a numerical score that can be weighted against the judge's score? Is it based on the percentage of total votes received?
5.  **Leaderboard Flexibility**: Is the hardcoded "prelim," "semi," "final" round structure for the main leaderboard intentional, or should it be dynamic to accommodate different pageant formats?
6.  **Incomplete Scores**: How should the system handle a scenario where a judge fails to submit scores for a particular segment or contestant? Should that contestant's score be averaged without that judge, or should it be considered incomplete?
