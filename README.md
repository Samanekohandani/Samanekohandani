# Hi, I'm Samaneh Kohandani 👋

**Aspiring Data Analyst in Toronto, Canada** · open to Data Analyst roles

I turn raw data into answers people can act on: collecting it from APIs and the web, cleaning and joining it in Python and SQL, testing whether the results hold up, and presenting them in interactive dashboards.

## 🛠️ Skills
| Area | Tools |
|---|---|
| Programming & analysis | Python, pandas, NumPy |
| Databases | SQL (joins, CTEs, window functions, temp tables), SQLite |
| Data collection | REST APIs (`requests`, JSON), web scraping (BeautifulSoup) |
| Visualization | Tableau, Plotly, interactive HTML dashboards |
| Workflow | Jupyter, Google Colab, Git & GitHub, GitHub Pages |

## 📊 Featured projects
### [Do Canada's big banks pass rate changes on to borrowers and savers?](https://github.com/Samanekohandani/canada-bank-rate-pass-through-sql) · SQL
A SQLite database of official Bank of Canada data: 35 rate series and 33,000+ observations from 1967 to 2026.
- Designed the schema and views (`LAG` to find every policy move, a running `SUM` to group them into rate cycles)
- Six analysis queries with CTEs, window functions, pivots and a temporary table
- Interactive [Tableau Public dashboard](https://public.tableau.com/app/profile/samaneh.kohandani/viz/CanadaBankRatePass-Through/DoCanadasbigbankspassBankofCanadaratechangesontoborrowersandsavers) of the results
- Found that posted savings rates stayed at 0.01% through the 2022–23 hikes while prime rose 4.75 points, and that the banks have kept prime 0.20 points further above the policy rate since 2015

### [How do Canada's Big Six banks react to Bank of Canada rate decisions?](https://github.com/Samanekohandani/canadian-banks-interest-rates) · Python
An event study of every Bank of Canada rate change since 2009 across RBC, TD, Scotiabank, BMO, CIBC and National Bank.
- Combines the Bank of Canada Valet API, web scraping and Yahoo Finance market data
- Measures each bank's return against the TSX after hikes and cuts, with t-statistics and a robustness check without the March 2020 crash
- Includes a data-quality check that catches provisional errors in the central bank's own data
- Answers the same questions in SQL and presents them in an [interactive dashboard](https://samanekohandani.github.io/canadian-banks-interest-rates/dashboard.html)

## 📫 Contact
[LinkedIn](https://www.linkedin.com/in/samanehkohandani)
