# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the existing codebase, the following system rules are inferred:

- **Competition Structure:**
    - The competition is hierarchical: **Rounds** contain **Segments**, and **Segments** contain **Criteria**.
    - The weights of **Segments** within a **Round** must sum to 100%.
    - The points for **Criteria** within a **Segment** must also sum to 100.
- **Scoring:**
    - Scores are captured at the **Criteria** level for each contestant.
    - The system supports two scoring methods: "Judge only" and "Judge + Audience."
    - In the "Judge + Audience" method, the judge's score is weighted at 80%, and the audience's score is weighted at 20%.
- **Advancement:**
    - Contestants advance between rounds based on a "Top N" rule, where a specified number of top-scoring contestants from one round move to the next.
    - A round is considered "Final" when the "Top N" is set to 1.
- **Data Persistence:**
    - All application state, including event structure, scores, and user data, is stored in the browser's `localStorage`.
    - Data is scoped by an event ID, with a "default" ID used when no event is active.

## 2. Missing Rules & Logic

The following critical functionalities are either incomplete or entirely absent:

- **Score Aggregation & Persistence:**
    - The judge's dashboard captures scores but only logs them to the console; there is no mechanism to save these scores to `localStorage`.
    - There is no logic to aggregate the individual criteria scores into a segment score, or the segment scores into a total round score. The `scoring-module.js` reads pre-calculated round scores from `localStorage`, but the calculation itself is missing.
- **Tie-Breaking Mechanism:**
    - The system lacks a defined process for handling ties in scores. This will lead to non-deterministic rankings and ambiguous advancements.
- **Overall Winner Determination:**
    - The logic for determining the final, overall pageant winner is undefined. It is unclear how scores from different rounds (e.g., prelim, semi, final) are combined to produce a single winner.
- **Audience Voting:**
    - While the UI allows for an "Audience" component in scoring, there is no implementation for collecting or incorporating audience votes.

## 3. Conflicting UI Behaviors & Ambiguities

The following areas present conflicts between the user interface and the underlying logic:

- **"Judge + Audience" Scoring:**
    - The Event Manager can select a "Judge + Audience" scoring method, but this choice has no effect on the application's behavior, as the audience voting and score integration are not implemented.
- **Hardcoded Leaderboard Rounds:**
    - The main leaderboard is hardcoded to display rounds named "prelim," "semi," and "final." If the Event Manager creates rounds with different names, they will not be displayed on the leaderboard correctly.
- **"Scored" Status on Judge's Dashboard:**
    - When a judge scores a contestant, the UI updates to show a "Scored" status. However, since the scores are not persisted, this status is misleading and will be lost on a page refresh.

## 4. Questions for the Developer

To ensure the system aligns with your vision, please clarify the following points:

1.  **Tie-Breaking:** What is the desired logic for breaking ties? Should it be based on a specific segment's score, a judge's preference, or another metric?
2.  **Final Winner Calculation:** How should the overall winner be determined? Is it based on the final round's score alone, or a weighted average of all rounds?
3.  **Audience Score Integration:** How should audience scores be captured and calculated? Is it a single score per contestant, or is it broken down by criteria?
4.  **Score Data Flow:** Can you confirm that the intended data flow is for the judge's dashboard to write scores to `localStorage`, which the scoring module then reads to calculate and display results?