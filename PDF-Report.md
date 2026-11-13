# PDF Report

At the end of each session, the plugin also saves a PDF report next to the JSON file. Both files use the same calculations from `ReportAggregator`, so the numbers always match.

## What's in it

The report goes in this order:

1. **Title bar** with the student ID and when the session started
2. **Session overview:** start and end time, how long it lasted, number of edits, edits per minute, and how many classes and methods were made
3. **Active vs idle time:** a green and orange bar showing the split, e.g. *Active: 1m 35s (27.1%)*
4. **Compilation:** how many compiles there were, how many worked or failed, the success rate and the error ratio
5. **Error chart:** a red bar for each different error message, with the most common at the top. If there are more than 10, only the top 10 are shown.
6. **Program execution:** how many runs there were and how many ended in an exception
7. **Timeline:** every class and method created during the session, in order, with how far into the session it happened (e.g. `+03:20`)

Every page has a page number at the bottom. If a section has nothing to show (like no errors), it says so instead of showing an empty chart. If the timeline is long, it carries on onto the next page.

_[Add a screenshot of one of your PDF reports here]_

## How it works

There are two classes:

* **`PdfExporter`** decides what goes in the report and where it goes on the page. It also formats things like times (`1h 02m 05s`) and percentages (`33.3%`), and starts a new page when the current one is full.
* **`PdfWriter`** does the actual PDF-making. It can draw text, boxes and lines, then saves it all as a proper PDF file.

Same as with the JSON, we wrote our own PDF code instead of using a library, so the plugin stays as one jar with nothing extra to install.