# College-town home sales

This repository is your starting point for the Home Sales case. It already holds the dataset, its description sheet, project instructions for your AI coding agent, and outlines of the README and agent log that the case asks for.

1. **Turn on GitHub Pages.** In this repository, open **Settings**, then **Pages**. Under "Build and deployment," set **Source** to **GitHub Actions**. GitHub may suggest workflows to add. Skip them: this repository already has one, `.github/workflows/pages.yml`.
2. **Publish for the first time.** Open the **Actions** tab, choose **Publish site to GitHub Pages** in the sidebar, click **Run workflow**, then click **Run workflow** again to confirm. If the tab already shows a failed run from when you created the repository, that's expected: Pages wasn't turned on yet. When the new run shows a green check, your site is at `(https://secure-program452.github.io/campustown-site/?loc=c%3ASavoy%2C%20IL&la_min=1230&la_max=4200)`. It shows a placeholder page until you replace `index.html`.

    From then on, every push to the main branch publishes the site within a few minutes. If the live site doesn't show a change, open the **Actions** tab. A red X means the publish failed, and the run's log says why.
3. **Open the repository in your AI coding agent.** Its project instructions are in `AGENTS.md`. If your agent reads its instructions from a file with a different name, check its documentation and copy `AGENTS.md` to that name. Add to the instructions as you learn what your agent needs.
4. **Read `docs/data_description_sheet.md`** before you ask the agent for any analysis.
5. **Build in small steps,** as the setup guide describes. Add an entry to `AGENT_LOG.md` each time you work with the agent.
6. **Fill in every section below** before you submit.

| Path | What it is |
|---|---|
| `index.html` | A placeholder page. Replace it with your site. |
| `data/college_town_home_sales.csv` | The dataset, version 1.0: 35,442 rows. Your site reads this file. |
| `data/college_town_home_sales.xlsx`, `.sqlite`, `.duckdb`, `.parquet` | The same data in Excel, SQLite, DuckDB and Parquet formats, with identical values |
| `docs/data_description_sheet.md` | What every column means, and five problems in the data |
| `AGENTS.md` | Project instructions for your AI coding agent |
| `AGENT_LOG.md` | Your agent log |
| `scripts/` | Scripts that make smaller data files for the site |
| `.github/workflows/pages.yml` | Publishes the site to GitHub Pages each time you push to main. It publishes your files as they are. If you switch to a framework that needs a build step, have your agent update it. |

Don't edit any of the five dataset files. Your site needs only the CSV file. The other formats make it easier to check numbers a second way, for example with a pivot table in Excel or a SQL query on the SQLite file. In SQLite and DuckDB, the table is named `home_sales`.

## What this site is for

The College-town home sale website hosts a deep analysis of home sales in 11 college towns. Viewers will have the option to filter through the dataset or view premade visualizations. It's a data report on home sales, built from one dataset of 35,442 sales collected in March 2026. It answers ten questions about prices, time on market and distance from campus, and it adds an interactive Explore tool. 

## Live site

https://secure-program452.github.io/campustown-site/

## Data notes

The rows I left out of price-based answers are the 40 sales under $10,000 (including one at $0) and the 31 sales over $5,000,000, 71 in all, so 35,371 sales count. Those rows stay in the file, and Insights P1 describes them. Days on market uses only the rows with both a list date and a contract date, and a blank is never treated as zero. Rows that share a street address are kept, because listing_id is the key and the units at one address are real separate sales. Living area of 0 is treated as missing, and in Explore a living-area filter only drops rows when the range has been narrowed. Basement and fireplace blanks count as Unknown, and garage has no blanks. Each city is placed on the map at the median coordinates of its own sales, and campus areas are assigned by each property's coordinates, not its city label. Medians are used unless a question asks for a mean, and prices are rounded to whole dollars._

## Tools we used

Claude Code on the web, Haiku 5.5

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.

