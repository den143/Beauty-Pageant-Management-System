# System Logic Audit Report

## 1. Assumed Rules

Based on the analysis of `js/dashboards/event-manager/competition-module.js` and `js/dashboards/event-manager/scoring-module.js`, the following system rules are assumed to be the intended logic for the application.

### 1.1. Competition Structure
- The competition is organized into a hierarchy of **Rounds**, **Segments**, and **Criteria**.
- **Rounds** are sequential stages of the competition (e.g., Preliminary, Semi-Finals, Finals).
- **Segments** are components of a Round, each with a specific weight that contributes to the total score for that Round. The weights of all Segments within a Round must sum to 100%.
- **Criteria** are the specific measures used to evaluate contestants within a Segment. The points for all Criteria within a Segment must sum to 100.

### 1.2. Scoring
- Scores are entered by judges for each criterion.
- The total score for a segment is the sum of the points awarded for each criterion.
- The `Judge + Audience` scoring method uses a hardcoded 80% weight for judge scores and 20% for audience scores.

### 1.3. Advancement
- Contestant advancement to the next round is determined by a "Top N" rule, where a specified number of top-scoring contestants from the current round move on.
- The leaderboard is designed to display scores for rounds specifically named "prelim," "semi," and "final."

## 2. Missing Logic

The following critical pieces of logic are missing from the system, preventing it from functioning as intended.

### 2.1. Score Persistence
- The judge's scores are not saved to `localStorage`. The `saveScore` function in `js/dashboards/judge/judge.js` only logs the scores to the console. This is the primary reason why the scoring and results panels are not working.
- There is no mechanism to collect or incorporate audience votes, despite the UI option for "Judge + Audience" scoring.

### 2.2. Tie-Breaking
- The system lacks a defined tie-breaking mechanism. If two or more contestants have the same score, their ranking is not deterministic, which can lead to ambiguity in advancement.

### 2.3. Final Winner Determination
- The logic for determining the final, overall winner of the pageant is not defined or implemented.

## 3. Conflicting UI Behaviors

The following UI behaviors are inconsistent with the underlying system logic.

- The "Judge + Audience" scoring option is available in the UI, but there is no implementation to support it.
- The leaderboard is hardcoded to display scores for "prelim," "semi," and "final" rounds, which may not align with the actual round names configured by the event manager.

## 4. Questions for the Developer

To clarify the intended functionality and guide further development, please answer the following questions:

1. How should the system handle tie scores?
2. What is the intended logic for determining the final winner of the pageant?
3. What is the desired implementation for audience voting?
4. Should the leaderboard be more flexible to accommodate different round names?
