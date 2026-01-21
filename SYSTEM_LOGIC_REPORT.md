# System Logic Audit Report

This document outlines the inferred system rules, identifies logical gaps, and raises questions based on a comprehensive analysis of the frontend codebase.

## 1. Assumed System Rules

### 1.1. Competition Structure
- **Hierarchy**: The competition is structured hierarchically: an **Event** contains multiple **Rounds**, each Round contains multiple **Segments**, and each Segment contains multiple **Criteria**.
- **Event Lifecycle**: An event is created and becomes the single "active" event. All subsequent operations by all user roles are scoped to this active event.
- **Rounds**:
    - Each round has a defined order of execution.
    - Rounds can be in a 'Draft' or 'Locked' state. Logic and scoring are only active for 'Locked' rounds.
- **Segments**:
    - Segments represent distinct parts of a round (e.g., "Evening Gown," "Swimsuit").
    - The sum of all segment `percent` values within a single round **must equal 100%**.
- **Criteria**:
    - Criteria are the individual scoring points within a segment (e.g., "Poise," "Confidence").
    - The sum of all criteria `points` within a single segment **must equal 100**.

### 1.2. Contestant Advancement
- **"Top N" Rule**: Contestants advance from one round to the next based on a "Top N" rule, where 'N' is a configurable number of top-scoring contestants for that round.
- **Final Round**: A round can be designated as the "Final" round, which implies a single winner.

### 1.3. Scoring
- **Judge-Based Scoring**: Judges assign scores to contestants for each criterion within a segment.
- **Audience Voting**: The system has a UI provision for "Judge + Audience" scoring, with a hardcoded weight of 80% for judges and 20% for the audience.

### 1.4. Data Flow & State Management
- **LocalStorage as Database**: The entire application state (event details, rounds, segments, criteria, scores, etc.) is persisted in the browser's `localStorage`.
- **Key-Based Scoping**: Data is scoped using keys prefixed with `bpms_`, often including an `eventId` (e.g., `bpms_rounds_<eventId>`).

## 2. Missing Logic & Ambiguities

### 2.1. Critical: Score Persistence and Calculation
- **Missing Score Persistence**: The Judge dashboard (`js/dashboards/judge/judge.js`) captures score inputs but **only logs them to the console**. The scores are never saved to `localStorage`, which breaks the entire data flow.
- **Missing Score Aggregation**: There is no logic to aggregate the individual criteria scores into a segment score, or to combine segment scores (weighted by their percentages) into a final round score for each contestant.
- **Missing Leaderboard Calculation**: The `scoring-module.js` reads pre-calculated round scores from `localStorage` to display the leaderboard, but the logic to calculate and save these scores is completely absent.

### 2.2. Tie-Breaking
- **Undefined Mechanism**: The system lacks any defined mechanism for breaking ties in scores. This will lead to non-deterministic rankings and ambiguous advancements if two or more contestants have the same score.

### 2.3. Final Winner Determination
- **Undefined Logic**: While the UI anticipates a single "Final Winner," there is no logic to determine this winner. It's unclear if the winner is based solely on the final round's score or a cumulative score from all rounds.

### 2.4. Audience Voting
- **Incomplete Feature**: The UI allows selecting a "Judge + Audience" scoring method, but there is no implementation for collecting or incorporating audience votes. The 80/20 weighting is hardcoded in the UI but never used.

## 3. Conflicting UI Behaviors

### 3.1. Hardcoded vs. Dynamic Rounds
- **Hardcoded Leaderboard**: The main leaderboard in `scoring-module.js` is hardcoded to specifically recognize and display rounds named "prelim," "semi," and "final."
- **Dynamic Round Creation**: This conflicts with the Event Manager's ability to create rounds with any name, which would cause the leaderboard to fail.

## 4. Questions for the Developer

1.  **Score Persistence**: What is the intended data structure for storing judge scores in `localStorage`? Should scores be stored per judge, or aggregated directly?
2.  **Score Calculation**: Can you confirm the formula for calculating a contestant's final score for a round? Is it a simple weighted average of the segment scores?
3.  **Tie-Breaking**: What is the desired rule for breaking ties? (e.g., use a specific segment's score, judge's preference, etc.)
4.  **Final Winner**: How should the overall pageant winner be determined? Is it based on the final round score alone, or a cumulative total?
5.  **Audience Voting**: What is the intended workflow for collecting audience votes? Will this be implemented in the future?
6.  **Leaderboard Rounds**: Should the leaderboard be updated to dynamically display all "Locked" rounds, rather than being hardcoded?
