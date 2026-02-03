# SYSTEM_LOGIC_REPORT

## Assumed Rules

1.  **Pageant Hierarchy:** The system follows a hierarchical structure: Event -> Rounds -> Segments -> Criteria.
2.  **Round Progression:** Rounds are ordered and have a status (Draft or Locked). Only Locked rounds are intended to be visible to judges and processed for results.
3.  **Segment Weighting:** Within a Round, the sum of all Segment percentages must equal 100%.
4.  **Criteria Point Allocation:** Within a Segment, the sum of all Criteria points must equal 100.
5.  **Advancement Rules:** Contestants move from one round to the next based on an advancement rule, typically "Top N" (where N is a specified number of top scorers).
6.  **Scoring Weights:**
    *   "Judge Only" scoring assigns 100% weight to judge scores.
    *   "Judge + Audience" scoring is hardcoded to 80% Judge and 20% Audience weighting.
7.  **Leaderboard Categorization:** The main leaderboard logic specifically recognizes and aggregates rounds named "prelim", "semi", and "final" (case-insensitive).
8.  **Data Persistence:** The application relies entirely on `localStorage` for state management, using specific key patterns (e.g., `bpms_rounds_<eventId>`, `bpms_segments_<eventId>_<roundId>`).

## Missing Rules

1.  **Tie-Breaking Mechanism:** There is no defined logic for handling identical scores, which is critical for "Top N" advancement and final rankings.
2.  **Final Winner Logic:** While the UI has a "Final Winner" placeholder, the logic to determine a single overall winner from the final round or across all rounds is not implemented.
3.  **Audience Voting Collection:** The "Judge + Audience" method is defined, but there is no mechanism in the code to collect, aggregate, or store audience votes.
4.  **Full Score Aggregation:** The process for aggregating individual criteria scores from multiple judges into a single segment score, and subsequently into a round score, is partially missing or not fully integrated.
5.  **Score Locking:** There is no mechanism to "freeze" scores once a round is finalized, which could lead to data integrity issues.

## Conflicting UI Behaviors

1.  **Mock Data Overwrite:** `EventManagerDashboard.loadMockDashboardData` resets dashboard statistics (total contestants, judges, etc.) to zero every time it's called, potentially masking or conflicting with existing `localStorage` data.
2.  **Judge Dashboard Hardcoding:** The Judge Dashboard contains hardcoded contestant names (e.g., 'Maria Santos', 'Ana Garcia') in its HTML, which contradicts the dynamic event management logic where contestants should be loaded from `localStorage`.
3.  **Navigation & State:** Some views (like the Segment management view) depend on an active event being selected, but the navigation allows users to access these views even if the state is not properly initialized.

## Questions for the Developer

1.  How should ties be handled when determining "Top N" advancement?
2.  Is the "Judge + Audience" 80/20 split intended to be configurable or strictly hardcoded?
3.  What is the expected source for Audience votes? Will there be a separate Audience Dashboard API or a mock data generator?
4.  Should the leaderboard support more than the three predefined round categories (prelim, semi, final)?
5.  What is the intended logic for the "Final Winner"? Is it the top scorer of the "Final" round, or an aggregation of all rounds?
