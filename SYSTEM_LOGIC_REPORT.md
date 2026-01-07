# System Logic Audit Report

This document outlines the inferred system rules, identifies inconsistencies, and highlights missing logic based on an analysis of the frontend codebase.

## 1. Assumed System Rules

### 1.1. Competition Structure
- **Rounds:** The pageant is structured into a series of rounds (e.g., Preliminary, Semi-Finals, Finals).
- **Segments:** Each round consists of one or more segments (e.g., Evening Gown, Swimsuit).
- **Criteria:** Each segment is judged based on a set of criteria (e.g., Poise, Confidence).

### 1.2. Scoring
- **Segment Weighting:** Segments within a round are weighted, and their weights must sum to 100%.
- **Criteria Points:** Criteria within a segment have point values that must sum to 100.
- **Scoring Method:** The system is designed to support both "Judge Only" and "Judge + Audience" scoring. A hardcoded 80% weight is given to judge scores and 20% to audience scores when "Judge + Audience" is selected.

### 1.3. Advancement
- **Top N Rule:** Contestants advance from one round to the next based on a "Top N" rule, where a specified number of top-scoring contestants move on.

## 2. Missing Logic & Inconsistencies

### 2.1. Score Persistence
- **Critical Flaw:** The Judge dashboard captures score inputs but only logs them to the console. Scores are never saved to `localStorage`, which breaks the entire scoring and results display pipeline.

### 2.2. Score Calculation
- **No Aggregation:** The `scoring-module.js` file reads pre-calculated scores from `localStorage` but contains no logic to actually calculate or aggregate these scores.

### 2.3. Audience Voting
- **UI Without Implementation:** The UI provides an option for "Judge + Audience" scoring, but there is no functionality to collect or incorporate audience votes.

### 2.4. Tie-Breaking
- **Ambiguous Rankings:** The system lacks a defined tie-breaking mechanism, which can lead to non-deterministic rankings and ambiguity in contestant advancement.

### 2.5. Final Winner Determination
- **Undefined Logic:** The process for determining the final, overall pageant winner is not defined or implemented.

## 3. Conflicting UI Behaviors

- The "Judge + Audience" scoring option in the Event Manager dashboard implies a feature that does not exist.
- The leaderboard is hardcoded to recognize and display rounds named "prelim," "semi," and "final," which limits flexibility.

## 4. Questions for the Developer

1. How should the system handle tie scores at the end of a round?
2. What is the intended logic for calculating the final winner?
3. What is the desired functionality for the audience voting feature?
4. Should the leaderboard be more flexible to accommodate different round naming conventions?
5. What is the expected data flow for judge scores, and how should they be aggregated before being displayed on the leaderboard?
