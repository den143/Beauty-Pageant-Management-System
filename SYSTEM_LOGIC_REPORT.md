# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are inferred:

### 1.1. Competition Structure
- **Hierarchy:** The competition is structured hierarchically: **Rounds** contain **Segments**, and **Segments** contain **Criteria**.
- **Weighting:**
    - The weights of **Segments** within a **Round** must sum to 100%.
    - The points for **Criteria** within a **Segment** must sum to 100.

### 1.2. Scoring
- **Judge-Based Scoring:** The primary scoring mechanism is based on scores provided by judges for each criterion.
- **Audience Voting:** The system has UI elements for enabling audience voting, with a hardcoded weight of 80% for judges and 20% for the audience when enabled.

### 1.3. Advancement
- **"Top N" Rule:** Contestant advancement between rounds is determined by a "Top N" rule, where a specified number of top-scoring contestants from one round move to the next.
- **Final Round:** The final round determines the winner.

### 1.4. Data Management
- **`localStorage`:** The application uses `localStorage` as its primary data store to share state between different user dashboards. All data, including event details, competition structure, and scores, is stored in `localStorage`.

## 2. Missing Rules

The following critical logic is missing from the system:

### 2.1. Score Aggregation and Persistence
- **No Score Saving:** The Judge Dashboard (`js/dashboards/judge/judge.js`) captures score inputs but only logs them to the console. There is no logic to save these scores to `localStorage`.
- **No Aggregation Logic:** The system lacks a defined method for aggregating scores when multiple judges are involved. It is unclear if scores should be averaged, summed, or processed in some other way.

### 2.2. Tie-Breaking
- **No Tie-Breaking Mechanism:** There is no defined logic for handling ties in scores. This can lead to ambiguity in ranking and advancement, especially when using the "Top N" rule.

### 2.3. Final Winner Calculation
- **Undefined Winner Logic:** The logic for determining the final, overall pageant winner is not implemented. While the leaderboard displays a "Winner" status, the calculation is missing.

### 2.4. Audience Voting Implementation
- **UI Only:** While the UI allows for enabling audience voting, there is no implementation for collecting or incorporating audience votes into the scoring.

## 3. Conflicting UI Behaviors

The following UI behaviors are in conflict with the underlying logic:

### 3.1. Judge Score Submission
- **False Confirmation:** The Judge Dashboard provides a "Saved!" confirmation after a judge submits scores, but the scores are not actually saved. This is misleading and results in data loss.

### 3.2. Scoring and Results Display
- **Empty State:** The Scoring Module (`js/dashboards/event-manager/scoring-module.js`) is designed to display scores and leaderboards, but since no scores are saved, it will always remain in an empty or incomplete state.

## 4. Questions for the Developer

1.  **Score Aggregation:** How should scores from multiple judges be aggregated? Should they be averaged, summed, or should high/low scores be dropped?
2.  **Tie-Breaking:** What is the rule for breaking ties? (e.g., highest score in a specific segment, judge's rank, etc.)
3.  **Final Winner:** How is the overall winner determined? Is it based on the final round score only, or a cumulative score from all rounds?
4.  **Audience Voting:** What is the intended mechanism for collecting audience votes? (e.g., SMS, web interface, etc.) How should these votes be tallied and combined with judge scores?
5.  **Data Persistence:** Is `localStorage` the intended final solution for data storage, or is a backend database planned? This is crucial for data integrity and scalability.
