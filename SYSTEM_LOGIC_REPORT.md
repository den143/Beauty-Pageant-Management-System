# System Logic Report

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are inferred:

### Competition Structure
- The competition is organized into a hierarchical structure: **Rounds -> Segments -> Criteria**.
- **Rounds**: These are the major stages of the competition (e.g., Preliminary, Semi-Finals, Finals). Each round has a defined order of progression.
- **Segments**: Each round consists of one or more segments (e.g., Evening Gown, Swimsuit, Interview). The sum of the percentages of all segments within a round must equal 100%.
- **Criteria**: Each segment is scored based on a set of criteria (e.g., Poise, Confidence). The sum of the points for all criteria within a segment must equal 100.

### Scoring
- **Judge Scoring**: Judges assign scores to contestants for each criterion within a segment.
- **Audience Voting**: The system has a provision for "Judge + Audience" scoring, but the implementation for collecting audience votes is missing. The weighting is hardcoded to 80% for judges and 20% for the audience.
- **Score Calculation**: The total score for a contestant in a round is presumably the weighted sum of their scores in all segments of that round. However, the logic for this calculation is not implemented.

### Round Progression & Advancement
- **"Top N" Advancement**: The primary mechanism for advancing contestants to the next round is the "Top N" rule, where a specified number of top-scoring contestants from the current round move on.
- **Round Locking**: A round must be "Locked" for its scores to be considered final and for the advancement logic to be applied. A round can only be locked if the sum of its segment percentages is 100% and the sum of the criteria points for each segment is 100.

### Data Persistence
- **LocalStorage**: The application uses `localStorage` as its primary data store for all competition-related data, including rounds, segments, criteria, and scores. Data is prefixed with `bpms_`.

## 2. Missing Logic and Gaps

The following critical pieces of logic are missing from the system:

- **Score Persistence**: The judge's dashboard (`js/dashboards/judge/judge.js`) does not persist the scores entered by the judges. The `saveScore` function only logs the scores to the console.
- **Score Aggregation**: There is no logic to aggregate the scores from individual criteria to the segment level, and from the segment level to the round level.
- **Audience Voting Implementation**: The UI allows for selecting a "Judge + Audience" scoring method, but there is no functionality to collect or incorporate audience votes.
- **Tie-Breaking Mechanism**: The system lacks a defined mechanism for handling ties in scores, which could lead to ambiguities in the "Top N" advancement.
- **Final Winner Calculation**: The logic for determining the final winner of the pageant is not implemented.
- **Data Integrity**: The reliance on `localStorage` without any validation or schema enforcement makes the data prone to corruption.

## 3. Conflicting UI Behaviors

- **False Score-Saving Feedback**: The judge's dashboard provides a "Saved!" confirmation message and updates the UI to a "Scored" state after a judge enters a score. This is misleading, as the scores are not actually saved to `localStorage`, creating a discrepancy between the UI and the system's actual state.
- **Non-functional Leaderboard**: The leaderboard in the Event Manager's dashboard (`scoring-module.js`) is designed to display scores for "prelim," "semi," and "final" rounds. However, since the scores are not being saved, this component will never display any data, despite being a prominent feature of the UI.

## 4. Questions for the Developer

To ensure the system aligns with the intended logic, the following questions need to be addressed:

1.  **Score Persistence**: What is the intended data structure for storing judge scores in `localStorage`?
2.  **Score Aggregation**: How should the scores from multiple judges be aggregated? Should it be an average, a sum, or something else?
3.  **Audience Voting**: What is the intended workflow for collecting and incorporating audience votes?
4.  **Tie-Breaking**: What is the desired method for resolving ties? Should it be based on specific criteria scores, a sub-ranking, or another method?
5.  **Final Winner**: How should the final winner be determined? Is it based on the final round's score, or a cumulative score from all rounds?
6.  **Active Round for Judging**: How should the "active" round for the judges be determined? Should it be manually set by the event manager, or automatically determined based on the round order and status?
