# SYSTEM_LOGIC_REPORT.md

## 1. Assumed System Rules

Based on the analysis of the frontend codebase, the following system rules are inferred:

- **Data Persistence:** The application uses the browser's `localStorage` as its sole database. All application state is stored in keys prefixed with `bpms_`.
- **Competition Structure:** The pageant is structured hierarchically:
    - **Rounds:** Top-level events (e.g., Preliminary, Semi-Finals).
    - **Segments:** Sub-components of a Round (e.g., Evening Gown, Swimsuit). The sum of segment percentages within a round must equal 100%.
    - **Criteria:** Scoring elements within a Segment (e.g., Poise, Confidence). The sum of criteria points within a segment must equal 100.
- **Scoring & Weighting:**
    - A "Judge + Audience" scoring method applies a hardcoded 80% weight to judge scores and 20% to audience scores.
    - A round must be "Locked" before scoring can begin. A round can only be locked if its segment percentages and criteria points are correctly configured (summing to 100%).
- **Advancement:** Contestants advance between rounds based on a "Top N" rule, where a specific number of the highest-scoring contestants move to the next stage.
- **Leaderboard:** The main leaderboard is hardcoded to display scores for rounds specifically named "prelim", "semi", and "final".

## 2. Missing Rules & Logic Gaps

The system has several critical logic gaps that prevent it from functioning as intended:

- **Core Score Persistence:** **(Critical)** The Judge Dashboard (`js/dashboards/judge/judge.js`) does not save scores. The `saveScore` function only logs the captured scores to the browser's console and does not write them to `localStorage`. This is the primary reason the scoring system is non-functional.
- **Score Aggregation:** There is no logic to calculate the `bpms_round_scores` and `bpms_segment_scores` that the `scoring-module.js` needs to display results. The system is designed to read pre-calculated summaries, but the calculation step is completely missing.
- **Audience Voting Mechanism:** While the UI allows selecting an audience voting component, there is no interface for audience members to vote or any logic to collect and integrate these votes.
- **Tie-Breaking Mechanism:** There are no defined rules for handling ties. If multiple contestants have the same score at an advancement cutoff, the system cannot deterministically decide who advances.
- **Final Winner Determination:** The system looks for a `bpms_final_winner` key in `localStorage` but contains no logic to calculate or determine the winner. It's unclear if the winner is based on the final round's score or another metric.

## 3. Conflicting UI Behaviors & Inconsistencies

- **Misleading Judge UI:** The Judge Dashboard appears fully functional, giving judges the impression that their scores are being saved successfully when they are actually being discarded.
- **Hardcoded vs. Dynamic Naming:** The main leaderboard will only function correctly if rounds are named "prelim", "semi", and "final". However, the Event Manager dashboard allows for creating rounds with any name, creating a potential point of failure if the names do not match.
- **Ambiguous Active Round:** The Judge Dashboard automatically selects the first "Locked" round as the active one. If an event manager has locked multiple rounds in preparation, judges may inadvertently score the wrong round.

## 4. Questions for the Developer

1.  **Score Aggregation Formula:** What is the intended formula for aggregating scores from multiple judges into a single segment score? Is it a simple average?
2.  **Tie-Breaking Rule:** What is the desired procedure for resolving a tie in scores at an advancement boundary?
3.  **Final Winner Calculation:** How should the overall pageant winner be determined? Is it based on the highest score in the final round, or a weighted average across all rounds?
4.  **Audience Voting Workflow:** What is the intended user flow for collecting and tallying audience votes?
5.  **Per-Judge Score Tracking:** Is it necessary to track which judge submitted which score, or are anonymous, aggregated scores sufficient?
