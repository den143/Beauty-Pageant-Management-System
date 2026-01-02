# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the analysis of the frontend code, the following system rules are inferred:

### Competition Structure
- The competition is event-based, with all data scoped by an `eventId`.
- The structure is hierarchical: **Rounds > Segments > Criteria**.
- **Rounds**:
    - Have a defined `order` for progression.
    - Can be in a "Draft" or "Locked" state. A round must be "Locked" for its scores to be considered final.
    - Can have "Audience Voting" enabled, although the implementation is missing.
- **Segments**:
    - Are weighted within a round, and the sum of all segment `percent` values must equal 100 for a round to be locked.
    - Can be "Active" or "Inactive".
- **Criteria**:
    - Are defined within a segment, and the sum of their `points` must equal 100 for that segment's setup to be valid.

### Scoring
- **Scoring Method**: The UI supports "Judge only" and "Judge + Audience" scoring. When "Judge + Audience" is selected, a hardcoded weight of 80% for judges and 20% for the audience is applied.
- **Score Input**: The judge's dashboard is designed to input scores for each criterion using sliders.
- **Score Aggregation**: The system *should* aggregate scores from the criteria level up to the segment, then the round, and finally to an overall leaderboard.

### Ranking & Advancement
- **Round Results**: The "Round Results" tab ranks contestants based on their total score for that specific round.
- **Advancement**: A "Top N" rule is used for advancement, where the `top_n` contestants from a round move to the next.
- **Leaderboard**: A main leaderboard exists to display scores from rounds named "prelim", "semis", and "final". The logic specifically looks for these names.

## 2. Missing Logic

- **Score Persistence**: The most critical missing piece is that the Judge dashboard **does not save scores to `localStorage`**. The `saveScore()` function in `js/dashboards/judge/judge.js` only logs the scores to the console. This breaks the entire data flow, as the scoring and results modules have no data to display.
- **Audience Voting**: There is no implementation for collecting or incorporating audience votes. The UI option exists, but the backend logic is absent.
- **Tie-Breaking**: No tie-breaking mechanism is defined. If two contestants have the same score, their ranking is ambiguous, which can affect advancement.
- **Final Winner Calculation**: The logic for determining the final, overall pageant winner is not implemented. The leaderboard shows a "Winner" status, but how that status is achieved is not defined in the code.
- **Score Aggregation**: While the data structure implies a score aggregation model, the actual code to calculate `totalScore` for a round from individual segment scores is missing from the judge's dashboard logic.

## 3. Conflicting UI Behaviors

- The "Judge + Audience" scoring option is presented in the UI but is non-functional, which could be misleading.
- The leaderboard is hardcoded to look for specific round names ("prelim", "semis", "final"). If the event manager names the rounds differently (e.g., "Round 1", "Round 2"), the leaderboard will not display any scores.

## 4. Questions for the Developer

- What is the intended data flow for saving scores from the judge's perspective? Should each judge's scores be saved individually, or should they be aggregated before being saved?
- How should tie-breaking be handled? (e.g., highest score in a specific segment, judge's preference, etc.)
- What is the formula for calculating the final winner? Is it based on the final round's score, or a weighted average of all rounds?
- What are the plans for implementing audience voting? Will it be a simple poll, or a more complex system?
