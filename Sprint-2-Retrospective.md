# Sprint 2 Retrospective

Project: GlossaPane
Date prepared: December 9, 2026

## What Went Well

The individual Swift packages were integrated
into a working macOS application.

The application supports source selection,
screen capture, OCR, language selection,
translation and graphical overlays.

Apple Translation provides a free translation
option without requiring an API key.

All 123 automated tests passed successfully.
Live translation was demonstrated using Safari
and The Little Prince PDF.

Installation instructions, package documentation,
the product backlog and bug management
documentation were updated.

## Additional Development Contributions

Pedro took responsibility for the remaining UI
and overlay functionality originally assigned
to Emanuel, including FR5, FR16, FR17 and FR18.

Pedro integrated the additional functionality,
corrected the integration compilation error,
added Apple Translation and OpenAI providers,
and verified the final application through
automated testing and live demonstrations.

These contributions are documented in
[PR #37](https://github.com/UNO-CSCI4830/GlossaPane/pull/37)
and
[commit 19e6964](https://github.com/UNO-CSCI4830/GlossaPane/commit/19e6964).

## What Could Have Gone Better

Some interface and integration work remained
unfinished until the final development stage.

Overlay layout and window alignment need
additional improvement. Region selection uses
coordinates instead of interactive mouse dragging.

Additional performance, reliability, usability
and compatibility testing is required.

Sprint documentation and meeting records should
have been maintained more consistently.

## Lessons Learned

- Integrate individual components earlier.
- Test regularly on the target operating system.
- Combine automated testing with manual demonstrations.
- Identify incomplete requirements before the deadline.
- Maintain consistent GitHub issue and meeting records.

## Future Improvements

- Interactive screen region selection.
- Improved translation overlay layout.
- Dynamic language switching.
- Performance and reliability measurements.
- Multi-display and window movement testing.
- Additional cloud translation testing.

## Final Outcome

GlossaPane demonstrates an integrated screen
capture, OCR, translation and overlay workflow.

The final application built successfully and
passed all 123 automated tests.

[Final Tested Revision](https://github.com/UNO-CSCI4830/GlossaPane/commit/daa5860)

This retrospective assessment is based on recorded
development results rather than a separately
verified team retrospective meeting.