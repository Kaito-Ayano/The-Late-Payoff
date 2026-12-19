# Changelog

All notable changes to the site artifact (`index.html`) are documented here.
The site is versioned together with the audit notes in `README.md` (§ Build status). Earlier iterations (v1–v3) were published from the profile site and were moved to this standalone repository on 2026-11-24.

## [v4.5] - 2026-12-19

Audited release. 1280×720 audit: 14/14 routes, 0 JS errors, 0 console errors, no canvas overflow. Deployed file byte-identical to SHA-256 `d714e24543ef9b697687db4bdb72e83fd0d85a0a7809f04e4e091d93cdf1748a` at commit `3c8d63a`.

### Added
- Reader FAQ (`#/faq`): six general-reader questions, each with a short answer, one number, one boundary and a link to the supporting Story or Claims Ledger page.
- Top navigation adds FAQ as a third mode beside Story and Evidence; the existing 13 routes and their markup are unchanged.

## [v4.4] - 2026-11-25

Audited release. 1280×720 audit: 13/13 routes, 0 JS errors, 0 console errors, no canvas overflow. Deployed file byte-identical to SHA-256 `7c4cab63…` at commit `3a6cc1d`; final state at commit `0e1afbf`.

### Fixed
- Story 03 / conventions: Table 7 three-row contrast completed; recomputed WCB p = .046 added; H6b WCB settings stated (B = 999, G = 27).
- HK coverage restricted to verifiable facts: 39 of 50 firm-years present, 11 cells missing (all before 2020); no year-by-year decomposition asserted.
- Q5/ledger cluster range aligned with thesis §4.2 (.035–.043); Q5 drawer restored to the user baseline.
- H2 ledger value restored to the user baseline (+.0843, thesis Table 5) with the +.0841 Python released-panel check kept as a distinct scale.
- H7 bootstrap p = .030 added; productivity-paradox framing restored.

### Added
- Story 04: the SF-case contrast promoted to a labelled CASE/SF PILOT card inside the verdict block.

## [v4.3] - 2026-11-25

### Fixed
- H2 scale-factor note separated: +.0009 belongs to the thesis 32-firm extension; +.0841 is the released-panel Python check (the 234× factor no longer applied to +.0841).

## [v4.2] - 2026-11-25

### Fixed
- Story 06: H8 denominator corrected from 27 to 32 firms.
- Controls drawer: CFO denominator corrected to net operating cash flow / total assets.
- H6b: stage3 +4.9785 relabelled as a cross-check rather than "legacy must not be used".
- Q/ledger active state follows the clicked row; inline favicon added (removes the `/favicon.ico` 404).

## [v4.1] - 2026-11-25

### Changed
- Audit pass: 2025 DICI-empty wording clarified.

## [v4.0] - 2026-11-25

### Changed
- Evidence made clickable: Q1–Q8 index rows and Claims Ledger rows H1a–H9 plus H6b each open their own drawer (H6b keeps the dedicated p-ladder drawer).
- Data-narrative corrections; per-question readings restored; Conventions and Replication drawers added.
- UI redesign: larger type, corrected cover and panel layout.

## [2026-11-24] — Repository setup

- Project page moved from the profile site to its own repository with its own GitHub Pages endpoint and a concurrency-grouped deployment workflow; project README added.
