# Eduport marketing materials

The brochure catalog at `design_marketing.eduport.in` lets visitors filter marketing materials by course, purpose and type and preview a PDF.

**Access check on 16 Dec 2026** — The HTTP page matched this repository's `index.html`. HTTPS failed certificate hostname validation. Confirm that the custom domain has a valid certificate before sharing the link.

## Pages and the code behind them

| Action | What happens | Code in `index.html` |
| --- | --- | --- |
| Open the catalog | The page fetches the materials list and has a fallback if that request fails. | `fetchBrochures` |
| Filter materials | Course, purpose and type narrow the list. Reset All clears the filters. | `createTabs`, `updateTabs`, `clearFilters` |
| Preview a file | A viewer opens the selected material from Google Drive. | `displayBrochures` and `previewPDF` |

If a brochure is missing, clear the filters first. If the page is showing older materials, check the most recent successful data refresh and the contents of `data/res.json`.

## Deploys

GitHub Pages publishes the root of `main`. The separate `.github/workflows/fetch_data.yml` workflow fetches the catalog on a schedule and commits changes to `data/res.json`.

## Services

GitHub Pages hosts the catalog. Google Apps Script provides the materials list and Google Drive hosts the files.