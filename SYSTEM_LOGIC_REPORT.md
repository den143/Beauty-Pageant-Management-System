# System Logic Audit Report

## 1. Assumed Rules

Based on the analysis of the frontend codebase, the following system rules are inferred:

### 1.1. Event Structure
- **Rounds:** The pageant is divided into multiple rounds, each with a unique name and order.
- **Segments:** Each round consists of one or more segments, each contributing a percentage to the round's total score.
- **Criteria:** Each segment is scored based on a set of criteria, with each criterion having a specific point value. The total points for all criteria within a segment must equal 100.

### 1.2. Scoring
- **Scoring Method:** Segments can be scored by "Judges only" or a combination of "Judges + Audience."
- **Score Aggregation:** Each contestant's score for a segment is the sum of the points awarded for each criterion.
- **Audience Voting:** When audience voting is enabled, the final score for a segment is a weighted average of the judge's score and the audience's score. The default weights are 80% for judges and 20% for the audience.

### 1.3. Advancement
- **Round Completion:** A round is considered "Locked" when all its segments have been defined and their criteria total 100 points each.
- **Advancement Rule:** Contestants advance to the next round based on a "Top N" rule, where "N" is a configurable number for each round.

### 1.4. Leaderboard
- **Progression Tracking:** The main leaderboard tracks contestant scores across three specific rounds: "prelim," "semis," and "final."

## 2. Missing Rules

The following logical gaps and ambiguities have been identified:

### 2.1. Tie-Breaking
- **No Tie-Breaking Rule:** The system does not appear to have any mechanism for resolving ties between contestants in a round. This could lead to issues in determining who advances when a tie occurs at the advancement cutoff.

### 2.2. Incomplete Data
- **Contestant Withdrawal:** There is no clear process for handling a contestant's withdrawal from the competition.
- **Incomplete Scores:** The system's behavior is undefined when a judge fails to submit a score for a contestant in a segment.

### 2.3. Final Winner Calculation
- **No Final Winner Logic:** The process for determining the final winner of the pageant is not defined. It is unclear if the winner is based solely on the final round score or a cumulative score from all rounds.

### 2.4. Audience Score Integration
- **Audience Score Source:** The source and calculation of the audience score are not specified. It is unclear how audience votes are collected and translated into a score.

## 3. Conflicting UI Behaviors

The following UI implementations conflict with the system's logic:

### 3.1. Hardcoded Leaderboard
- **Rigid Naming Convention:** The main leaderboard is hardcoded to display scores for rounds named "prelim," "semis," and "final." However, the Event Manager can create rounds with any name, which would cause the leaderboard to fail to display the correct data.

## 4. Questions for the Developer

To resolve the identified issues, the following questions need to be addressed:

1.  **How should ties be handled?** If two or more contestants have the same score at the advancement cutoff, what is the rule for determining who advances?
2.  **What is the procedure for a contestant's withdrawal?** Should their scores be removed from the system, or should they be marked as "withdrawn"?
3.  **How are incomplete scores from judges handled?** Is a default score assigned, or is the contestant's score calculated based on the available scores?
4.  **How is the final winner determined?** Is it based on the final round score, a cumulative score, or another method?
5.  **Can the leaderboard be made more flexible?** Can it be configured to display scores from rounds with custom names, rather than being hardcoded?
6.  **How is the audience score calculated and integrated?** What is the data source for audience votes, and how are they converted into a score?
