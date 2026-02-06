# UI/UX Consistency Review - BPMS

## Inconsistent Labels & Naming
- **Round Terminology**:
  - The Result Panel uses abbreviated labels like "Prelim" and "Semis".
  - The Judge Panel and Event Manager use full names like "Preliminary Round" and "Semi-Finals".
  - *File Path*: `js/dashboards/event-manager/scoring-module.js`, `dashboards/judge/judge.html`
- **Action Buttons**:
  - In "Manage Segments", the button is labeled "Define Criteria".
  - In the modal header, it is labeled "Add Criteria".
  - *File Path*: `js/dashboards/event-manager/competition-module.js`

## Redundant Components & Views
- **Result Panel Overlap**:
  - The "Round Results" and "Leaderboard" tabs show highly overlapping information (rankings and scores).
  - *Recommendation*: Merge these into a single "Standings" view with a toggle for "By Round" vs "Overall".
  - *File Path*: `js/dashboards/event-manager/scoring-module.js`
- **Statistical Cards**:
  - The main dashboard and the "Overview" tab in the Result Panel show similar statistics (Total Contestants, Rounds Completed).
  - *File Path*: `js/dashboards/event-manager/event-manager.js`, `js/dashboards/event-manager/scoring-module.js`

## Information Hierarchy Issues
- **Result Panel Tabs**:
  - The "Overview" tab is currently very sparse and provides little value compared to the "Leaderboard".
  - The "Export" tab contains an "Audit" section and "Anomalies Detection" which are very important but buried at the end.
- **Judge Interface**:
  - The fixed bottom "Submit All Scores" button is prominent, but the individual "Save Score" action is inside a modal. It's unclear if "Save" also "Submits" or if there's a two-step process.

## Missing States & Feedback
- **Loading States**:
  - When switching between dashboard views (e.g., from Manage Rounds to Manage Segments), content is fetched and injected. There is no visual feedback (spinner/skeleton) during this fetch.
  - *File Path*: `js/dashboards/event-manager/event-manager.js`
- **Empty States**:
  - Some tables (like Activity Feed) handle empty states, but others (like the Score Modal criteria list) show a blank space if no criteria are defined.
- **Error States**:
  - There is minimal handling for missing or malformed data in `localStorage`. If a round is missing its ID, the UI may crash silently.

## Hardcoded Content
- **Contestant Data**:
  - `dashboards/judge/judge.html` and `dashboards/audience/audience.html` contain static HTML lists of contestants (e.g., "Maria Santos", "Ana Garcia"). These should be dynamically rendered from the `bpms_contestants` storage key.
- **Empty Placeholders**:
  - `js/dashboards/event-manager/activity-module.js` is currently an empty file, yet the navigation item is active.
