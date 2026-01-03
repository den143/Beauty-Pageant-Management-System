# SYSTEM_LOGIC_REPORT.md

This report outlines the inferred system logic, inconsistencies, and missing functionalities based on an analysis of the frontend codebase.

## 1. Assumed Rules (Inferred from Code)

These are the rules the system appears to follow based on the existing implementation.

*   **Competition Structure**: The system uses a hierarchical model:
    *   **Rounds** are the main stages (e.g., Preliminary, Final).
    *   **Segments** are components within a Round (e.g., Evening Gown, Interview).
    *   **Criteria** are the specific points of judgment within a Segment (e.g., Poise, Confidence).

*   **Scoring & Weight Distribution**:
    *   The sum of **Segment** percentages within a single **Round** must equal 100%.
    *   The sum of **Criteria** points within a single **Segment** must equal 100.
    *   A "Judge + Audience" scoring method has a hardcoded weight distribution of **80% Judge** and **20% Audience**.

*   **Round Progression & State**:
    *   Rounds have a status (`Draft`, `Locked`). A Round must be "Locked" before it can be judged. This action also prevents further changes to its structure.
    *   The primary method for contestant advancement is a **"Top N"** rule, where a specified number of top-scoring contestants from one round move to the next.

*   **Data Storage**:
    *   All application state (competition structure, contestants, scores) is persisted in the browser's `localStorage`.
    *   Data is scoped by an `eventId`, with a fallback to a `"default"` ID.

*   **Leaderboard Display**:
    *   The main leaderboard is hardcoded to specifically recognize and display rounds named **'prelim'**, **'semi'**, and **'final'**.

## 2. Missing Rules & Logic Gaps

This section identifies critical pieces of logic that are either incomplete or entirely absent.

*   **Score Persistence & Aggregation (Critical Gap)**:
    *   The Judge Dashboard (`judge.js`) successfully captures score inputs but **only logs them to the console**.
    *   There is **no logic to save these scores to `localStorage`**.
    *   Consequently, the `scoring-module.js`, which reads from `localStorage` to display results and leaderboards, has no data to process. This is the primary reason the results panels are non-functional.

*   **Audience Voting System**:
    *   While the UI allows selecting a "Judge + Audience" scoring method, there is **no implementation for capturing, storing, or calculating audience votes**. The `audience` dashboard folder is empty.

*   **Tie-Breaking Mechanism**:
    *   The system lacks any defined logic for resolving ties. If multiple contestants have the same score at the advancement cutoff (e.g., 5th and 6th place for a "Top 5" rule), the outcome is non-deterministic.

*   **Final Winner Determination**:
    *   The `scoring-module.js` attempts to display a "Final Winner" by reading a `bpms_final_winner_<eventId>` key from `localStorage`.
    *   However, there is **no logic anywhere in the codebase to calculate or determine who this winner is** or to write to this key. It is unclear if the winner is based on the final round's score or a cumulative total.

*   **Multi-Judge Score Aggregation**:
    *   The system implicitly supports multiple judges, but there is **no logic to combine scores from different judges** for the same contestant. Each judge's input is isolated.

## 3. Conflicting UI Behaviors & Ambiguities

These are areas where the UI implies a certain behavior that the underlying logic does not support.

*   **Misleading Judge UI**:
    *   The Judge Dashboard provides immediate visual feedback (a "Scored" state) after a judge enters a score. This suggests the score has been successfully saved system-wide.
    *   In reality, the score is not persisted and is lost on page refresh, which can lead to confusion and data loss.

*   **Rigid Leaderboard Naming**:
    *   The Event Manager can create rounds with any name (e.g., "Round 1," "Q&A Portion").
    *   However, the main leaderboard will only display data for rounds explicitly named "prelim," "semis," or "final." This contradicts the flexibility of the competition setup module.

*   **Ambiguous "Active Round" for Judging**:
    *   `judge.js` attempts to guess the active round by selecting the first "Locked" round it finds.
    *   This is ambiguous. If an event manager locks multiple rounds, the judges may see an unintended round. There is no explicit feature to "Set Active Round for Judging."

## 4. Questions for the Developer

To resolve these gaps, the following design decisions need to be made:

1.  **Score Calculation**: What is the precise formula for calculating a contestant's `totalScore` for a round? Should it be a weighted average based on segment percentages?
2.  **Multi-Judge Aggregation**: How should scores from multiple judges be combined? (e.g., average, dropping high/low scores).
3.  **Tie-Breaking**: What is the official rule for breaking a tie? (e.g., highest score in a specific segment, judge's rank, etc.).
4.  **Winner Logic**: How is the overall pageant winner determined? Is it the winner of the final round, or based on a cumulative score?
5.  **Audience Input**: What is the intended workflow for audience voting? How are votes collected and integrated into the segment scores?
6.  **Leaderboard Flexibility**: Should the leaderboard be updated to dynamically display all completed rounds instead of relying on hardcoded names?
