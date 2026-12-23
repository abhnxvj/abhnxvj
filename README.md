# Abhinav Jain

Data analytics · Applied machine learning · Product engineering

## At a glance

| Repositories | Contributions (last year) | Commits (last year) | Pull requests merged |
| :--- | :--- | :--- | :--- |
| **21** (public + private) | **290** | **73** | **5**, incl. 2 upstream in open-source finance libraries |

<sub>Snapshot: 7 December 2026.</sub>

## About

Electrical Engineering at NSUT, graduating 2027. I build analytics and data tools, mostly SQL-first. The ones I like are the ones that answer *why* a number moved instead of just plotting that it did.

NISM Research Analyst certified, which is where most of the finance-flavoured projects come from. Currently looking at analytics, data and product roles.

### Skills

<img src="./assets/tech-stack-sql.svg" alt="Tech stack: SQL, SQL Server, PostgreSQL, Python, pandas, scikit-learn, PySpark, C++, FastAPI, SQLAlchemy, Chart.js, Supabase, Power BI, and Excel" width="100%" />

| Focus | Stack and methods |
| :--- | :--- |
| **Programming & data** | SQL (SQL Server, PostgreSQL) · Python (pandas, NumPy, scikit-learn) · PySpark · C++ · Data Structures & Algorithms |
| **Analysis & statistics** | Data analysis · Statistics · Hypothesis testing · A/B testing · Machine learning (regression, ensembles, walk-forward validation) |
| **Building & shipping** | FastAPI · SQLAlchemy · Chart.js · Supabase · Vercel and Render deployments |
| **Tools** | Power BI · Advanced Excel · Jira (Agile/Scrum) · Notion · PowerPoint for stakeholder decks · AI productivity tooling |

---

## Featured projects

### Smart Alerts

[Repo](https://github.com/abhnxvj/smart_alerts)

Emails you when news actually changes something about the stocks you hold. It reads company and macro headlines for a portfolio, drops the noise, and ranks what is left by how much of the portfolio is exposed.

It also remembers stories. Once you have been told about a stake buy, the "what we know so far" articles stay quiet, but a raised offer price alerts you again. Results and inflation numbers are shown next to the expected, previous and year-ago figures, and only if the number is really written in a headline.

Python and SQLite, with a GitHub Actions workflow to run it on a schedule. gpt-4o-mini screens every headline and gpt-4o only sees the few that survive.

### IPO Listing Gain Predictor

[Repo](https://github.com/abhnxvj/ipo-listing-gain-predictor) · [Live](https://lspredict.onrender.com/)

Predicts listing-day gain % for Indian mainboard IPOs using only pre-listing signals: grey market premium, subscription numbers, and where the Nifty was sitting.

The honest part is the point of the project. A normal random train/test split scored R² 0.55 and that number was a lie, because the IPO market cooled sharply after 2024. Walk-forward testing (train on the past, predict forward, retrain as new IPOs arrive) brought it down to about 0.50, which is the number I actually trust. Raw GMP on its own scores R² 0.00 despite correlating at 0.52, so it has the direction right and the scale wrong. Fixing the scale is the model's whole job.

### Causa: Automated KPI Diagnostic System

[Repo](https://github.com/abhnxvj/automated_kpi_diagnostic_system_fastapi_sql_python)

Upload a sales CSV and it investigates why revenue moved, rather than charting that it did. Change detection runs a Welch z-test across daily values instead of a fixed percentage threshold, so a 12% swing on 30 orders is treated as noise while the same swing on 30,000 orders gets flagged.

The decomposition is exact arithmetic, not a comparison of percentages, which is what lets the report say "orders explain 71% of the drop" and actually mean it. Every number in the final summary carries the SQL query behind it, with a run button.

FastAPI and PostgreSQL. The LLM only maps messy column names and writes the narrative from evidence that was already computed in SQL.

### BrickOne

[Repo](https://github.com/abhnxvj/brickone-platform) · [Live](https://brick-sigma.vercel.app)

Home loan EMI, affordability, buy-vs-rent and investment analysis in one dashboard. Built for Indian buyers who get quoted an EMI by a bank and have no way to tell whether they can actually carry it.

### OneSeat

[Repo](https://github.com/abhnxvj/oneseat) · [Live](https://oneseat.vercel.app)

JoSAA 2025 final-round closing ranks for every IIT, NIT, IIIT and GFTI, filterable by category, branch, and home-state quota. I built it because the official counselling PDFs are close to unusable when you are actually trying to fill choices.

### SQL Server Data Warehouse

[Repo](https://github.com/abhnxvj/data-warehouse)

Bronze, silver and gold layers over ERP and CRM sources. ETL and cleaning in T-SQL, star schema on top for sales, customer and product analysis.

---

## Open source

Merged fixes in two Python quant-finance libraries (backtesting and performance analytics):

- **[pmorissette/bt#703](https://github.com/pmorissette/bt/pull/703)**: PTE rebalance checks now ignore inactive securities.
- **[pmorissette/ffn#470](https://github.com/pmorissette/ffn/pull/470)**: Pain and Ulcer performance ratios now handle an integer risk-free rate correctly.

---

<details>
<summary><strong>Leadership & collaboration</strong></summary>

Vice President at the Finance & Economics Society, NSUT. Ran finance sessions for 400+ students and headed Maudrik at Consilium'25, which grew participation 350% over the previous edition.

Team collaboration · Problem solving · Strategic thinking · Business acumen · Presentation and communication skills

</details>

### Connect

LinkedIn: abhinavjain0413 · Email: abhinavjain0413@gmail.com
