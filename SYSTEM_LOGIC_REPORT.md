# SYSTEM_LOGIC_REPORT.md

This report outlines the inferred system logic, missing rules, and inconsistencies discovered through an audit of the frontend codebase.

## 1. Assumed Rules

Based on the code in `competition-module.js` and `scoring-module.js`, the following rules are assumed to govern the pageant structure and scoring:

*   **Competition Hierarchy:**
    *   An event is composed of one or more **Rounds** (e.g., Preliminary, Final).
    *   Each Round is composed of one or more **Segments** (e.g., Evening Gown, Interview).
    *   Each Segment is scored based on one or more **Criteria** (e.g., Poise, Confidence).

*   **Weighting & Points System:**
    *   The sum of `percent` values for all Segments within a single Round must equal 100%.
    *   The sum of `points` values for all Criteria within a single Segment must equal 100.

*   **Round Lifecycle:**
    *   A Round begins in a `Draft` state.
    *   Once the segments and criteria are defined and their weights/points sum correctly, the Round can be `Locked`. A locked round's structure cannot be modified.
    *   It is implied that only `Locked` rounds are active for judging.

*   **Contestant Advancement:**
    *   Rounds have an "Advancement Rule," which is currently implemented as "Top N."
    *   The `scoring-module.js` displays which contestants have "Advanced" or been "Eliminated" from a round based on their rank and the "Top N" rule.

*   **Scoring Methods:**
    *   The system allows for two scoring methods per segment: "Judge only" or "Judge + Audience."
    *   When "Judge + Audience" is selected, the weights are hardcoded to **80% for the Judge's score** and **20% for the Audience's score**.

*   **Leaderboard Display:**
    *   The main leaderboard is hardcoded to specifically search for and display rounds named `prelim`, `semi`, and `final`.

## 2. Missing Rules & Logic

This is the most critical section. There are significant gaps in the application's logic, preventing it from functioning as a complete system.

*   **CRITICAL: Score Calculation & Aggregation Logic is Missing**
    *   The Judge Dashboard (`judge.js`) successfully captures scores for each criterion via sliders.
    *   However, upon clicking "Save," these scores are **only logged to the browser's console**. They are **never persisted to `localStorage`** or any other data store.
    *   The Results & Leaderboard panels (`scoring-module.js`) are designed to read aggregated scores from `localStorage` keys (e.g., `bpms_round_scores_*`, `bpms_segment_scores_*`).
    *   Since nothing ever writes to these keys, the entire data flow is broken. There is **no logic to convert individual criteria scores into a final, weighted score for a contestant in a segment or a round.**

*   **Audience Voting Implementation:**
    *   While the UI allows for an 80/20 Judge/Audience split, there is **no interface for the audience to cast votes**.
    *   There is no logic to receive, tabulate, or incorporate audience scores into a segment's total.

*   **Tie-Breaking Mechanism:**
    *   The system has no defined logic for handling tie scores. If two contestants are tied at the advancement cutoff (e.g., vying for the 5th spot in a "Top 5"), the outcome is non-deterministic. It's unclear who, if anyone, should advance.

*   **Final Winner Determination:**
    *   The UI has a place to display a "Final Winner," and the code attempts to load this from a `bpms_final_winner_*` key in `localStorage`.
    *   However, there is **no logic to calculate who the final winner is**. The process for determining the overall pageant winner is completely undefined.

*   **Contestant Round Management:**
    *   The system lacks a mechanism to track which contestants are part of which round. The Judge's UI shows all contestants for every segment, which contradicts the "Top N" advancement logic. A Judge for the Final Round should only see the contestants who advanced from the Semi-Finals.

## 3. Conflicting UI Behaviors & Ambiguities

*   **Misleading "Saved" Confirmation:** The Judge UI confidently shows a "Saved!" confirmation after a score is submitted. This is misleading because the data is immediately discarded and not stored anywhere.
*   **Rigid Leaderboard vs. Flexible Rounds:** The main leaderboard will only display data for rounds explicitly named "prelim," "semis," or "final" (case-insensitive). If an Event Manager creates rounds named "Round 1," "Round 2," etc., the leaderboard will remain blank, even if scores were being calculated correctly.
*   **"Scoring Completed" Audit is Always False:** The "Export" tab includes a data audit feature. One of its checks, "Scoring Completed," will always return "No" because the judge scores are never saved to the locations that the audit function inspects.

## 4. Questions for the Developer

1.  **Core Data Flow:** What is the intended logic for taking the raw criteria scores from a judge, applying weights, aggregating them, and saving them to the `localStorage` keys that the `scoring-module` expects to read?
2.  **Tie-Breaking:** How should the system resolve tie scores when determining advancement? Should all tied contestants advance, or should there be a secondary rule?
3.  **Overall Winner Calculation:** What is the formula for determining the final pageant winner? Is it based solely on the final round's score, or is it a cumulative or weighted average of all previous rounds?
4.  **Audience Voting:** What is the planned workflow for collecting and processing audience votes?
5.  **Leaderboard Flexibility:** Should the leaderboard be refactored to dynamically display all `Locked` rounds from the event configuration, rather than relying on hardcoded names?
6.  **Contestant Filtering:** How should the system track which contestants have advanced? Should the Judge's UI for a given round be filtered to only show qualified contestants?
