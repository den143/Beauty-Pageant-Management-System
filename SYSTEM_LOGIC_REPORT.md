# System Logic Report

## 1. Assumed System Rules

### 1.1. Competition Structure
The system is designed with a clear hierarchical structure for competitions:
- **Event:** The top-level container for a single pageant.
- **Rounds:** An event is composed of one or more rounds (e.g., Preliminary, Semi-Finals, Finals).
- **Segments:** Each round consists of one or more segments (e.g., Evening Gown, Swimsuit, Interview).
- **Criteria:** Each segment is scored based on a set of weighted criteria (e.g., Poise, Confidence).

### 1.2. Data Management
- **Storage:** The application is entirely client-side. All event data, including structure, contestants, and scores, is persisted in the browser's `localStorage`.
- **Data Scoping:** Data is scoped by an `eventId` to allow for multiple distinct events, although the UI currently only supports one active event at a time.

### 1.3. Scoring and Weighting
- **Segment Weighting:** The total score for a round is calculated based on the weighted scores of its segments. The weights for all segments within a round must sum to 100%.
- **Criteria Points:** The score for a segment is calculated based on the sum of points awarded for its criteria. The maximum points for all criteria within a segment must sum to 100.
- **Scoring Methods:**
    - **Judge Only:** The score is determined exclusively by judges' input.
    - **Judge + Audience:** A segment's score can be a weighted combination of judge and audience scores. The UI hardcodes this weighting to 80% for judges and 20% for the audience.

### 1.4. Round and Contestant Progression
- **Round Finalization:** An Event Manager must manually "Lock" a round. This action is understood to be a prerequisite for starting the scoring process for that round.
- **Advancement Rule:** Contestant advancement from one round to the next is determined by a "Top N" rule, where a specified number of the highest-scoring contestants move on.

## 2. Missing System Logic

### 2.1. Core Score Calculation Engine
- **Missing Implementation:** The most critical missing component is the logic for calculating scores. The system provides UI for judges to input scores, but this data is never processed, aggregated, or saved.
- **Data Flow Interruption:** The judge's dashboard logs scores to the console but does not write them to `localStorage`, creating a complete break in the application's data flow. The `scoring-module.js` is designed to *read* final scores but has no data to display.

### 2.2. Audience Voting System
- **No Implementation:** While the UI allows for selecting an "Audience" scoring component, there is no corresponding functionality for the audience to view contestants, cast votes, or for the system to receive and tally these votes.

### 2.3. Tie-Breaking Mechanism
- **Undefined Logic:** The system has no defined process for handling ties. The current sorting algorithm is not stable, meaning contestants with identical scores may be ranked arbitrarily, leading to non-deterministic and potentially unfair advancements under the "Top N" rule.

### 2.4. Final Winner Determination
- **Missing Logic:** The application loads a "final winner" from `localStorage` to display on the dashboard, but there is no logic to determine who this winner should be. The calculation method (e.g., final round score vs. cumulative score) is not defined.

## 3. Conflicting UI Behaviors & Inconsistencies

### 3.1. Disconnected Judge and Event Manager Dashboards
- **Data Silo:** The judge's dashboard reads the competition structure but does not communicate scores back to the central `localStorage` repository, rendering it a data dead-end.

### 3.2. Hardcoded Leaderboard Logic
- **Lack of Dynamism:** The main leaderboard in `scoring-module.js` is hardcoded to look for rounds specifically named "prelim," "semis," and "final." This directly conflicts with the system's ability to create custom-named rounds and will cause the leaderboard to fail if different naming conventions are used.

### 3.3. Ambiguous "Locked" Round State
- **Implicit Workflow:** The "Locked" status for a round prevents further edits, but its role as a trigger for the next stage of the competition (i.e., enabling scoring) is not explicitly enforced by the system.

### 3.4. Lack of Score Submission Validation
- **Incomplete Data Risk:** The system does not verify that all judges have submitted scores for all contestants before tabulation can occur. This makes it possible to calculate results based on incomplete or missing data, leading to inaccurate outcomes.

## 4. Questions for the Developer

1.  **Core Scoring Logic:**
    -   Where should the primary score calculation and aggregation logic be implemented? Should this be in a new, dedicated module?
    -   What is the intended `localStorage` data structure for storing individual judge scores, aggregated segment scores, and final round scores?

2.  **Tie-Breaking Mechanism:**
    -   What is the designated procedure for resolving ties? Should it be based on a specific segment's score, a subsequent judge review, or another method?
    -   Does this rule need to be configurable by the Event Manager on a per-round basis?

3.  **Final Winner Determination:**
    -   How is the overall pageant winner determined? Is it based solely on the final round's score, or is it a cumulative total of scores from all rounds?
    -   If scores are cumulative, are all rounds weighted equally?

4.  **Audience Voting Implementation:**
    -   What is the planned workflow for collecting and tallying audience votes? Will there be a separate interface for the audience?
    -   How should audience scores be normalized or aggregated before being combined with the judges' scores?

5.  **Leaderboard and Round Naming:**
    -   Should the main leaderboard be updated to dynamically adapt to the rounds created by the Event Manager, rather than relying on hardcoded names?

6.  **Score Submission and Validation:**
    -   What is the intended process for finalizing scores? Should there be a validation step to ensure all judges have submitted their scores before the system performs any calculations?
    -   How should the system handle a scenario where a judge fails to submit a score for a contestant?
