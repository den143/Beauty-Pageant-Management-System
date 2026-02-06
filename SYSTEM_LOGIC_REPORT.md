# System Logic Audit Report - BPMS

## Assumed Rules

### 1. Round Progression & Structure
- **Hierarchy**: The competition is structured as Event -> Rounds -> Segments -> Criteria.
- **Sequencing**: Rounds are executed in a sequence defined by an `order` property (numeric).
- **Round Status**: Rounds have two primary statuses: `Draft` and `Locked`. A round must be set to `Locked` to be visible to judges and for scores to be processed.
- **Round Activation**: Only one round is intended to be "active" for judging at a time. The current logic in the Judge Panel selects the first "Locked" round it finds.

### 2. Scoring & Weights
- **Segment Weights**: Each round consists of one or more segments. The total weight (`percent`) of all segments in a round must sum to exactly 100%.
- **Criteria Points**: Each segment contains multiple criteria. The total `points` for all criteria within a segment must sum to exactly 100.
- **Scoring Methods**:
  - `Judge`: Scoring is determined solely by judge input (100% weight).
  - `Judge+Audience`: Scoring is a combination of judge and audience input, currently hardcoded to an 80% judge and 20% audience split.

### 3. Ranking & Advancement
- **Advancement Rule**: Contestants move from one round to the next based on a "Top N" rule, where the top `N` scoring contestants are promoted.
- **Leaderboard Logic**: The system identifies key competition stages by looking for round names containing "prelim", "semi", or "final".

---

## Missing Rules

### 1. Score Aggregation Logic
The current frontend captures raw criteria scores from judges but lacks the logic to:
- Aggregate criteria scores into a segment score.
- Aggregate weighted segment scores into a final round score.
- Persist these aggregated scores into the `bpms_round_scores` key expected by the Result Panel.

### 2. Audience Voting Implementation
While the UI provides a "Vote" button for the audience and segments can be configured for "Judge + Audience" scoring, there is no implementation for:
- Collecting and counting individual audience votes.
- Converting vote counts into a score that contributes to the 20% audience weight.

### 3. Tie-Breaking Mechanism
There is no defined logic for handling tied scores. Currently, ranking is determined by a simple sort, which may lead to non-deterministic behavior when two contestants have the same score.

### 4. Final Winner Determination
The logic for crowning the final winner of the entire pageant (e.g., combining scores from all rounds or just the final round) is not implemented.

---

## Conflicting UI Behaviors & Inconsistencies

- **Hardcoded Rounds**: The Leaderboard module's reliance on specific round names ("prelim", "semi", "final") conflicts with the Event Manager's ability to name rounds arbitrarily.
- **Judge Panel Data Source**: The Judge Panel displays hardcoded contestant names in its HTML template, which does not sync with the dynamic contestants registered in the Event Manager.
- **Round Locking**: A round must be "Locked" to be judged, but the UI sometimes allows editing segments even if a round is supposedly in a non-draft state (though some buttons are disabled).

---

## Questions for the Developer

1. Should the final winner be determined solely by the scores in the "Final" round, or is there a cumulative score across all rounds?
2. How should ties be handled if they occur at the "Top N" cutoff?
3. Is the 80/20 Judge/Audience split intended to be configurable per segment, or is it a global system rule?
4. Should there be a "Judge Coordinator" step to "Open" a round for judging, or is "Locked" status sufficient?
