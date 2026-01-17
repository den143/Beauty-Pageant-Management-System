# System Logic Report

This document outlines the inferred system rules, identifies logical gaps, and raises questions based on an analysis of the frontend codebase.

## 1. Assumed Rules

### Competition Structure
- The pageant is built around a series of **Rounds** (e.g., Preliminary, Semi-Finals, Finals).
- Each **Round** contains one or more **Segments** (e.g., Evening Gown, Swimsuit).
- Each **Segment** is composed of multiple **Criteria** (e.g., Poise, Stage Presence).
- The weight of all **Segments** within a **Round** must sum to 100%.
- The point value of all **Criteria** within a **Segment** must sum to 100 points.
- A **Round** can be "Locked," which prevents further changes to its structure.

### Scoring
- Segments can be scored by "Judges only" or a "Judge + Audience" combination.
- The "Judge + Audience" scoring method uses a hardcoded weight of 80% for judges and 20% for the audience.
- Advancement to the next round is determined by a "Top N" rule, where a specified number of the highest-scoring contestants move on.

## 2. Missing Rules & Logic

### Core Logic
- **Score Calculation:** The system **lacks a score aggregation and calculation engine**. While the UI displays locations for scores, there is no implementation to calculate segment scores, round scores, or overall rankings.
- **Data Persistence:** The judge's dashboard **does not save scores** to `localStorage`, breaking the data flow between the judge's input and the event manager's results panel. Scores are only logged to the console.
- **Audience Voting:** There is no mechanism to collect or incorporate audience votes into the scoring, despite the UI option.
- **Tie-Breaking:** The system has no defined tie-breaking mechanism. If two contestants have the same score, their ranking is ambiguous.
- **Final Winner Determination:** The logic for determining the final, overall pageant winner is undefined.

## 3. Conflicting UI Behaviors & Inconsistencies

- **Hardcoded vs. Dynamic Rounds:** The leaderboard is hardcoded to display rounds named "prelim," "semi," and "final," which conflicts with the system's ability to create dynamically named rounds.
- **Orphaned Data:** The use of `localStorage` with keys prefixed by event IDs creates the potential for orphaned data if events are deleted or edited improperly.

## 4. Questions for the Developer

1. How should contestant scores be aggregated from criteria to segments and from segments to rounds?
2. What is the intended data flow for audience voting, and how should it be integrated into the final score?
3. What are the specific rules for breaking ties at each stage of the competition?
4. How should the final winner of the pageant be determined? Is it based on the final round score, or a cumulative score from all rounds?
5. Should the leaderboard be adapted to dynamically display all rounds, or is the "prelim," "semi," and "final" structure a fixed requirement?
