<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Sprint 1 Plan</span></h1><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Project: GlossaPane</span><br><span>Course: CSCI 4830 – Fall 2026</span><br><span>Sprint 1 presentation: October 26, 2026</span></p><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>This plan summarizes the original requirements and Sprint 1 presentation.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Sprint Goal</span></h2><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Develop the main components of the screen translation application independently and establish how they will communicate during integration.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Task Distribution</span></h2>
Team Member | Requirements | Responsibilities
-- | -- | --
Pedro Rodriguez De Souza | FR1, FR9, FR19 | Start/stop controls, OCR and saved settings
Bryan Calderon | FR2, FR3, FR4, FR10 | Source selection and recognized text handoff
AJ Oltmer | FR6, FR7, FR8 | Screen recording permission, capture and change detection
Mohamed Ismail | FR11, FR12, FR13, FR15 | Translation service and context management
Emanuel Ramirez-Ramirez | FR5, FR16, FR17, FR18 | Target language selection and overlays
Grayson Schmidtke | FR14, FR20 | Translation failure handling and pipeline integration

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Planned Development</span></h2><ul style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p><span>Establish the capture and translation modules.</span></p></li><li><p><span>Support display, window and region source models.</span></p></li><li><p><span>Implement screen recording permission handling.</span></p></li><li><p><span>Implement text recognition using Apple Vision.</span></p></li><li><p><span>Preserve recognized text positions for translation overlays.</span></p></li><li><p><span>Develop translation and context management.</span></p></li><li><p><span>Prepare the user interface and pipeline integration.</span></p></li><li><p><span>Write unit tests for individual components.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Expected Deliverables</span></h2><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Swift package implementations, unit tests, GitHub pull requests and a group presentation explaining the current implementation and remaining work.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>References</span></h2><ul style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p><span>Software Requirements Specification, October 8, 2026.</span></p></li><li><p><span>Sprint 1 group presentation, October 26, 2026.</span></p></li><li><p><a href="https://github.com/UNO-CSCI4830/GlossaPane"><span>Project repository</span></a></p></li><li><p><a href="https://github.com/UNO-CSCI4830/GlossaPane/blob/main/PRODUCT_BACKLOG.md"><span>Product backlog</span></a></p></li></ul># Sprint 1 Plan

Project: GlossaPane  
Course: CSCI 4830 – Fall 2026  
Sprint 1 presentation: October 26, 2026

This plan summarizes the original requirements and Sprint 1 presentation.

## Sprint Goal

Develop the main components of the screen translation application independently and establish how they will communicate during integration.

## Task Distribution

| Team Member | Requirements | Responsibilities |
|---|---|---|
| Pedro Rodriguez De Souza | FR1, FR9, FR19 | Start/stop controls, OCR and saved settings |
| Bryan Calderon | FR2, FR3, FR4, FR10 | Source selection and recognized text handoff |
| AJ Oltmer | FR6, FR7, FR8 | Screen recording permission, capture and change detection |
| Mohamed Ismail | FR11, FR12, FR13, FR15 | Translation service and context management |
| Emanuel Ramirez-Ramirez | FR5, FR16, FR17, FR18 | Target language selection and overlays |
| Grayson Schmidtke | FR14, FR20 | Translation failure handling and pipeline integration |

## Planned Development

- Establish the capture and translation modules.
- Support display, window and region source models.
- Implement screen recording permission handling.
- Implement text recognition using Apple Vision.
- Preserve recognized text positions for translation overlays.
- Develop translation and context management.
- Prepare the user interface and pipeline integration.
- Write unit tests for individual components.

## Expected Deliverables

Swift package implementations, unit tests, GitHub pull requests and a group presentation explaining the current implementation and remaining work.

## References

- Software Requirements Specification, October 8, 2026.
- Sprint 1 group presentation, October 26, 2026.
- [[Project repository](https://github.com/UNO-CSCI4830/GlossaPane)](https://github.com/UNO-CSCI4830/GlossaPane)
- [[Product backlog](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/PRODUCT_BACKLOG.md)](https://github.com/UNO-CSCI4830/GlossaPane/blob/main/PRODUCT_BACKLOG.md)