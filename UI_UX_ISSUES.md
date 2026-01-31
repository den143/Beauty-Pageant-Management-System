# UI/UX CONSISTENCY REVIEW - Weekly Report

**Date:** Weekly Review
**Status:** Audit Complete

## 1. Inconsistent Labels & Terminology

| Component | Issue | File Path |
|-----------|-------|-----------|
| **Round Names** | "Preliminary Round" in Judge UI vs "Prelim" in Result Panel. | `dashboards/judge/judge.html`, `js/dashboards/event-manager/scoring-module.js` |
| **Criteria/Points** | Mix of "Points", "Max Score", and "Criterion Weight" across modals. | `js/dashboards/event-manager/competition-module.js` |
| **Status Badges** | Some lists use "Active/Inactive", others use "Locked/Draft", and some use "Approved/Pending". | `js/dashboards/event-manager/event-manager.js` |

---

## 2. Redundant Components & Overlapping Views

- **Results vs. Leaderboard:** The "Round Results" tab and "Leaderboard" tab in the Result Panel show very similar data (contestant ranks and scores). These could be merged into a single "Live Rankings" view with a round filter.
- **Dashboard Quick Actions:** The "Quick Actions" on the main dashboard repeat the same links found in the sidebar, but use different icon styles.

---

## 3. Information Hierarchy Issues

- **Leaderboard Visuals:** The leaderboard is a flat table. High-stakes screens (Finalists, Winners) lack visual prominence (e.g., gold/silver/bronze highlighting).
- **Judge Scoring Modal:** The "Comments" section is at the very bottom of a long scrollable sheet. If a judge needs to leave a note, they might miss it.
- **Result Panel Navigation:** Five tabs (Overview, Round Results, Leaderboard, Breakdown, Export) are too many for a secondary panel. Better hierarchy would group Breakdown and Export under a "Tools" or "Reports" sub-menu.

---

## 4. Missing States

- **Empty States:**
  - `dashboards/event-manager/manage-activities.html`: Shows a blank table if no activities exist.
  - `dashboards/judge/judge.html`: Shows hardcoded "Maria Santos" even if no event is active.
- **Loading States:** Most modules use a simple console log for "loading", but the UI remains static or shows partial data until the fetch/load is complete.
- **Error States:** No visual feedback if `localStorage` is full or if a critical data key is missing. The app simply fails silently or shows "undefined".

---

## 5. Visual Polishing Suggestions

- **Mobile Responsiveness:** The "Segment Tabs" in the Judge Dashboard rely on horizontal scrolling without a scroll indicator, which can be confusing on some devices.
- **Contrast:** The "Pending" status badge (yellow/orange) has low contrast against the white background in some views.
