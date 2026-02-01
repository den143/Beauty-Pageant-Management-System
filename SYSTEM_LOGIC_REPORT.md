# System Logic Audit Report - BPMS

## Assumed Rules (Inferred from Codebase)

### 1. Pageant Hierarchy
- **Event**: The top-level container (e.g., "Miss Universe 2024").
- **Round**: A major stage in the competition (e.g., "Preliminary", "Semi-Finals", "Grand Final").
- **Segment**: A specific part of a round (e.g., "Swimwear", "Evening Gown", "Q&A").
- **Criteria**: Individual scoring items within a segment (e.g., "Poise", "Confidence", "Articulation").

### 2. Scoring Structure
- **Segment Weighting**: Each segment is assigned a percentage weight. The total weight of all segments within a single round must sum to **100%**.
- **Criteria Points**: Each criterion within a segment is assigned points. The total points for all criteria within a single segment must sum to **100**.
- **Scoring Methods**:
    - **Judge Only**: Score is derived 100% from judge inputs.
    - **Judge + Audience**: Score is weighted (Hardcoded: 80% Judge, 20% Audience).

### 3. Advancement and Ranking
- **Top N Rule**: Rounds can use a "Top N" advancement rule where a specified number of contestants move to the next round based on their total score.
- **Leaderboard Categorization**: The system hardcodes the recognition of round names containing "prelim", "semi", or "final" for display in the main leaderboard.

### 4. Awards Logic
- **Automatic**: Awarded to the contestant with the highest total score in a specific segment.
- **Audience**: Awarded to the contestant with the highest number of audience votes in a round or segment.
- **Manual**: Assigned by the Event Manager with a justification.

---

## Missing Rules (Undefined or Not Implemented)

1. **Score Persistence for Judges**: `judge.js` captures scores via UI sliders but does not save them to `localStorage`. The `saveScore` function only logs to the console.
2. **Score Aggregation**: There is no background process or logic that calculates:
    - Segment Total (Sum of Criteria * Weight).
    - Round Total (Sum of Segments * Weight).
    - Event Total (Aggregation across rounds).
3. **Tie-Breaking Mechanism**: No logic exists to handle ties when determining "Top N" advancements or award winners.
4. **Audience Vote Collection**: While "Judge + Audience" scoring is an option, there is no implementation for collecting and quantifying audience votes into a 20% weight.
5. **Final Winner Determination**: The logic for determining the ultimate pageant winner (e.g., is it just the Final Round score, or an aggregate?) is not defined.

---

## Conflicting UI Behaviors

- **Hardcoded vs. Dynamic Data**: `judge.html` and `audience.html` contain hardcoded contestant names (e.g., "Maria Santos"), while the Event Manager dashboard allows for dynamic contestant registration.
- **Round Status Ambiguity**: A round can be "Locked" by the Event Manager, which enables judge scoring, but there's no "In Progress" vs "Completed" distinction beyond the "Locked" status.
- **Result Redundancy**: Both "Round Results" and "Leaderboard" show similar ranking data, leading to user confusion about which view is the "official" result.

---

## Questions for the Developer

1. **Tie-Breaker**: Should the system automatically resolve ties (e.g., using a specific segment like Q&A as a tie-breaker), or should it flag them for manual resolution?
2. **Scoring Weighting**: Should the 80/20 Judge/Audience split be configurable per event, or remain hardcoded?
3. **Winner Aggregation**: Does the "Grand Winner" come solely from the Final Round scores, or do previous round scores carry over?
4. **Judge Identity**: How should the system handle multiple judges? Currently, the data structures for `bpms_segment_scores` do not seem to distinguish between different judges for the same contestant.
