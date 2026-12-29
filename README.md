# Interpretive Panel Draft

Draft a heritage display panel, preview two sizes, and check the word budget and estimated reading time.

![Running demo](docs/demo.webp)

[Open the browser app](https://surfingcoder.com/apps/interpretive-panel-draft/)

## Run locally

Run the following command in this repository and open [localhost:8000](http://localhost:8000).

    python -m http.server 8000

Edit the sample text to draft your own panel. The count includes the headline, paragraphs and caption. The word budget meter includes a breakdown for the headline, panel text, and caption. Change the reading pace to update the estimate, or switch panel widths to compare line wrapping. The default pace is 150 words per minute.

## Verify

Run the following command with Node.js 22 or newer.

    node --test

## Draft comparisons

Keep named versions of your text alongside reading time and section counts.

Use **Save reading** below the workspace to record up to six results per tab. Name each run, filter unchanged rows or move the last column to the front as a new baseline. Deltas use rounded display values with matching units. Download the full table as an offline HTML report before leaving the page. The report contains your saved text and numbers, so check the contents before sharing. Reloading clears the in-memory notebook.

![Comparison of two readings](docs/notebook.webp)
