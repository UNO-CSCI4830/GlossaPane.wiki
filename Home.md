# GlossaPane Project Wiki

**University of Nebraska at Omaha**

CSCI 4830 – Introduction to Software Engineering

Fall 2026 | Group 4

## Project Overview

GlossaPane is a macOS application that captures screen
content, recognizes text using Apple Vision, translates
the recognized text, and displays translated overlays.

The application supports Apple Translation, Google Cloud
Translation, and OpenAI translation.

## Sprint Documentation

- [Sprint 1 Plan](Sprint-1-Plan)
- [Sprint 1 Scrum Meeting Minutes](Sprint-1-Scrum-Meeting-Minutes)
- [Sprint 1 Retrospective](Sprint-1-Retrospective)
- [Sprint 2 Plan](Sprint-2-Plan)
- [Sprint 2 Scrum Meeting Minutes](Sprint-2-Scrum-Meeting-Minutes)
- [Sprint 2 Retrospective](Sprint-2-Retrospective)

## Project Resources

- [Source Code](https://github.com/UNO-CSCI4830/GlossaPane)
- [SRS](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/GlossaPane_SRS.docx)
- [Installation and Usage Tutorial](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/INSTALLATION.md)
- [Product Backlog](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/PRODUCT_BACKLOG.md)
- [Bug Management](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/BUG_MANAGEMENT.md)

## Final Testing Results

| Package | Tests Passed |
|---|---:|
| GlossaCapture | 72 |
| GlossaTranslation | 28 |
| GlossaIntegration | 23 |
| Total | 123 |

All 123 automated tests passed with zero failures
on December 9, 2026.

[Tested source revision](https://github.com/UNO-CSCI4830/GlossaPane/commit/daa5860)

Known limitations are documented in the product
backlog and package READMEs.

## Additional Development Contributions

During the final development stage, Pedro took
responsibility for the remaining UI and overlay
functionality originally assigned to Emanuel
(FR5, FR16, FR17 and FR18).

Pedro implemented and integrated these features with
AI assistance, corrected the integration compilation
error, added Apple Translation and OpenAI providers,
and ran all 123 automated tests successfully.

Some original acceptance criteria remain incomplete
or require additional manual verification.

### Implementation Evidence

- [Pull Request #37](https://github.com/UNO-CSCI4830/GlossaPane/pull/37)
- [UI Implementation Commit](https://github.com/UNO-CSCI4830/GlossaPane/commit/19e6964)
- [Integration Correction](https://github.com/UNO-CSCI4830/GlossaPane/commit/67c12bf)