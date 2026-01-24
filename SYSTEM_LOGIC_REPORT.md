# SYSTEM_LOGIC_REPORT.md

## 1. Assumed System Rules

Based on the frontend code analysis, the following system rules are inferred:

### Competition Structure
- **Hierarchy**: The competition is structured hierarchically: **Rounds** contain **Segments**, and **Segments** contain **Criteria**.
- **Rounds**:
    - Have a `name` and an `order`.
    - Can be in a `Draft` or `Locked` state. Segments and criteria can only be modified in the `Draft` state.
    - Support a `Top N` advancement rule, where a specified number of top-scoring contestants from that round advance to the next.
    - Can have audience voting `Enabled` or `Disabled`.
- **Segments**:
    - Each segment is assigned a percentage weight, and the sum of all segment percentages within a round **must equal 100%** for the round to be lockable.
    - Can use one of two scoring methods: `Judge only` or `Judge + Audience`.
    - If `Judge + Audience` is selected, the weights are hardcoded to **80% Judge** and **20% Audience**.
- **Criteria**:
    - Each criterion is assigned a point value, and the sum of all criteria points within a segment **must equal 100** for the segment to be considered valid.

### Scoring
- **Judge Input**: The judge's dashboard (`judge.js`) is designed to capture scores for each criterion using sliders. The raw score for a criterion is an integer value from 0 to the maximum points defined for that criterion.
- **Data Storage**: All application state—including competition structure, contestants, and scores—is stored in `localStorage`. Data is prefixed with `bpms_` and often scoped by an event ID (e.g., `bpms_rounds_<eventId>`).

### Leaderboard & Results
- **Round Results**: The system can display results on a per-round basis, ranking contestants by a `totalScore`.
- **Overall Leaderboard**: The main leaderboard is hardcoded to look for rounds specifically named `prelim`, `semi`, and `final` to display a progressive view of the competition.

## 2. Missing Rules & Logic

The most critical finding is that while the UI *collects* all the necessary inputs to define the competition, **no actual score calculation or aggregation logic exists**. The system is a facade that captures judge scores but does not process them into meaningful results.

- **No Score Aggregation**: The `judge.js` file logs scores to the console but **does not save them to `localStorage`**. As a result, the `scoring-module.js` has no data to display, and the leaderboard is always empty or showing stale data.
- **No Final Score Calculation**: There is no logic to:
    - Sum the criteria scores to get a segment score for a contestant.
    - Apply the segment percentage weights to calculate a weighted round score.
    - Incorporate the 80/20 judge/audience weighting.
- **No Advancement Logic**: The `Top N` advancement rule is defined in the UI, but there is no code to identify the top contestants and move them to the next round.
- **No Tie-Breaking Mechanism**: If two contestants have the same score, their ranking is not deterministic. The `sort((a,b) => b.score - a.score)` function in `scoring-module.js` means that their order can be arbitrary in a tie.
- **No Audience Voting Implementation**: The UI allows enabling audience voting, but there is no mechanism to collect, store, or factor audience votes into the score.
- **Undefined Final Winner**: There is no logic to determine the overall pageant winner after the final round.

## 3. Conflicting UI Behaviors & Ambiguities

- **Leaderboard Rigidity**: The leaderboard in `scoring-module.js` is hardcoded to recognize rounds named "prelim," "semi," and "final." If the event manager names the rounds differently (e.g., "Round 1," "Top 10," "Coronation Night"), the leaderboard will fail to display any scores.
- **Ambiguous "Active" Round for Judges**: The `judge.js` file attempts to infer the active round by looking for the first "Locked" round. This is ambiguous if multiple rounds are locked or if none are. The system needs an explicit "Set as Active" flag that the event manager can control.
- **Incomplete Data in `localStorage`**: The system relies entirely on `localStorage` as a database. However, the judge's scores, the most critical piece of data, are never persisted, leading to a complete breakdown in the data flow.

## 4. Questions for the Developer

1.  **Tie-Breaking**: What is the desired rule for breaking ties? (e.g., highest score in a specific segment, judge's preference, etc.)
2.  **Audience Voting**: How is audience voting intended to work? Will it be through a separate interface? How are votes collected and tallied?
3.  **Final Winner Calculation**: How is the final winner determined? Is it based solely on the final round score, or is it a cumulative score from all rounds?
4.  **Score Auditing**: Is there a requirement to track which judge submitted which score? The current system aggregates scores without preserving the individual judge's input.
5.  **Data Persistence**: The current reliance on `localStorage` is fragile. Is the plan to eventually move to a proper backend database? This is critical for data integrity and scalability.
