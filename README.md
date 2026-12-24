# Abhinav Jain

Forward Deployed Engineering

[View my portfolio](https://www.abhinavworks.in)

## At a glance

| Repositories | Contributions | Commits (last year) | Pull requests merged |
| :--- | :--- | :--- | :--- |
| **22** (public + private) | **310+** | **230+** | **8** in open-source projects |

<sub>Snapshot: 23 December 2026. Repositories exclude forks.</sub>

## About

B.Tech student at NSUT, graduating 2027. I like starting from a problem someone actually has, then building and deploying the tool that fixes it: the data pipeline, the model or LLM step, and the web app on top. Mostly SQL-first, and mostly about *why* a number moved instead of just plotting that it did.

NISM Research Analyst certified, which is where most of the finance-flavoured projects come from. Currently looking at Forward Deployed AI/ML roles.

### Skills

<img src="./assets/tech-stack-sql.svg" alt="Tech stack: SQL, SQL Server, PostgreSQL, Python, pandas, scikit-learn, PySpark, C++, FastAPI, SQLAlchemy, Chart.js, Supabase, AI Fundamentals, Machine Learning, Deep Learning, RAG, LangChain, and AI Evaluation" width="100%" />

| Focus | Stack and methods |
| :--- | :--- |
| **Programming & data** | SQL (SQL Server, PostgreSQL) · Python (pandas, NumPy, scikit-learn) · PySpark · C++ · Data Structures & Algorithms |
| **Analysis & statistics** | Data analysis · Statistics · Hypothesis testing · A/B testing |
| **AI & LLMs** | AI Fundamentals · Machine learning (regression, ensembles, walk-forward validation) · Deep Learning · RAG · LangChain · AI Evaluation |
| **Building & shipping** | FastAPI · SQLAlchemy · Chart.js · Supabase · Vercel and Render deployments |
| **Tools** | Power BI · Advanced Excel · Jira (Agile/Scrum) · Notion · PowerPoint for stakeholder decks · AI productivity tooling |

---

## Featured projects

### Smart Alerts

**Python, LLM API, SQLite, GitHub Actions** | [GitHub](https://github.com/abhnxvj/smart_alerts) | [Deck](https://drive.google.com/drive/folders/1-JpZJg7FAUb_VuDH4hFhx0T9UvFGPJTD)

- **Problem:** Retail investors busy with their careers can't read hundreds of headlines a day.
- Built a system that reads news hourly for 30 stocks and emails key stories, ranked by holding size.
- AI rates each headline and tracks a story as a series of events, so it judges impact better and skips repeats.
- **Result:** In the first live run, 770 headlines became 13 alerts, cutting the noise by about 98%.

### IPO Listing Gain Predictor

**Python, Pandas, Scikit-learn, FastAPI** | [GitHub](https://github.com/abhnxvj/ipo-listing-gain-predictor) | [Web App](https://lspredict.onrender.com/)

- **Problem:** Retail investors apply to IPOs on hype and lean only on GMP, which is easy to manipulate.
- Collected the data from multiple sites, using web scraping for the IPO, subscription and GMP data.
- Built a model on 310+ Indian IPOs that predicts listing-day gain from subscription, GMP and Nifty data.
- Used walk-forward validation, testing only on IPOs the model had never seen, just like in real life.
- **Result:** MAE of 11 pp and R² of 0.50; showed gains follow demand, not company fundamentals.

### Automated KPI Diagnostic System

**SQL, Python, Statistics, LLM API** | [GitHub](https://github.com/abhnxvj/automated_kpi_diagnostic_system_fastapi_sql_python) | [Web App](https://causa-insights.onrender.com)

- **Problem:** When revenue or orders drop, teams spend hours slicing dashboards to find out why.
- Built a tool that tracks 8+ business metrics, flags only real changes and runs root cause analysis on them.
- All numbers come from SQL and AI only writes the summary: less hallucination, 99.9% lower AI cost.
- **Result:** On 40 test cases it found the right root cause 87.5% of the time, with zero false alarms.

### BrickOne

**JavaScript, Chart.js, Supabase, Vercel** | [GitHub](https://github.com/abhnxvj/brickone-platform) | [Web App](https://brick-sigma.vercel.app)

- **Problem:** Home buyers get quoted an EMI by a bank and can't tell whether they can actually carry it.
- Built four tools in one dashboard: loan EMI, affordability, buy vs rent and investment analysis.
- Added an EMI stress ratio that flags when the EMI takes too large a share of income.

### OneSeat

**HTML, JavaScript** | [GitHub](https://github.com/abhnxvj/oneseat) | [Web App](https://oneseat.vercel.app)

- **Problem:** The official JoSAA counselling PDFs are close to unusable when you are filling choices.
- Built a search tool for 2025 final-round closing ranks across every IIT, NIT, IIIT and GFTI.
- Filters by category, branch, institute type and home state.

### SQL Server Data Warehouse

**T-SQL, SQL Server, Star Schema** | [GitHub](https://github.com/abhnxvj/data-warehouse)

- **Problem:** Sales, customer and product data sits in separate ERP and CRM files that don't line up.
- Built bronze, silver and gold layers, with loading and cleaning done in T-SQL stored procedures.
- Modelled the gold layer as a star schema for sales, customer and product analysis.

---

## Open source

Merged fixes in **[yfinance](https://github.com/ranaroussi/yfinance)**, the Python library for Yahoo Finance market data:

- **[ranaroussi/yfinance#3086](https://github.com/ranaroussi/yfinance/pull/3086)**: Yahoo changed its data codes, and Total Revenue, EPS and average shares went missing from income statements for every ticker. Mapped the new codes and brought the rows back with no extra requests.
- **[ranaroussi/yfinance#3102](https://github.com/ranaroussi/yfinance/pull/3102)**: Follow-up that restored the missing Dividend Per Share row the same way.

---

<details>
<summary><strong>Leadership</strong></summary>

**Vice President, Finance & Economics Society, NSUT** | June 2024 - Present

- Headed Consilium'26 with departments, college admin and batches; drew ~10,000 participants.
- Led Maudrik at Consilium'25 as Event Head; grew participation by 350% through planning and outreach.
- Founded and led Fincore, a student equity research collective studying questions mainstream reports miss.
- Delivered finance sessions to 400+ students as lead of the SIG team.

</details>

### Connect

[LinkedIn](https://www.linkedin.com/in/abhinavjain0413/) · [Email](mailto:abhinavjain0413@gmail.com)
