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
