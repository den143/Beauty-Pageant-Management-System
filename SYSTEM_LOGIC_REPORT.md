# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are assumed to be in place:

### 1.1. Competition Structure

*   **Hierarchical Model:** The competition is structured hierarchically: **Rounds** contain **Segments**, and **Segments** contain **Criteria**.
    *   *File:* `js/dashboards/event-manager/competition-module.js`
*   **Segment Weighting:** The sum of all segment `percent` values within a single round **must equal 100%** before the round can be "Locked".
    *   *File:* `js/dashboards/event-manager/competition-module.js` (inferred from `updatePercentStatus` function)
*   **Criteria Point System:** The sum of `points` for all criteria within a single segment **must equal 100** before the parent round can be "Locked".
    *   *File:* `js/dashboards/event-manager/competition-module.js` (inferred from `updatePercentStatus` and `handleCriteriaSubmit` functions)

### 1.2. Advancement and Progression

*   **"Top N" Advancement:** Contestants advance from one round to the next based on a "Top N" rule, where 'N' is a configurable number of top-scoring contestants.
    *   *File:* `js/dashboards/event-manager/event-manager.js` (in `handleRoundSubmit`)
*   **Round Locking:** A round must be "Locked" to be considered complete and ready for scoring. This prevents further changes to its structure (segments and criteria).
    *   *File:* `js/dashboards/event-manager/competition-module.js` (in `lockSelectedRound`)

### 1.3. Scoring

*   **Judge and Audience Scoring:** The UI allows for a scoring method that combines Judge and Audience scores. A hardcoded weight of 80% for judges and 20% for the audience is defined when this option is selected.
    *   *File:* `js/dashboards/event-manager/event-manager.js` (in `handleRoundSubmit`)
*   **Leaderboard Logic:** The main leaderboard is hardcoded to recognize and display scores for rounds named "prelim", "semi", and "final".
    *   *File:* `js/dashboards/event-manager/scoring-module.js` (in `categorizeRounds` and `renderLeaderboard`)

### 1.4. Data Storage

*   **LocalStorage Dependency:** All application state, including event structure, contestant data, and scores, is stored in the browser's `localStorage`. Keys are prefixed with `bpms_` and are often scoped by an `eventId`.
    *   *Files:* `js/dashboards/event-manager/event-manager.js`, `js/dashboards/event-manager/competition-module.js`, `js/dashboards/judge/judge.js`

## 2. Missing Rules

The following critical logic components are missing from the system, preventing it from functioning as a complete scoring and ranking application.

### 2.1. Score Aggregation and Persistence

*   **No Score Persistence:** The Judge dashboard captures score inputs but only logs them to the console. There is no mechanism to save or persist these scores to `localStorage` or any other data store. This is the primary reason the scoring system is non-functional.
    *   *File:* `js/dashboards/judge/judge.js` (in `saveScore` function)
*   **No Score Aggregation Logic:** The `scoring-module.js` is responsible for displaying scores and the leaderboard, but it only reads pre-calculated data from `localStorage`. The actual score calculation and aggregation logic is missing from the system.

### 2.2. Ranking and Tie-Breaking

*   **No Tie-Breaking Mechanism:** The system lacks a defined mechanism for handling ties in scores. This makes the "Top N" advancement rule non-deterministic and can lead to ambiguous or incorrect contestant advancements.

### 2.3. Audience Participation

*   **No Audience Voting Implementation:** While the UI allows for an 80/20 Judge/Audience split, there is no implementation for collecting, storing, or incorporating audience votes into the final scores.

### 2.4. Final Winner Determination

*   **Undefined Winner Logic:** The logic for determining the final, overall pageant winner is undefined. It is unclear how scores from different rounds ("prelim", "semi", "final") are to be combined or weighted to produce a single winner.

## 3. Conflicting UI Behaviors

*   **"Judge + Audience" Scoring Method:** The UI allows the Event Manager to select a "Judge + Audience" scoring method, which implies this functionality exists. However, the backend logic to support this feature is completely missing.
*   **Hardcoded Leaderboard:** The leaderboard is hardcoded to display rounds named "prelim", "semi", and "final". This conflicts with the flexible round creation feature, as rounds with different names will not be displayed on the leaderboard.

## 4. Questions for the Developer

1.  **Tie-Breaking:** How should ties be resolved? Should there be a specific tie-breaking criterion (e.g., highest score in a particular segment), or should this be handled manually?
2.  **Audience Voting:** What is the intended workflow for audience voting? How should votes be collected, authenticated (e.g., one vote per person), and weighted?
3.  **Overall Winner Calculation:** How should the final winner be determined? Are scores from all rounds cumulative, or does only the final round score matter?
4.  **Data Persistence:** Is `localStorage` the intended final data store for this application? If not, what is the plan for backend integration and data persistence?
5.  **Score Validation:** What validation rules should be applied to scores submitted by judges? Are there any constraints on score distribution or variance?
6.  **Incomplete Scores:** How should the system handle situations where a judge has not submitted scores for all contestants in a segment?
