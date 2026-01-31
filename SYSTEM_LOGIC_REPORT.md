# SYSTEM_LOGIC_REPORT.md - Frontend Logic Audit

**Date:** Nightly Audit
**Status:** Extraction Complete

## 1. Assumed System Rules

Based on the current frontend implementation, the following rules are inferred as the "source of truth" for the Beauty Pageant Management System:

### A. Hierarchical Event Structure
- **Events** are the top-level containers.
- **Rounds** (e.g., Preliminary, Semi-Finals, Finals) belong to an Event and have a defined `order`.
- **Segments** (e.g., Swimwear, Evening Gown) belong to a Round.
- **Criteria** (e.g., Poise, Confidence) belong to a Segment.

### B. Weighting & Scoring Math
- **Segment Weights:** The total percentage of all segments within a single Round must sum to exactly **100%**.
- **Criteria Points:** The total points of all criteria within a Segment must sum to exactly **100**.
- **Scoring Method:**
  - **Judge Only:** 100% of the score comes from judge inputs.
  - **Judge + Audience:** Hardcoded weighting of **80% Judge** and **20% Audience**.

### C. Advancement Logic
- **Top N Rule:** Contestants advance based on their rank in a round. The number of advancing contestants ($N$) is defined per round.
- **Round Status:**
  - **Draft:** Configuration can be edited.
  - **Locked:** Configuration is frozen, and the round is ready for judging.

---

## 2. Missing Rules (Logical Gaps)

These are areas where the frontend defines a field or UI element, but no corresponding logic exists:

- **Tie-Breaking:** There is no defined rule for handling identical scores (e.g., who gets the 5th spot in a Top 5 advancement?).
- **Audience Voting Implementation:** While the 80/20 weighting is defined, there is no mechanism to aggregate audience votes from the Audience Dashboard into the final score.
- **Advancement Enforcement:** The `top_n` rule is used for visual badges in the results panel, but it does not programmatically prevent judges from scoring "eliminated" contestants in subsequent rounds.
- **Final Winner Selection:** There is no logic for determining an overall pageant winner if the final round has more than one contestant or if scores are cumulative across rounds.

---

## 3. Conflicting UI Behaviors & Inconsistencies

- **Hardcoded Leaderboard Categories:** The Leaderboard and CSV Export are hardcoded to look for rounds specifically named "prelim", "semi", or "final". If an Event Manager names a round "Opening Round", it will not appear correctly in the aggregate leaderboard.
- **Hardcoded Contestant Data:** The `judge.html` and `audience.html` files contain hardcoded contestant names (e.g., "Maria Santos"), which contradicts the `ContestantModule` that allows dynamic registration.
- **Non-Persistent Judging:** The Judge Dashboard (`judge.js`) logs scores to the browser console instead of saving them to `localStorage`, breaking the data flow to the Tabulator/Results panels.

---

## 4. Questions for the Developer

1. **Cumulative vs. Per-Round Scoring:** Do scores from the Preliminary round carry over to the Semi-Finals, or does every round start from zero?
2. **Tie-Breaker Priority:** If a tie occurs, which criterion (e.g., "Beauty of Face") should act as the tie-breaker?
3. **Dynamic Leaderboard:** Should the leaderboard be updated to support any number of custom-named rounds, or is the 3-round structure (Prelim/Semi/Final) a strict requirement?
4. **Judge Assignment:** Can any judge score any segment, or will judges be assigned to specific segments?
