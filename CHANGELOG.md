# Changelog

All notable changes to this repository are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Repository README with Caliper description and structure (#1).
- This changelog.
- SDPi Microlearning course README with module list, status and links.
- "How to make changes" instructions and detailed course status in the root README.
- SDPi Microlearning modules M1, M2a, M2b, M3, M4, M5 and M6 as Markdown, linked from the course README.
- Caliper logo, and Critical Software and Vector Informatik logos in a Contributors section (`assets/`).
- SDPi Microlearning modules M0 (optional primer), M7, M8 and M9 as Markdown. M10 (External Control) is listed as planned.

### Changed
- M1 to M6 rewritten in a plain, neutral style: learning outcomes stated once at the top, header fields as a list, no emojis, no callout boxes for ordinary points, no version footer.
- M1, M2b: profile names follow the IHE SDPi specification; SDPi-R is Reporting, not "real-time".
- M2a: BICEPS descriptors can change at runtime (review of #2); authentication precedes the service description; MDPWS named; the alert system and the SCO attach to an MDS or VMD.
- M2b: CSF is Clinical System Function and SFC is System Function Contribution (review of #2).
- M5: PAT and CAT are Plugathon and Connectathon events, and preparatory testing is its own step (review of #2); Gemini is the joint HL7–IHE programme, not a test tool (review of #3).
- M6: the EU CRA excludes products covered by the EU MDR or IVDR (review of #2).
- M4, M5 and M6 link to the newly added modules instead of "coming soon".
- M8: limits apply to limit alert conditions only; other conditions are evaluated without a source metric or limits (review of #3).

### Removed
- SDPi Microlearning Word files — outdated against the Markdown modules; a new Word version will be generated after this review is merged.
- `training/readme.md` — replaced by the course README.
