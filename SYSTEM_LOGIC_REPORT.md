# System Logic Report

This document outlines the assumed, missing, and conflicting system rules inferred from the frontend codebase.

## Assumed Rules

### Competition Structure
- A competition event is the top-level container.
- An event consists of one or more **Rounds**.
- Each Round has a defined advancement rule:
    - **Top N**: A specified number of top-scoring contestants advance.
    - **Final**: Only the top contestant advances (winner).
- Each Round contains one or more **Segments** (e.g., Evening Gown, Swimsuit).
- The sum of all Segment weights within a Round must equal 100%.
- Each Segment contains one or more **Criteria**.
- The sum of all Criteria points within a Segment must equal 100.

### Scoring
- Scores are entered for each Criterion within a Segment.
- A Segment can be scored by "Judge only" or "Judge + Audience".
- When "Judge + Audience" is selected, a hardcoded weight of 80% for judges and 20% for the audience is implied, but the underlying calculation is not implemented.

### Ranking and Advancement
- Contestants are ranked based on their total score in a given round.
- Advancement to the next round is determined by the round's advancement rule (e.g., "Top 5").

## Missing Rules

### Core Logic
- **Score Calculation**: There is no client-side logic for calculating segment, round, or overall scores. The system appears to rely on pre-calculated data in `localStorage`.
- **Tie-Breaking**: No tie-breaking mechanism is defined. If two contestants have the same score, their ranking is ambiguous.
- **Audience Voting**: The UI allows for selecting an "Audience" scoring component, but there is no implementation for collecting or tallying audience votes.
- **Final Winner Determination**: The logic for determining the final, overall pageant winner is not defined. It is unclear how scores from different rounds are aggregated to select a final winner.

### Data Flow
- **Score Persistence**: The judge's dashboard (`js/dashboards/judge/judge.js`) only logs scores to the console; it does not save them to `localStorage`, which breaks the data flow for score processing.

## Conflicting UI Behaviors

- The **Leaderboard** in `js/dashboards/event-manager/scoring-module.js` is hardcoded to display rounds named "prelim," "semi," and "final." This conflicts with the dynamic round creation feature, which allows for custom round names.

## Questions for the Developer

1. How should segment, round, and overall scores be calculated and aggregated?
2. What is the desired tie-breaking logic?
3. How should audience votes be collected and incorporated into the scoring?
4. What is the logic for determining the final, overall pageant winner?
5. Is the hardcoded 80/20 judge/audience split intentional, or should it be configurable?
6. Should the leaderboard be updated to dynamically display all rounds, rather than being hardcoded?
