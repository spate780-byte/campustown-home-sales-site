# College-Town Home Sales Dashboard

An interactive, browser-based dashboard for exploring the College-town home sales dataset. It includes a general sales dashboard, ten graded questions (Q1–Q10), and a data-quality report, with calculations and charts generated from the source CSV.

Link to the live site: spate780-byte.github.io/campustown-home-sales-site/

## Data and methods

The site reads `data/college_town_home_sales.csv` directly in the browser. Unless a question specifies otherwise, sale-price analyses include prices from $10,000 to $5,000,000, inclusive. Days on market is the number of whole days between listing and contract dates; records missing either date are excluded. Blank garage, basement, and fireplace values are treated as unknown. Sales are retained by `listing_id`; a repeated street address is not treated as a duplicate.

The source is the College-town home sales dataset, version 1.0 (2026), University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026. Definitions, column notes, and known data limitations are in [`docs/data_description_sheet.md`](docs/data_description_sheet.md).

The coding agent I used to build this sit was GitHub Copilot. 

## Repository

| Path | Purpose |
|---|---|
| `index.html` | Dashboard, Q1–Q10 reports, styles, and browser-side calculations |
| `data/college_town_home_sales.csv` | Source data used by the site |
| `docs/data_description_sheet.md` | Dataset definitions and limitations |
| `AGENTS.md` | Project instructions |
| `AGENT_LOG.md` | Implementation and verification history |
| `.github/workflows/pages.yml` | Publishes the repository root to GitHub Pages |

GitHub Pages publishes the site from the repository root after changes reach `main`. The other dataset formats in `data/` are retained for independent analysis and should not be edited.
