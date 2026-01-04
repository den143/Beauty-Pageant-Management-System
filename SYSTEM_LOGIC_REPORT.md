# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the analysis of the frontend code, the following system rules are inferred:

*   **Competition Structure**: The pageant is built on a clear hierarchy:
    *   **Rounds**: Ordered stages of the competition (e.g., Preliminary, Semi-Finals).
    *   **Segments**: Weighted components within a Round (e.g., Evening Gown, Interview). The sum of segment weights in a round must equal 100%.
    *   **Criteria**: Specific items judges score within a Segment. The sum of criteria points in a segment must equal 100.

*   **Scoring Method**:
    *   Segments can be scored by "Judge only" or a "Judge + Audience" combination.
    *   The "Judge + Audience" method uses a hardcoded weight distribution of 80% for judges and 20% for the audience.

*   **Round Progression & Advancement**:
    *   Rounds are controlled by a status system (`Draft`, `Locked`). Scoring and advancement logic appears to apply only to `Locked` rounds.
    *   Contestants advance between rounds based on a "Top N" rule, where a specified number of the highest-scoring contestants are selected to move on.

*   **Data Persistence**:
    *   The application is designed to use the browser's `localStorage` as its sole data store, sharing state between the different dashboards (Event Manager, Judge, etc.).
    *   All `localStorage` keys are prefixed with `bpms_`.

*   **Leaderboard Logic**:
    *   The primary leaderboard UI is specifically hardcoded to find and display scores for rounds named "prelim," "semi," and "final."

## 2. Missing Rules & Logic Gaps

This is the most critical area of concern. Several core pieces of logic are entirely missing, preventing the system from functioning.

*   **Score Aggregation & Persistence**:
    *   **Critical Issue**: The Judge Dashboard (`judge.js`) **does not save scores**. It captures input from the judge and logs it to the console, but no data is written to `localStorage`.
    *   This breaks the entire data pipeline. The `scoring-module.js` expects aggregated `round_scores` and `segment_scores` keys in `localStorage`, but no component is responsible for calculating, aggregating, or persisting this data.

*   **Audience Voting Mechanism**:
    *   While the UI allows for selecting a "Judge + Audience" scoring method, there is **no implementation** for collecting, calculating, or incorporating audience votes into the final segment score.

*   **Tie-Breaking Rules**:
    *   The system ranks contestants by score but has no defined logic for handling ties. This makes the "Top N" advancement rule non-deterministic and could result in an incorrect number of contestants advancing.

*   **Final Winner Calculation**:
    *   The `scoring-module.js` references a `bpms_final_winner` key to display the overall winner, but no logic exists anywhere in the codebase to calculate this result based on scores from the final round or any other criteria.

## 3. Conflicting UI Behaviors

*   **Misleading Judge Feedback**: The judge's UI shows a "Saved!" confirmation after submitting scores. This is false. The data is discarded, and the score displayed on the contestant card is a temporary, local update that vanishes on a page refresh.
*   **Non-Functional Scoring Panels**: The Results Panel in the Event Manager dashboard appears functional but is entirely populated with empty states or placeholder data. It gives the incorrect impression that scores are being tracked and calculated.
*   **"Judge + Audience" Illusion**: The ability to select the "Judge + Audience" scoring method is misleading, as the underlying functionality to support it is completely absent.

## 4. Questions for the Developer

1.  **Score Persistence Strategy**: What is the intended data flow for scores? Should individual judge scores be saved to `localStorage` first and then aggregated? Or should scores be directly averaged and saved?
2.  **Audience Voting Implementation**: What is the envisioned workflow for collecting audience votes? Should this feature be disabled in the UI until the logic is implemented?
3.  **Tie-Breaking Logic**: What is the desired business rule for resolving score ties during round advancement? (e.g., use a specific segment score as a tie-breaker, allow for manual override, etc.)
4.  **Overall Winner Criteria**: How should the pageant's final winner be determined? Is it the contestant with the highest score in the "Final" round, or a cumulative score?
