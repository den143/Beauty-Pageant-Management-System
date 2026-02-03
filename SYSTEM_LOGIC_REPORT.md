# SYSTEM_LOGIC_REPORT.md

## Assumed Rules

1.  **Hierarchy:** The system follows a strict hierarchy: Event → Rounds → Segments → Criteria.
2.  **Round Status:** Rounds can be in 'Draft' or 'Locked' status. A round must be 'Locked' for it to be accessible by judges and for scores to be processed for final results.
3.  **Segment Weighting:** Each segment within a round is assigned a percentage weight. The system requires the total percentage of all segments in a round to equal 100% before the round can be locked.
4.  **Criteria Points:** Each criterion within a segment has a point value. The total points for all criteria within a single segment must sum to exactly 100.
5.  **Scoring Methods:**
    - **Judge Only:** Scores are derived solely from judge evaluations (100% weight).
    - **Judge + Audience:** Scores are a weighted combination of judge evaluations (80%) and audience votes (20%). This weight is currently hardcoded in the frontend logic.
6.  **Advancement:** The system primarily uses a 'Top N' advancement rule, where a specified number of contestants with the highest total scores move to the next round.
7.  **Leaderboard:** The leaderboard aggregates results across different rounds, specifically looking for round names containing "prelim", "semi", or "final" to categorize scores.

## Missing Rules

1.  **Tie-Breaking Mechanism:** There is no defined logic or automated process for handling contestants who finish with identical total scores.
2.  **Audience Voting Implementation:** While the UI allows selecting "Judge + Audience" scoring, the actual mechanism for collecting, validating, and aggregating individual audience votes into the 20% weight is not yet implemented.
3.  **Overall Pageant Winner:** The logic for determining the ultimate winner of the pageant (e.g., based on the final round score only vs. a cumulative score across all rounds) is not explicitly defined in the code.
4.  **Judge Scoring Persistence:** Current implementation in `judge.js` captures scores in memory and logs them to the console but does not persist them to `localStorage`, meaning scores are lost on page refresh and not transmitted to the tabulator.
5.  **Dynamic Contestant Loading for Judges:** The judge's dashboard contains hardcoded contestant data in the HTML, rather than dynamically loading the contestant list from the central `localStorage` state.

## Conflicting UI Behaviors

1.  **Round Naming Flexibility vs. Leaderboard Rigidity:** Users can name rounds anything in the Event Manager, but the Leaderboard module expects specific substrings ("prelim", "semi", "final") to function correctly. This can lead to empty leaderboard views if non-standard names are used.
2.  **Redundant Results Views:** The 'Round Results' tab and the 'Leaderboard' tab show overlapping information. Round Results is per-round, while Leaderboard is cross-round, but the presentation and filtering logic are inconsistent.

## Questions for the Developer

1.  Should round names be restricted to a predefined list (Prelim/Semi/Final) to support the Leaderboard, or should the Leaderboard be made dynamic to support any round names?
2.  What is the preferred tie-breaking rule? (e.g., higher score in a specific "Main" segment, or manual override by a lead judge).
3.  Is the 80/20 split for Judge/Audience scoring intended to be a fixed system-wide rule, or should it be configurable per event or per segment?
4.  How should audience votes be captured? Will there be a dedicated audience voting portal, and how will we ensure one vote per person?
