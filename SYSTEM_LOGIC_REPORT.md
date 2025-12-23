# SYSTEM_LOGIC_REPORT.md

## 1. Assumed Rules

Based on the existing frontend code, the following system rules are assumed to be in place:

### Event & Pageant Structure
- **Single Active Event:** The system is built around the concept of a single, active event managed by the Event Manager. A new event must be created to begin configuration.
- **Role-Based Access:** User access and capabilities are strictly controlled by roles (Event Manager, Judge, Contestant, etc.), each with a dedicated dashboard.
- **Hierarchical Structure:** The pageant structure is hierarchical:
    - **Rounds:** The highest level (e.g., Preliminary, Final), each with a defined order.
    - **Segments:** Each round contains one or more segments (e.g., Evening Gown, Q&A), each assigned a percentage weight that presumably contributes to the round's total score.
    - **Criteria:** Each segment is scored based on multiple criteria (e.g., Poise, Confidence), with each criterion having a maximum point value (e.g., 1-10 points).

### Scoring & Judging
- **Judge-Based Scoring:** Judges are responsible for scoring contestants on a per-segment basis using a slider interface for each criterion.
- **Local Score Caching:** The judge's panel appears to save scores locally in the browser's `localStorage` before a final submission.
- **Segment Score Calculation:** A contestant's score for a segment is the simple sum of the points given for all criteria within that segment.

### Advancement & Progression
- **Round Advancement Rules:** The Event Manager can define an "advancement rule" for each round. The UI explicitly mentions a "Top N" rule, implying that only a certain number of contestants will move on to the next round.
- **Round Locking:** The Event Manager can "Lock" a round, which is interpreted by the Judge's panel as the round being active and ready for scoring.

## 2. Missing Rules & Ambiguities

Several critical pieces of logic are either missing or ambiguous, preventing a complete understanding of the system.

- **Score Aggregation Logic:** The method for combining scores from multiple judges for a single contestant is undefined. It is unclear if scores should be averaged, if the highest and lowest scores should be dropped (trimmed mean), or another method.
- **Weighted Score Calculation:** The formula for applying segment percentage weights to calculate a contestant's total score for a round is completely missing.
- **Overall Ranking and Final Score:** There is no logic to define how scores from different rounds are combined to determine a final, overall ranking.
- **Tie-Breaking Mechanism:** The system has no defined procedure for handling ties between contestants at any stage (segment, round, or final).
- **Audience Voting Implementation:** While "Audience Voting" is mentioned as a feature and a hardcoded 80/20 (Judge/Audience) weight exists, the core mechanics are absent:
    - How does an audience member cast a vote?
    - How are votes converted into a score?
    - How is this score integrated into the official results?
- **Score Submission & Centralization:** The "Submit All Scores" button on the Judge's panel is not implemented. There is no clear data flow for how scores are sent from individual judges to a central location for tabulation.
- **Active Round Management:** The Judge's panel *assumes* the first "Locked" round is the active one. This should be an explicit state controlled by the Event Manager to prevent ambiguity.

## 3. Conflicting UI Behaviors

- **Non-Functional Tabulator Role:** The application allows users to sign in as a "Tabulator," but the corresponding dashboard is a placeholder page with no functionality. This creates a confusing user experience, as a key role in the pageant process leads to a dead end.
- **Inaccessible Result Panel:** The Event Manager dashboard provides a navigation link to a "Result Panel," but since the core tabulation and ranking logic is missing, this panel cannot display any meaningful data. It is a UI element without the necessary backend logic to support it.

## 4. Questions for the Developer

To resolve these ambiguities and complete the system logic, the following questions need to be answered:

1.  **Core Scoring Algorithm:**
    - What is the precise formula for aggregating scores from multiple judges for a single criterion/segment?
    - How should the segment percentage weights be applied to calculate the total score for a round?
    - How are scores from preliminary rounds and the final round combined to determine the winner?

2.  **Tie-Breaking Procedure:**
    - What is the official rule for resolving a tie? Should we refer to a specific criterion score, or is there a manual override or tie-breaker round?

3.  **Audience Vote Mechanics:**
    - What is the intended workflow for audience voting? How are votes collected and validated (e.g., one vote per ticket code)?
    - How is the collective audience vote converted into a numerical score that can be weighted and combined with judge scores?
    - Is the 80/20 Judge/Audience weight split intended to be configurable by the Event Manager?

4.  **Tabulation Requirements:**
    - What specific data should the Tabulator be able to see (e.g., raw scores per judge, calculated averages, real-time rankings)?
    - Does the Tabulator need the ability to flag anomalies or manually adjust scores with justification?

5.  **Advancement and State Management:**
    - How should the system handle the transition between rounds after the "Top N" contestants are identified? Is this an automated process triggered by the Tabulator, or a manual one for the Event Manager?
    - Can the Event Manager explicitly set which round and segment are currently active for judging to avoid ambiguity?

6.  **Data Flow for Scores:**
    - What is the intended pathway for scores after a judge clicks "Submit"? Should they be written to a central `localStorage` key that is then read by the Tabulator and Results Panel?
