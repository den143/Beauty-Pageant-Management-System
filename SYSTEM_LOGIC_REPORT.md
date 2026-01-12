# SYSTEM_LOGIC_REPORT.md

This document outlines the inferred system logic, missing rules, and inconsistencies found in the BPMS frontend codebase.

## 1. Assumed Rules (Based on Code Implementation)

### 1.1. Competition Structure
- **Hierarchical Structure:** The competition is organized into a hierarchy: **Rounds -> Segments -> Criteria**.
- **Segment Weighting:** The total weight of all `Segments` within a single `Round` must sum to exactly **100%**. The UI enforces this before a round can be "Locked".
- **Criteria Point Distribution:** The total points of all `Criteria` within a single `Segment` must sum to exactly **100**. The UI enforces this.
- **Data Storage:** All competition structure data (Rounds, Segments, Criteria) is stored in `localStorage` with keys prefixed by `bpms_`.

### 1.2. Scoring
- **Judge-Only Scoring:** The default scoring method is "Judge Only", where a judge's scores directly determine the outcome.
- **Audience Voting (UI only):** The UI allows for a "Judge + Audience" scoring method with a hardcoded **80% Judge / 20% Audience** weighting. However, there is no implementation for collecting or incorporating audience votes.
- **Score Input:** Judges input scores for each criterion using a slider, and the total score for a segment is the sum of the points awarded for each criterion.

### 1.3. Round & Advancement Logic
- **Round Locking:** A `Round` must be "Locked" for its scores to be considered in the results. A round can only be locked if the segment percentages and criteria points are correctly configured (sum to 100).
- **Advancement Rule:** The only defined advancement rule is "Top N", where a specified number of top-scoring contestants from a round advance to the next.
- **Leaderboard Logic:** The main leaderboard is hardcoded to look for rounds named "prelim", "semi", and "final". It displays scores for these specific rounds.

## 2. Missing Logic & Gaps

- **Score Aggregation:** The `judge.js` file captures score inputs and logs them to the console, but **it does not save the scores to `localStorage`**. This is a critical gap, as the `scoring-module.js` relies on `localStorage` to calculate and display results. The entire data flow from judge to leaderboard is broken.
- **Final Winner Calculation:** There is no defined logic for determining the final, overall winner of the pageant. The `scoring-module.js` attempts to load a final winner from `localStorage`, but there is no code that calculates or sets this value.
- **Audience Voting Mechanism:** While the UI allows for selecting "Judge + Audience" scoring, there is no functionality to:
    - Collect audience votes.
    - Store audience votes.
    - Calculate a weighted score based on audience input.
- **Tie-Breaking:** There is no defined tie-breaking mechanism. If two contestants have the same score, their ranking is ambiguous, which could affect the "Top N" advancement rule.

## 3. Inconsistencies & Ambiguities

- **Active Round for Judges:** The logic for determining the active round for a judge is ambiguous. `judge.js` attempts to find the first "Locked" round, but this is not a reliable method if multiple rounds are locked or if the pageant is not following a linear progression.
- **"Scored" State:** The judge's dashboard visually marks a contestant as "scored" after a judge submits a score. However, this state is not persisted and is lost on page reload.
- **Data Dependency:** The entire application's state is shared via `localStorage`. This creates a fragile dependency between different dashboards (e.g., `event-manager` and `judge`) and makes the system prone to errors if data is not in the expected format.

## 4. Questions for the Developer

1. **Score Persistence:** What is the intended mechanism for saving scores from the judge's dashboard to `localStorage` so they can be processed by the scoring module?
2. **Final Winner Logic:** How should the final winner of the pageant be determined? Is it based on the final round score, a cumulative score, or another method?
3. **Tie-Breaking Rules:** What are the rules for breaking ties in scores, both within a single round and for the final winner?
4. **Audience Voting:** Is the "Judge + Audience" feature a priority? If so, what is the intended workflow for collecting and tabulating audience votes?
5. **Active Round Definition:** How should the system determine which round is currently active for judges to score? Should this be an explicit setting controlled by the Event Manager?
