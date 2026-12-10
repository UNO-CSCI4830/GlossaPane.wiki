# Sprint 2 Scrum Meeting Minutes

## Final Development Progress Record

December 9, 2026

This summary is based on GitHub commits, pull
requests and recorded testing results. Original
scrum meeting dates and attendance are unavailable.

## Development Progress

The existing capture, OCR, translation and
integration components were connected to the
macOS application.

Pedro corrected the integration compilation error
and took responsibility for the remaining UI and
overlay functionality originally assigned to Emanuel.

The additional work included FR5, FR16, FR17
and FR18, with some acceptance criteria remaining
incomplete.

Apple Translation and OpenAI were added while
preserving Google Cloud Translation.

## Final Testing Results

| Package | Tests Passed |
|---|---:|
| GlossaCapture | 72 |
| GlossaTranslation | 28 |
| GlossaIntegration | 23 |
| Total | 123 |

All 123 automated tests passed with zero failures
on the final tested main branch.

Live English-to-Portuguese and English-to-Spanish
translation was demonstrated, including The Little
Prince PDF.

## Remaining Limitations

- Region selection uses manual coordinates.
- Some translated text may exceed overlay boundaries.
- Exact window alignment timing remains unverified.
- Live Google and OpenAI requests remain unverified.
- Additional non-functional testing is required.

## Implementation References

- [Pipeline Integration](https://github.com/UNO-CSCI4830/GlossaPane/pull/34)
- [UI and Overlay - PR #37](https://github.com/UNO-CSCI4830/GlossaPane/pull/37)
- [Integration Correction](https://github.com/UNO-CSCI4830/GlossaPane/commit/67c12bf)
- [UI Implementation](https://github.com/UNO-CSCI4830/GlossaPane/commit/19e6964)
- [Tested Merge Commit](https://github.com/UNO-CSCI4830/GlossaPane/commit/daa5860)
- [Documentation Update](https://github.com/UNO-CSCI4830/GlossaPane/commit/9e4a74e)
- [Installation Tutorial Update](https://github.com/UNO-CSCI4830/GlossaPane/commit/1f223cb)

Original scrum meeting records should be added
if recovered from the team.