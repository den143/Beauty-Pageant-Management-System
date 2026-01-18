# System Logic Report

## Assumed Rules

This section outlines the inferred system logic based on a review of the frontend codebase, primarily from `js/dashboards/event-manager/`, `js/dashboards/judge/`, and `js/main.js`.

### 1. Competition Structure
- **Hierarchy:** The competition structure is hierarchical, flowing from **Rounds** (e.g., Preliminary) to **Segments** (e.g., Evening Gown), and finally to **Criteria** (e.g., Poise).
- **Data Source:** This structure is defined and managed in `competition-module.js` and stored in `localStorage`.

### 2. Weighting and Points System
- **Segment Weighting:** All `Segments` within a single `Round` must have their percentage weights sum up to exactly 100%. A round cannot be "Locked" for judging until this condition is met.
- **Criteria Points:** All `Criteria` within a single `Segment` must have their points sum up to exactly 100. This is a prerequisite for locking a round.

### 3. Round Progression and Status
- **Round Status:** Rounds have a status, primarily `Draft` or `Locked`. A `Draft` round can be edited, while a `Locked` round is considered finalized and ready for judging.
- **Locking Prerequisite:** A round can only be `Locked` if all its segments and criteria meet the 100% and 100-point sum rules, respectively.
- **Active Round for Judging:** The judge's dashboard (`judge.js`) automatically identifies the active round for scoring by looking for a `Locked` round.

### 4. Scoring Method
- **Primary Method:** The default and only fully implemented scoring method is "Judge Only."
- **Hybrid Method (UI Only):** A "Judge + Audience" scoring method is present in the UI. When selected, it hardcodes a weight distribution of 80% for judges and 20% for the audience. However, there is no corresponding logic to capture or process audience votes.

### 5. Contestant Advancement
- **"Top N" Rule:** The system uses a "Top N" rule for contestant advancement, where a specified number of the highest-scoring contestants from one round move to the next.
- **Display Logic:** The `scoring-module.js` uses this `top_n` value to display "Advanced" or "Eliminated" statuses in the round results view.

### 6. Data Storage
- **Persistence Layer:** All application state, including event structure, contestant data, and scores, is persisted in the browser's `localStorage`.
- **Data Scoping:** Data is namespaced using keys prefixed with `bpms_` and is often further scoped by an `eventId` (e.g., `bpms_rounds_<eventId>`).

### 7. Leaderboard Logic
- **Hardcoded Round Names:** The primary leaderboard in `scoring-module.js` is hardcoded to specifically look for and display scores from rounds named "prelim", "semi", and "final". It will not display scores from rounds with different names.

## Missing Rules

This section identifies critical logic that is either completely absent or not implemented, leading to a non-functional scoring and advancement system.

### 1. Score Persistence and Aggregation (Critical)
- **Missing Link:** The Judge Dashboard (`judge.js`) successfully captures score inputs from the UI but **only logs them to the console**. The scores are never saved to `localStorage`.
- **Impact:** This is the primary reason the results and leaderboard sections are always empty. The `scoring-module.js` reads from `localStorage` keys (e.g., `bpms_round_scores_<eventId>_<roundId>`) that are never created, breaking the entire data flow from score entry to results display.
- **Unimplemented Calculation:** There is no logic to aggregate the detailed criteria scores into a weighted segment score, and then into a final round score for each contestant.

### 2. Tie-Breaking Mechanism
- **Ambiguity:** The system uses a "Top N" rule for advancement, which relies on sorting contestants by score. However, there is no defined rule for handling ties.
- **Impact:** If multiple contestants have the same score at the advancement cutoff (e.g., a tie for 5th place in a "Top 5" round), the system cannot deterministically decide who advances. This could lead to incorrect eliminations.

### 3. Final Winner Determination
- **Undefined Logic:** The `scoring-module.js` includes UI elements to display a "Final Winner," but the logic for determining this winner is absent.
- **Impact:** It is unclear how a winner is chosen. The system does not specify whether the winner is based on the final round's score, a cumulative total of all rounds, or another method. The `loadFinalWinner` function reads a `localStorage` key that is never written to.

### 4. Audience Voting Implementation
- **UI Without Logic:** The "Judge + Audience" scoring method can be selected in the UI, but there is no corresponding backend or `localStorage` logic to:
    - Collect votes from the audience dashboard.
    - Store audience votes.
    - Aggregate and weigh audience scores into the final segment score.

### 5. Multi-Judge Score Consolidation
- **Missing Logic:** The system does not define how scores from multiple judges for the same contestant should be consolidated.
- **Impact:** It's unclear if scores should be averaged, if high/low scores should be dropped, or if they should be summed. This is a critical missing piece for any competition with more than one judge.

## Conflicting UI Behaviors

This section highlights areas where the UI implies functionality that is not implemented, creating a confusing user experience.

### 1. "Judge + Audience" Scoring Method
- **The Conflict:** The Event Manager dashboard allows the selection of a "Judge + Audience" scoring method, and even assigns default weights (80/20).
- **The Reality:** This is a UI-only feature. The judge's dashboard does not adjust its behavior based on this setting, and there is no mechanism for audience members to vote. This creates a "dead" feature that has no effect on the outcome.

### 2. Empty Results Panels
- **The Conflict:** The `scoring-module.js` provides a detailed and functional UI for viewing round results, leaderboards, and score breakdowns.
- **The Reality:** These panels are always empty because the prerequisite scoring data is never written to `localStorage`. This gives the impression that the system is broken or that no scores have been submitted, even if judges have entered data.

### 3. Non-Dynamic Leaderboard
- **The Conflict:** The main leaderboard is presented as a central feature for tracking contestant progress throughout the event.
- **The Reality:** The leaderboard is hardcoded to look for rounds named "prelim," "semi," and "final." If the Event Manager names the rounds anything else (e.g., "Round 1," "Quarter-Finals"), the leaderboard will not display their scores, even if the data exists.

## Questions for the Developer

This section lists questions to clarify the intended system behavior and guide future backend development.

1. **Score Aggregation:** What is the intended formula for calculating a segment's total score from its individual criteria scores? Is it a simple sum, or are there other factors involved?

2. **Multi-Judge Consolidation:** When multiple judges score the same segment for the same contestant, how should their scores be consolidated?
    - Should they be averaged?
    - Should the highest and lowest scores be dropped?
    - Is there a different method?

3. **Tie-Breaking:** What is the desired rule for breaking ties?
    - Can we use a specific segment's score as a tie-breaker?
    - Should there be a separate tie-breaking round?
    - Is it acceptable for multiple contestants to advance in the event of a tie?

4. **Final Winner:** How should the final winner of the pageant be determined?
    - Is it based solely on the score from the "Final" round?
    - Is it a cumulative score from all rounds?
    - Is there a weighted average of round scores?

5. **Audience Voting:** What is the intended workflow for audience voting?
    - How do audience members receive the authority to vote (e.g., one vote per ticket)?
    - How are their votes submitted and stored?
    - How should their collective votes be normalized to fit the 20% weight in the "Judge + Audience" model?

6. **Leaderboard Flexibility:** Should the main leaderboard be updated to dynamically display all `Locked` rounds, rather than being hardcoded to "prelim," "semi," and "final"?
