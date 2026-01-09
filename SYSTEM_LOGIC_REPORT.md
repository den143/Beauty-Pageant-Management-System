# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the current codebase, the following system rules are inferred:

### Competition Structure
- **Hierarchical Model**: The competition is structured hierarchically: **Rounds > Segments > Criteria**.
- **Round Ordering**: Rounds are executed in a sequence determined by an `order` property.
- **Segment Weighting**: Segments within a round contribute to the total score based on a percentage weight. The sum of these weights **must equal 100%** before a round can be "Locked".
- **Criteria Point System**: Criteria within a segment have point values that **must sum to 100**.

### Scoring & Advancement
- **Round Locking**: A round's structure must be "Locked" before scoring can begin. This prevents changes to segments and criteria mid-competition.
- **Advancement Rule**: Contestants advance from one round to the next based on a "Top N" rule, where 'N' is a configurable number for each round.
- **Scoring Method**: Scoring can be configured per-segment to be "Judge Only" or "Judge + Audience".
- **Audience Weighting**: In "Judge + Audience" mode, the UI suggests a hardcoded 80% weight for judge scores and 20% for audience scores.

### Data Persistence
- **LocalStorage as Database**: The application uses `localStorage` as its primary data store. All data, including rounds, segments, criteria, and scores, is stored in keys prefixed with `bpms_`.
- **Event Scoping**: Most data is scoped to an `eventId`, allowing for multiple, distinct pageant setups.

## 2. Missing Rules

The following critical logic appears to be missing from the system:

- **Score Persistence**: The Judge Dashboard (`js/dashboards/judge/judge.js`) **does not save scores** to `localStorage`. The `saveScore` function only logs the scores to the console. This is a **critical gap** that prevents the rest of the system from functioning.
- **Score Aggregation**: There is no logic to aggregate individual judge scores into a single, final score for each contestant in a segment.
- **Audience Voting Mechanism**: The UI allows for a "Judge + Audience" scoring method, but there is no mechanism for collecting or recording audience votes.
- **Tie-Breaking**: No tie-breaking mechanism is defined. If two contestants have the same score, their ranking is ambiguous, which could affect advancement.
- **Final Winner Determination**: The system displays a "Final Winner" in the UI, but there is no logic to determine who this winner is. It's unclear if it's the winner of the final round or based on an aggregate score.

## 3. Conflicting UI Behaviors

- **Hardcoded Round Names**: The main leaderboard (`js/dashboards/event-manager/scoring-module.js`) is hardcoded to look for rounds named "prelim", "semi", and "final". If the user names their rounds differently (e.g., "Round 1"), the leaderboard will not display their scores.
- **Static Judge Progress**: The Judge Dashboard displays a static "0/5 Complete" progress indicator, which does not reflect the actual number of contestants scored.

## 4. Questions for the Developer

1. **Score Submission**: What is the intended workflow for judges submitting scores? Should scores be saved to `localStorage` immediately, or is there a planned "submit" step?
2. **Audience Participation**: How is audience voting intended to work? Will it be a separate interface? How are the results combined with judge scores?
3. **Tie-Breaking**: What should happen in the event of a tie? Should it be based on a specific criterion score, or another metric?
4. **Overall Winner**: How is the final winner of the pageant determined? Is it based on the final round's score, or a cumulative total?
5. **Data Integrity**: Since all data is in `localStorage`, is there a plan for backing up or exporting the complete state of a pageant?
