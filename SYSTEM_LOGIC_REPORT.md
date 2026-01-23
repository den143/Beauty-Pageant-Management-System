# System Logic Report

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are assumed to be in place for the Beauty Pageant Management System (BPMS).

### 1.1. Competition Structure

The competition is structured in a clear hierarchy, managed from the Event Manager dashboard.

- **Rounds:** These are the primary phases of the competition (e.g., Preliminary, Semi-Finals, Final Round). Each round serves as a container for segments.
- **Segments:** These are the distinct parts of each round where contestants are scored (e.g., Evening Gown, Swimsuit Competition, Q&A).
- **Criteria:** These are the specific, measurable attributes that judges use to score contestants within a segment (e.g., Poise, Confidence, Stage Presence).

This hierarchy is primarily defined in `js/dashboards/event-manager/competition-module.js`.

### 1.2. Scoring and Weighting

The scoring system is based on a set of constraints that ensure consistency.

- **Segment Weighting:** The total weight of all segments within a single round must add up to exactly **100%**. This logic is enforced in the UI when the Event Manager defines the competition structure.
- **Criteria Points:** The total points for all criteria within a single segment must add up to exactly **100**. Judges score contestants against these criteria.

### 1.3. Advancement Logic

The progression of contestants from one round to the next is determined by a straightforward rule.

- **"Top N" Advancement:** Contestants advance based on their rank. A configurable "Top N" value determines how many of the highest-scoring contestants move on to the subsequent round. This is defined in `js/dashboards/event-manager/competition-module.js` and visualized in `js/dashboards/event-manager/scoring-module.js`.

## 2. Missing Rules

Several critical pieces of logic are absent from the current implementation. These gaps prevent the system from being fully functional.

### 2.1. Score Persistence and Aggregation

- **No Score Saving Mechanism:** The judge's dashboard (`js/dashboards/judge/judge.js`) captures score inputs but only logs them to the browser's console. There is no logic to save these scores to `localStorage` or any other persistent storage. As a result, the data flow is broken, and the rest of the application cannot access or display the results.
- **No Score Aggregation Logic:** The application lacks the logic to aggregate scores. The system needs to calculate segment scores from individual criteria and then calculate a final round score from all of its segments.

### 2.2. Tie-Breaking Logic

- **Ambiguous Rankings:** The system does not have a defined tie-breaking mechanism. If two or more contestants have the same score, their ranking is not deterministic, which could lead to incorrect advancements.

### 2.3. Final Winner Determination

- **Undefined Winner Logic:** There is no logic to determine the final winner of the pageant. The `scoring-module.js` attempts to display a winner, but the data it relies on is never calculated or stored.

### 2.4. Audience Voting

- **Unimplemented Feature:** While the UI in `competition-module.js` allows for a "Judge + Audience" scoring method, there is no corresponding implementation to collect or incorporate audience votes into the final scores.

## 3. Conflicting UI Behaviors

There are UI elements and options that suggest functionality that doesn't exist, which could lead to confusion for the Event Manager.

### 3.1. "Judge + Audience" Scoring Method

- **Misleading Option:** The Event Manager can select a "Judge + Audience" scoring method when creating a segment. This option implies that audience votes will be collected and factored into the scores, but the system has no functionality to support this. The weights are hardcoded to 80% judge and 20% audience, but this is never used.

## 4. Questions for the Developer

To resolve these ambiguities and guide backend development, the following questions need to be addressed:

1.  **Score Persistence:** What is the intended method for persisting scores? Should they be saved in `localStorage` per judge and then aggregated, or should they be sent to a backend service?
2.  **Score Aggregation:** How should scores be aggregated from criteria to segments, and from segments to a final round score? Is it a simple sum, or are there other factors to consider?
3.  **Tie-Breaking:** What is the desired logic for breaking ties? Should it be based on specific criteria scores, judge's preference, or another method?
4.  **Final Winner:** How is the overall pageant winner determined? Is it based on the final round score alone, or a cumulative score from all rounds?
5.  **Audience Voting:** What is the priority for implementing audience voting? If it's a priority, how should audience scores be collected and integrated into the total score?
6.  **Leaderboard Logic:** The main leaderboard is hardcoded to look for rounds named "prelim," "semi," and "final." How should it handle pageants with different round structures or naming conventions?
