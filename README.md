# The Late Payoff

A separate project page for an English data-story on digital-intelligent investment and financial performance in China's listed logistics firms, 2016–2025.

**Standalone project page:** https://kaito-ayano.github.io/The-Late-Payoff/

The page has three modes:

- **Story** — the narrative argument, from the panel to the ledger.
- **Evidence** — the auditable claim ledger, conventions, replication route and firm map.
- **FAQ** — six short answers for general readers, each with one number, one boundary and a link to the supporting page.

The public artifact is a single self-contained HTML file: 1280×720 stage, font files embedded, no runtime `fetch`, no external assets. It is committed as `index.html` in this repository.

## What the page says

- 32 firms: 27 A-share and 5 HK; 309 firm-years in the 32×10 frame; 229 A-share firm-years with a constructible DICI; 7 MADI observations.
- HK is a separate strip: 39 firm-years out of 50 HK cells (11 missing, all before 2020 — the thesis records full 32-firm coverage for 2020–2024); no DICI is released for any HK firm. The thesis does not itemise HK entry years, and the released figure-coverage map (44 points) is inconsistent with the 39 total, so the page states only the total and the missingness pattern, not a year-by-year decomposition.
- Ten claim rows, seven accounts. The payoff is late, not absent.
- H5 is the exploratory service-value path DICI → AIRI_S → service outcomes → ROA. H6 is MADI × DICI (N=7, not testable). H6b is AIRI_G × DICI.
- Five robustness checks were pre-registered (winsorisation, DV replacement, excluding 2016, subsamples, stock-vs-flow DICI); their coefficients sit in the estimation logs and are not reprinted on the page.
- No causal claim. Replication is partial, not full.
- The Reader FAQ repeats six public values: H1a −.024 current-year (p = .591); H6b +4.99 with HC3 p = .023 and WCB .053–.058; H8 permutation p = .807; H7 thresholds .1464 and .0993; MADI N = 7; 229 confirmatory firm-years among 27 A-share firms.

## Provenance and limits

- Values are embedded from the v4 public package's result JSONs; the page performs no runtime `fetch`, and this repository ships no separate `claims.json`. The source paths are named in each Evidence row.
- H2: thesis Table 5 reports +0.0843 on the released panel; thesis §3.5 reports +0.211 pre-extension and +0.0009 for a 32-firm extension; the released-panel Python audit returns +0.0841. The page displays +0.0843 as the thesis Table 5 value and +0.0841 as the Python released-panel check. These are different AIRI scales and must not be merged.
- H6b: the thesis/Python point is +4.9894; the package's stage3 JSON is +4.9785. The page displays +4.9894 and retains +4.9785 as a stage3 cross-check. The package README's Table 3 label needs correction.
- H7: γ .1464 (thesis), .0993 (released panel) and .1119 (Python grid) belong to different AIRI scales; attenuation percentages are not comparable across them.
- H9: the package reports four dynamic multipliers at t0–t3; the thesis prose calls the cumulative "three-period". The page displays the four-term package series and cum +24.81 through t3; do not sum only t0–t2.
- MADI coding sheets are an illustrative 0/1/2 reconstruction, not original keystroke-level coding.
- Firm names are anonymised; the public artifact carries no author name.
- The Reader FAQ copy is written in English; the language slicer translates the existing Story and Evidence pages but leaves the FAQ copy in English.
- The page is a public-facing research narrative, not the thesis document or a full replication package.

## Build status

The v4.5 page was audited at 1280×720 on 19 December 2026: 14/14 routes, 0 JS errors, 0 console errors, no canvas overflow. The deployed file is byte-identical to local SHA-256 `d714e24543ef9b697687db4bdb72e83fd0d85a0a7809f04e4e091d93cdf1748a` (3,005,914 bytes) at commit `3c8d63a`.

v4.5 FAQ audit: six cards sit inside the 1280×720 stage with no overflow; each card has one-line question, two-line answer, one-line boundary and footer link; all six FAQ links resolve to the intended Story or Claims Ledger route, and the FAQ navigation item is active only on `#/faq`. The existing 13 routes retain their markup, active-state logic and Evidence drawers.

Interaction audit (v4.4 baseline, unchanged by v4.5): 41/41 declared Evidence rows open with non-empty content — Q1–Q8 (8), Claims Ledger H1a–H9 plus H6b (10), Conventions (9), Replication (7), Explore (7). Each Q1–Q8 has its own READING and Source line; H6b keeps its dedicated six-value p-ladder drawer. No page has duplicate answers. Q1–Q8 `data-r`/`data-src` are preserved from commit `3fbc100`; Q5 cluster range is restored to .038–.043; the H2 ledger answer is restored to the user baseline +.0843 with the Python +.0841 check; the H8 ledger reading changes only 27→32; the original H6b dedicated drawer structure is retained.

v4.2–v4.4 corrections: Story 06 H8 denominator corrected from 27 to 32 firms; the H2 drawer no longer applies the 234× factor to +.0841 (that factor belongs to the thesis 32-firm extension +.0009); Controls drawer CFO denominator corrected to net operating cash flow / total assets; H6b stage3 +4.9785 labelled as a cross-check rather than "legacy must not be used"; Q/ledger active state follows the clicked row; inline favicon removes the `/favicon.ico` 404; Story 04 adds the SF-pilot boundary card; HK coverage text states only the verifiable facts (39 firm-years; 11 of 50 cells missing, all before 2020) because no year-by-year decomposition reproduces 39: the released figure map gives 44, and the 2017–2025 reading gives 40. Q5/ledger cluster range is .035–.043 per thesis §4.2 (the R vcovCL run returns .0346, below the Python range .0376–.0431).

## Deployment

The page is served from this repository's own GitHub Pages endpoint, not from a sub-path of the profile site.

`https://kaito-ayano.github.io/The-Late-Payoff/`

The workflow publishes the committed `index.html` as the Pages artifact. The repository remains the public project record and source note; it does not ship the thesis document or the replication package.
