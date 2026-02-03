# Refactor Proposal

This document outlines proposed structural and architectural changes to improve the maintainability, scalability, and consistency of the BPMS frontend.

## Component Extraction Opportunities

1.  **StatusBadge Component:**
    - **Current state:** Logic for choosing CSS classes for status badges is repeated in `competition-module.js`, `scoring-module.js`, and `awards-module.js`.
    - **Proposal:** Create a shared `StatusBadge.js` (or a helper function in a shared utility file) that returns the appropriate HTML/class based on a status string and context.
2.  **Standardized DataTable:**
    - **Current state:** Table rendering logic is manually implemented in every module (`renderSegmentsTable`, `renderAwardsTable`, etc.), including manual string concatenation for HTML rows.
    - **Proposal:** Create a reusable `DataTable` controller that accepts a configuration object (headers, data mapping, action buttons) and handles rendering, empty states, and even basic search/filter.
3.  **Unified Modal Controller:**
    - **Current state:** Every module has its own `openModal` and `closeModal` functions with duplicated logic for handling overlays and ARIA attributes.
    - **Proposal:** Implement a centralized `ModalManager` that provides a consistent API for showing/hiding modals and ensures accessibility standards (like focus trapping and ESC-to-close) are applied globally.

## Naming Standardization

1.  **LocalStorage Key Strategy:**
    - **Current state:** Keys use a mix of prefixes and structures (e.g., `bpms_rounds_<id>`, `bpms_segment_scores_<event>_<round>_<segment>`).
    - **Proposal:** Adopt a strictly hierarchical key naming convention: `bpms:<eventId>:<domain>:<subId>`. This makes it easier to clear data for specific events or rounds.
2.  **CSS Variable Expansion:**
    - **Current state:** Some colors and spacings are hardcoded or use local variables.
    - **Proposal:** Move all shared design tokens (colors, border-radii, transitions) into a global `:root` scope in `main.css` to ensure visual consistency across all dashboard roles.

## Folder Restructuring

1.  **Feature-Based Organization:**
    - **Current state:** JS files are grouped by dashboard role (`js/dashboards/event-manager/`).
    - **Proposal:** Transition to a feature-based structure for shared logic:
        - `js/core/` (Authentication, Routing, State Management)
        - `js/features/competition/` (Rounds, Segments, Criteria logic)
        - `js/features/scoring/` (Ranking engine, Leaderboard logic)
        - `js/shared/components/` (StatusBadge, DataTable, Modal)
2.  **View Templates:**
    - **Current state:** Large chunks of HTML are injected via JavaScript strings.
    - **Proposal:** Move HTML templates into a dedicated `templates/` directory or use `<template>` tags in HTML files to separate markup from logic.

## Reusable Logic Components

1.  **RankingEngine.js:**
    - **Current state:** Sorting and advancement logic is embedded directly within `scoring-module.js`.
    - **Proposal:** Extract this into a standalone `RankingEngine` that can be used by both the Tabulator (for official results) and the Event Manager (for the leaderboard), ensuring that tie-breaking and advancement rules are applied identically everywhere.
