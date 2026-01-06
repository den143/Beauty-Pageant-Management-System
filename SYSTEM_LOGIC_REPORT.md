# System Logic Audit Report

## 1. Assumed Rules

Based on the frontend code, the following system rules are inferred:

### 1.1. Competition Structure
- The pageant is structured hierarchically: **Events -> Rounds -> Segments -> Criteria**.
- All application state (event structure, scores, etc.) is stored in the browser's `localStorage`.
- Data is scoped by an event ID, with `'default'` used as a fallback.

### 1.2. Round Management
- Rounds have a defined `order` which dictates their sequence.
- A round's structure can be **Locked** to prevent further changes. This is a prerequisite for a round to be considered "active" for judging.

### 1.3. Scoring
- **Segment Weighting:** The total percentage weight of all `Segments` within a `Round` must sum to exactly 100%.
- **Criteria Points:** The total points of all `Criteria` within a `Segment` must sum to exactly 100.
- **Scoring Method:** Segments can be scored by a "Judge only" or a "Judge + Audience" method.
- **Hardcoded Weights:** For the "Judge + Audience" method, the weights are fixed at 80% for the judge's score and 20% for the audience's score.

### 1.4. Advancement & Ranking
- **Contestant Advancement:** Contestants advance between rounds based on a **"Top N"** rule, where `N` is a configurable number for each round.
- **Leaderboard Display:** The main leaderboard is hardcoded to display scores for rounds specifically named "prelim", "semis", and "final".

## 2. Missing Logic / Ambiguities

### 2.1. Score Calculation & Aggregation
- **Critical Gap:** The Judge dashboard (`js/dashboards/judge/judge.js`) captures score inputs but **only logs them to the console**. It does not persist them to `localStorage`.
- **Data Flow Interruption:** Because judge scores are not saved, the entire scoring and results display system is non-functional. The Event Manager's results panel reads from `localStorage` keys that are never written to.
- **No Score Aggregation:** There is no logic to calculate a contestant's total score for a round by aggregating the weighted scores from each segment.

### 2.2. Audience Voting
- While the UI allows for a "Judge + Audience" scoring method, there is **no implementation for collecting or incorporating audience votes**.

### 2.3. Tie-Breaking
- The system lacks a defined tie-breaking mechanism. If two contestants have the same score, their ranking is non-deterministic, which could lead to incorrect advancements.

### 2.4. Final Winner Determination
- The logic for determining the final, overall pageant winner is undefined and unimplemented.

## 3. Conflicting UI Behaviors

- **"Judge + Audience" Scoring:** The Event Manager UI allows for selecting a "Judge + Audience" scoring method, but this has no functional effect as there is no backend or audience voting mechanism. This creates a misleading user experience.
- **Leaderboard Rigidity:** The leaderboard's hardcoded dependency on rounds named "prelim", "semis", and "final" means that pageants with differently named rounds will not display correctly.

## 4. Questions for the Developer

1.  **Score Persistence:** What is the intended mechanism for saving scores from the Judge dashboard to `localStorage`?
2.  **Score Calculation:** How should segment scores be weighted and aggregated to produce a total score for a round?
3.  **Audience Voting:** How is audience voting intended to work? Is there a plan for an audience-facing interface to submit votes?
4.  **Tie-Breaking:** What is the desired rule for breaking ties between contestants with identical scores? (e.g., highest score in a specific segment, judge's discretion, etc.)
5.  **Final Winner:** How is the overall pageant winner determined? Is it based on the final round's score, or a cumulative score from all rounds?
