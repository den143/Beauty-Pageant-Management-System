# SYSTEM_LOGIC_REPORT.md

This document outlines the assumed system rules, identifies missing logic and conflicting behaviors, and poses questions for the developer based on an audit of the frontend codebase.

## 1. Assumed System Rules

### 1.1. Competition Structure
- **Events are the top-level container**, managed by the Event Manager.
- **Rounds** are sequential stages of the competition (e.g., Preliminary, Semi-Finals, Finals).
- **Segments** are components within a Round where contestants are scored (e.g., Swimsuit, Evening Gown).
- **Criteria** are the specific measures used for scoring within a Segment (e.g., Poise, Confidence).

### 1.2. Scoring
- **Criteria Points:** The points for all criteria within a single segment must sum to exactly **100**.
- **Segment Weights:** The percentage weights of all segments within a single round must sum to exactly **100%**.
- **Audience Voting:** When enabled for a round, scoring is a weighted average of **80% Judge score** and **20% Audience score**.

### 1.3. Advancement & Ranking
- **Top N Advancement:** Contestants advance to the next round based on a **"Top N"** rule, where "N" is the number of top-scoring contestants who will move on.
- **Final Winner:** A single winner is chosen at the end of the competition, though the precise mechanism for this is not fully defined.
- **Ranking:** Contestants are ranked in descending order of their total score for each round.

### 1.4. Data Management
- **localStorage as Database:** All application data, including event structure, scores, and user information, is stored and retrieved from the browser's `localStorage`.
- **Role-Based Access:** The system simulates different user roles (e.g., Event Manager, Judge, Contestant) with hardcoded credentials in `js/main.js`.

## 2. Missing System Rules & Logic

### 2.1. Core Scoring Logic
- **Score Calculation:** The application lacks the fundamental logic for calculating a contestant's score for a segment. The `judge.js` file only logs scores to the console and does not save them.
- **Score Aggregation:** There is no code responsible for aggregating the scores from individual criteria to the segment level, or from the segment level to the round level. The `scoring-module.js` reads pre-calculated scores from `localStorage` but does not perform any calculations itself.

### 2.2. Ranking & Advancement
- **Tie-Breaking:** The system has no defined mechanism for handling ties. This makes the "Top N" advancement rule ambiguous and potentially unfair if multiple contestants have the same score at the advancement cutoff.
- **Final Winner Determination:** The logic for selecting the overall pageant winner is completely absent. It's unclear if this should be based on the final round's score, a cumulative score, or another method.

### 2.3. Feature Gaps
- **Audience Voting:** While the UI allows for enabling audience voting, there is no implementation for collecting, storing, or incorporating audience scores into the final tally.
- **Data Persistence from Judges:** The judge's dashboard does not persist scores to `localStorage`, which is a critical break in the data flow required for the rest of the application to function.

## 3. Conflicting UI Behaviors & Ambiguities

### 3.1. Hardcoded Naming Conventions
- The main leaderboard in `scoring-module.js` is hardcoded to specifically recognize and display rounds named **'prelim'**, **'semi'**, and **'final'**. This conflicts with the Event Manager's ability to create custom-named rounds, which will not be displayed on the leaderboard.

### 3.2. Ambiguous "Locked" Round State
- A round can be "Locked" to prevent further changes to its structure. However, it is unclear what this means for the scoring process. Can scores still be submitted or changed for a locked round? This ambiguity could lead to inconsistent data management.

## 4. Questions for the Developer

### 4.1. Scoring & Ranking
1. **Score Calculation:** What is the intended formula for calculating a segment score from its criteria? Should it be a simple sum, a weighted average, or something else?
2. **Tie-Breaking:** What is the desired method for resolving ties? Should it be based on a specific judge's score, a specific criterion, or should a tie result in both contestants advancing?
3. **Final Winner:** How should the overall pageant winner be determined? Is it based on the final round's score, a cumulative score from all rounds, or a different metric?

### 4.2. Feature Implementation
4. **Audience Voting:** How should audience scores be collected and submitted? Is there a planned interface for this, and how should it be integrated into the scoring system?
5. **Judge Score Persistence:** What is the intended data flow for scores submitted by judges? How should these scores be saved to `localStorage` to be accessible by the rest of the application?

### 4.3. UI & Data Management
6. **Leaderboard Flexibility:** Should the main leaderboard be updated to dynamically display all rounds, or is the current hardcoded 'prelim'/'semi'/'final' structure intentional?
7. **"Locked" Round Behavior:** What are the specific rules for a "Locked" round? Should this status prevent judges from submitting or modifying scores?
