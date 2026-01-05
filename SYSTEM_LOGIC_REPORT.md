# SYSTEM_LOGIC_REPORT.md

This report outlines the inferred system rules, identifies missing logic and inconsistencies, and raises questions for the developer based on an analysis of the frontend codebase.

## 1. Assumed System Rules

Based on the code in `js/dashboards/`, the following rules are assumed to govern the pageant logic:

### 1.1. Competition Structure
- The competition is organized into a hierarchy of **Events -> Rounds -> Segments -> Criteria**.
- **Rounds** are ordered sequentially.
- **Segments** within a round have a percentage weight, and the sum of these weights for all segments in a round must equal 100%.
- **Criteria** within a segment have a point value, and the sum of these points for all criteria in a segment must equal 100.

### 1.2. Scoring
- Judges score contestants based on the defined **Criteria** for each **Segment**.
- The total score for a contestant in a segment is the sum of the points awarded for each criterion.
- A segment can be configured for "Judge Only" or "Judge + Audience" scoring.
- When "Judge + Audience" is selected, the scoring is hardcoded to an 80% weight for the judge's score and 20% for the audience's score.

### 1.3. Advancement
- Contestant advancement from one round to the next is determined by a "Top N" rule, where 'N' is a configurable number of top-scoring contestants who advance.
- The leaderboard is hardcoded to display rounds named "prelim", "semi", and "final".

### 1.4. Data Management
- The application state (events, rounds, segments, criteria, contestants, scores) is persisted in the browser's `localStorage`.
- Data is keyed with a `bpms_` prefix and is often scoped by an event ID.

## 2. Missing Rules & Logic

The following logic is either missing from the codebase or not implemented:

### 2.1. Score Persistence
- The Judge Dashboard (`js/dashboards/judge/judge.js`) **does not save scores** to `localStorage`. It only logs them to the console. This is a critical break in the data flow, as the Scoring Module (`js/dashboards/event-manager/scoring-module.js`) relies on `localStorage` to display results.

### 2.2. Score Aggregation
- There is no logic to aggregate individual judge scores into a single, final score for a contestant in a segment.
- There is no logic to calculate a contestant's total score for a round by combining the weighted scores from each segment.

### 2.3. Audience Voting
- While the UI allows for selecting a "Judge + Audience" scoring method, there is no implementation for capturing or processing audience votes.

### 2.4. Tie-Breaking
- There is no defined mechanism for breaking ties in scores. This will lead to ambiguity in ranking and advancement.

### 2.5. Final Winner Determination
- There is no logic to determine the final, overall winner of the pageant. The system can identify round winners, but not the ultimate winner.

## 3. Conflicting UI Behaviors & Inconsistencies

- The UI in the Event Manager dashboard allows for the configuration of "Judge + Audience" scoring, but the rest of the application does not support this feature. This creates a misleading user experience.
- The leaderboard is hardcoded to look for specific round names ("prelim", "semi", "final"), which makes it inflexible. If a user names their rounds differently (e.g., "Round 1"), the leaderboard will not display the data correctly.

## 4. Questions for the Developer

1.  **Score Aggregation:** How should scores from multiple judges be aggregated? (e.g., average, mean, trimmed mean?)
2.  **Audience Voting:** What is the intended mechanism for collecting audience votes?
3.  **Tie-Breaking:** What is the desired logic for breaking ties? (e.g., use a specific segment's score as a tie-breaker, or allow for manual override?)
4.  **Final Winner:** How should the final winner be determined? (e.g., highest score in the final round, or a cumulative score across all rounds?)
5.  **Data Flow:** Was the intention for the Judge Dashboard to write scores directly to `localStorage`, or was a different data flow envisioned?

This report should serve as a guide for further development and to ensure that the backend implementation aligns with a clear and consistent set of rules.
