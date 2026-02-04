# SYSTEM_LOGIC_REPORT.md

## Assumed Rules

### Round Progression & Structure
- **Hierarchical Structure**: The competition is organized into Rounds, which contain Segments, which in turn contain Criteria.
- **Ordering**: Rounds are executed in a sequence determined by an `order` property (e.g., 1, 2, 3).
- **Round Locking**: A round must be set to "Locked" status by the Event Manager before it becomes active for judges and its scores can be processed for results.
- **Contestant Eligibility**: Contestants must be registered in the system to appear in scoring modules.

### Scoring & Ranking
- **Weighting**:
    - Within a Round, Segments have percentage weights that must sum to 100%.
    - Within a Segment, Criteria have point values that must sum to 100 points.
- **Scoring Methods**:
    - **Judge Only**: 100% of the segment score comes from judge evaluations.
    - **Judge + Audience**: Currently hardcoded to 80% Judge and 20% Audience weighting.
- **Ranking**: Contestants are ranked based on their total scores within a round.
- **Leaderboard Logic**: The main leaderboard specifically looks for rounds named 'prelim', 'semi', and 'final' to display tiered progress.

### Advancement
- **Top N Rule**: Advancement from one round to the next is determined by a "Top N" rule, where only the top N highest-scoring contestants move forward.

## Missing Rules

- **Tie-Breaking Mechanism**: There is no defined logic for handling identical scores, which leads to non-deterministic rankings when advancing contestants.
- **Audience Vote Collection**: While the 80/20 weighting is defined, the mechanism for collecting and aggregating actual audience votes into the scoring pipeline is missing.
- **Overall Winner Determination**: The logic for declaring a final overall pageant winner (e.g., after the 'final' round) is not explicitly implemented in the codebase.
- **Judge Consistency**: There is no logic to ensure all judges have submitted scores before a round can be closed or results finalized.

## Conflicting UI Behaviors

- **Score Persistence**: `js/dashboards/judge/judge.js` captures scores via sliders but only logs them to the console; it does not persist them to `localStorage`, preventing data from reaching the `ScoringModule`.
- **Hardcoded Data in UI**: Both Judge and Audience HTML files contain hardcoded contestant names (e.g., "Maria Santos", "Ana Garcia") which are not synchronized with the dynamic data managed in the Event Manager dashboard.
- **Round Status Ambiguity**: In the Judge UI, a round is displayed as "Preliminary Round", but the Scoring Module's leaderboard logic specifically expects "prelim" for mapping.

## Questions for the Developer

1. Should the "Judge + Audience" weighting (80/20) be configurable by the Event Manager, or will it remain hardcoded?
2. What is the intended tie-breaking rule? (e.g., highest score in a specific segment, or judge coordinator's decision?)
3. How should audience votes be authenticated? (e.g., one vote per ticket code, or open voting?)
4. Should "Locked" rounds be automatically "Active", or should there be a separate toggle to start/stop a round?
