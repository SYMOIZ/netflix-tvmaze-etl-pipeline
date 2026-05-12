<div align="center">

# TV Show ETL Pipeline

### Investigating Netflix Movies and Guest Stars in *The Office*

**Designed and developed by [Syed Moiz](https://github.com/symoiz)**

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white&style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white&style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white&style=flat-square)
![pandas](https://img.shields.io/badge/pandas-Data%20Layer-150458?logo=pandas&logoColor=white&style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-22c55e?style=flat-square)

A production-style ETL (Extract, Transform, Load) pipeline — **designed and built entirely from scratch** — that pulls live TV show data from the public [TVMaze API](https://www.tvmaze.com/api), normalises ratings to a standardised 5-point scale, and persists results to both CSV and SQLite with a full audit log at every stage.

![Banner](./assets/netflix.png)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Pipeline Architecture](#pipeline-architecture)
- [API & Data Schema](#api--data-schema)
- [Pipeline Functions](#pipeline-functions)
- [Sample SQL Queries](#sample-sql-queries)
- [Engineering Decisions](#engineering-decisions)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## Overview

This project demonstrates a complete, end-to-end data pipeline built around three core stages:

| Stage | What it does |
|-------|--------------|
| **Extract** | Calls `GET https://api.tvmaze.com/shows`, deserialises the JSON response, and loads it into a pandas DataFrame |
| **Transform** | Unwraps the API's nested `rating` object, discards null entries, and derives a `Rating_5` column (10-point → 5-point scale) |
| **Load** | Writes the processed dataset to a CSV file **and** a SQLite database table for immediate ad-hoc querying |

A timestamped log entry is appended before and after every stage, providing a lightweight audit trail with zero external infrastructure.

> All pipeline logic — extraction, transformation, dual-format loading, SQL querying, and the logging system — was **designed and implemented by Syed Moiz**.

---

## Project Structure

```
CaseStudyInvestigatingNetflixMoviesandGuestStarsinTheOffice/
│
├── notebooks/
│   └── movie_project.ipynb     # Main ETL notebook — start here
│
├── assets/
│   └── netflix.png             # Project banner
│
├── data/                       # Auto-created at runtime (git-ignored)
│   ├── movies_api_data.csv     # CSV output produced by load_to_csv()
│   └── MoviesAPI_DB.db         # SQLite database produced by load_to_db()
│
├── logs/                       # Auto-created at runtime (git-ignored)
│   └── movies_logs.txt         # Timestamped audit log produced by log_progress()
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

> `data/` and `logs/` are excluded from version control and are created automatically the first time the notebook is executed.

---

## Technology Stack

| Tool | Role |
|------|------|
| **Python 3.7+** | Core language |
| **[pandas](https://pandas.pydata.org/)** | In-memory data manipulation and transformation |
| **[requests](https://requests.readthedocs.io/)** | HTTP client for API extraction |
| **[sqlite3](https://docs.python.org/3/library/sqlite3.html)** | Serverless relational database (Python stdlib) |
| **Jupyter Notebook** | Interactive development and reproducible execution |

---

## Installation

### Prerequisites

- Python **3.7** or later
- `pip`

### 1 — Clone the repository

```bash
git clone https://github.com/symoiz/CaseStudyInvestigatingNetflixMoviesandGuestStarsinTheOffice.git
cd CaseStudyInvestigatingNetflixMoviesandGuestStarsinTheOffice
```

### 2 — Create a virtual environment *(recommended)*

```bash
# Create
python -m venv .venv

# Activate — Windows
.venv\Scripts\activate

# Activate — macOS / Linux
source .venv/bin/activate
```

### 3 — Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Run interactively

```bash
jupyter notebook notebooks/movie_project.ipynb
```

Execute cells from top to bottom. Each cell is labelled by pipeline stage.

### Run non-interactively (CI / automation)

```bash
jupyter nbconvert --to notebook --execute notebooks/movie_project.ipynb \
    --output notebooks/movie_project_executed.ipynb
```

### Expected outputs

After a successful run you will find:

| Path | Description |
|------|-------------|
| `data/movies_api_data.csv` | Flat CSV — all shows with `Rating_5` appended |
| `data/MoviesAPI_DB.db` | SQLite database containing the `MoviesAPI` table |
| `logs/movies_logs.txt` | Timestamped log of every pipeline stage |

---

## Pipeline Architecture

```
┌──────────────────────┐
│     TVMaze REST API  │  GET /shows  →  JSON array of show objects
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│       Extract        │  requests  →  pd.DataFrame
│   extract()          │  ← developed by Syed Moiz
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│      Transform       │  Unwrap rating dict  →  numeric
│   transform()        │  Derive Rating_5 = round(rating / 2, 1)
│                      │  ← developed by Syed Moiz
└──────────┬───────────┘
           │
           ├────────────────────────┐
           ▼                        ▼
┌─────────────────┐      ┌─────────────────┐
│   load_to_csv() │      │  load_to_db()   │
│   CSV file      │      │  SQLite table   │
│  ← Syed Moiz   │      │  ← Syed Moiz   │
└─────────────────┘      └─────────────────┘
           │
           ▼
┌──────────────────────┐
│    log_progress()    │  Appends timestamped entry to logs/movies_logs.txt
│    ← Syed Moiz      │  Called at every stage boundary
└──────────────────────┘
```

---

## API & Data Schema

### Source — TVMaze `/shows`

The TVMaze API returns a JSON array of show objects. The fields consumed by this pipeline are:

| Field | API type | Notes |
|-------|----------|-------|
| `id` | `integer` | Unique show identifier |
| `name` | `string` | Show title |
| `type` | `string` | Content type — `Scripted`, `Reality`, `Animation`, etc. |
| `language` | `string` | Primary broadcast language |
| `genres` | `array<string>` | Genre tags |
| `rating` | `object` | `{"average": <float\|null>}` — **not** a plain number |

> **Key detail:** The `rating` field is a **nested object** (`{"average": 7.3}`), not a scalar. The custom `transform()` function — written by Syed Moiz — unwraps this before performing any arithmetic. Without that step, dividing a dict by an integer raises a `TypeError`.

### Output — `MoviesAPI` table

| Column | SQLite type | Description |
|--------|-------------|-------------|
| `id` | `INTEGER` | Unique show identifier |
| `name` | `TEXT` | Show title |
| `type` | `TEXT` | Content type |
| `language` | `TEXT` | Primary language |
| `genres` | `TEXT` | Genre list (serialised) |
| `rating` | `REAL` | Original 10-point average rating |
| `Rating_5` | `REAL` | Derived 5-point rating — added by `transform()` |

---

## Pipeline Functions

> All six functions below were **designed and implemented by Syed Moiz** as original work.

---

### `log_progress(message: str)`

Appends a timestamped entry to `logs/movies_logs.txt`. Creates the directory on first call so the pipeline works immediately on a fresh clone with no manual setup.

```python
log_progress("ETL pipeline initiated.")
# → 2024-06-01 14:32:01.456789 : ETL pipeline initiated.
```

---

### `extract(api_url: str) → pd.DataFrame`

Issues a `GET` request to `api_url`, parses the JSON response, and returns a pandas DataFrame. Raises `requests.HTTPError` on any non-2xx status so failures surface immediately rather than silently producing empty output.

```python
df = extract("https://api.tvmaze.com/shows")
# Returns a DataFrame with ~250 rows and columns matching the TVMaze schema
```

---

### `transform(df: pd.DataFrame) → pd.DataFrame`

Unwraps the `rating` column from `{"average": x}` to a plain float, then derives `Rating_5`:

```
Rating_5 = round(rating / 2, 1)
```

Shows with `null` ratings receive `NaN` and are preserved rather than dropped, keeping the dataset complete.

```python
df = transform(df)
# df now has a 'Rating_5' column alongside the cleaned 'rating' column
```

---

### `load_to_csv(df: pd.DataFrame, output_path: str)`

Exports the DataFrame to CSV at `output_path`. Parent directories are created automatically if they do not exist.

```python
load_to_csv(df, "../data/movies_api_data.csv")
# Writes data/movies_api_data.csv relative to the repo root
```

---

### `load_to_db(df: pd.DataFrame, sql_conn: sqlite3.Connection, table_name: str)`

Loads the DataFrame into a SQLite table using `if_exists='replace'` — a full refresh strategy that guarantees the table always reflects the latest API response.

```python
conn = sqlite3.connect("../data/MoviesAPI_DB.db")
load_to_db(df, conn, "MoviesAPI")
```

---

### `run_query(query_statement: str, sql_conn: sqlite3.Connection) → pd.DataFrame`

Executes a SQL `SELECT` statement, prints a formatted result table, logs the query text, and returns the result as a DataFrame for further use.

```python
result = run_query("SELECT name, Rating_5 FROM MoviesAPI WHERE Rating_5 >= 4.5", conn)
```

---

## Sample SQL Queries

Run these against `data/MoviesAPI_DB.db` using the `run_query()` function or any SQLite client.

```sql
-- All shows with their normalised rating
SELECT id, name, type, language, Rating_5
FROM MoviesAPI;

-- Highly rated shows (4.5 stars and above)
SELECT name, Rating_5
FROM MoviesAPI
WHERE Rating_5 >= 4.5
ORDER BY Rating_5 DESC;

-- Show count grouped by content type
SELECT type, COUNT(*) AS total
FROM MoviesAPI
GROUP BY type
ORDER BY total DESC;

-- Shows with no community rating on record
SELECT name, type
FROM MoviesAPI
WHERE rating IS NULL;
```

---

## Engineering Decisions

The following issues were identified and resolved by Syed Moiz during development:

| Issue | Root cause | Resolution |
|-------|-----------|------------|
| `TypeError: unsupported operand type(s) for /: 'dict' and 'int'` | TVMaze returns `rating` as `{"average": float\|null}`, not a scalar | `transform()` now unwraps the dict via `.apply()` before dividing |
| `TypeError` inside `load_to_db` | `if_exist='replace'` is not a valid pandas parameter | Corrected to `if_exists='replace'` |
| `run_query` calls never executed | Both calls were appended on the same line as `load_to_db` in the main cell | Separated into individual, clearly labelled statements |
| Log directory absent on fresh clone | `open()` raises `FileNotFoundError` if `logs/` does not exist | `log_progress()` now calls `os.makedirs(..., exist_ok=True)` before writing |
| Broken relative paths when notebook runs from `notebooks/` | Original paths assumed the working directory was the repo root | All output paths updated to `../data/` and `../logs/` |

---

## Contributing

Contributions, suggestions, and bug reports are welcome.

### Workflow

1. **Fork** the repository and create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Implement** your changes and verify the notebook runs cleanly end-to-end.

3. **Commit** with a descriptive message following the [Conventional Commits](https://www.conventionalcommits.org/) format:

   ```bash
   git commit -m "feat: add incremental load with deduplication"
   git commit -m "fix: handle empty API response gracefully"
   git commit -m "docs: expand SQL query examples"
   ```

4. **Open a pull request** against `main`. Include a summary of what changed and why.

### Ideas for future development

- Retry logic and exponential back-off for transient API failures
- Incremental loading (`if_exists='append'`) with timestamp-based deduplication
- Configurable API endpoint via CLI argument or environment variable
- Data-quality validation layer before the load stage
- Visualisation dashboard (Matplotlib or Plotly) built on top of the SQLite output
- Pytest test suite covering each pipeline function in isolation

---

## Author

**Syed Moiz**
All code, pipeline design, data schema, SQL queries, and documentation in this repository were created by Syed Moiz as original work.

- GitHub: [@symoiz](https://github.com/symoiz)
- LinkedIn: [linkedin.com/in/symoiz](https://linkedin.com/in/symoiz)
- Email: symoiz2003@gmail.com

---

## License

This project is released under the [MIT License](./LICENSE).
You are free to use, modify, and distribute this work with attribution.
