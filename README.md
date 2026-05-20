# 🔍 UK Data Science Job Market Analyser

> An NLP-powered analysis of the UK data science job market — extracting in-demand skills, salary distributions, and seniority breakdowns from real job listings to help aspiring data scientists focus their learning.

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

**[Notebook](job_market.ipynb)**

---

## Table of contents

- [Project overview](#project-overview)
- [Key findings](#key-findings)
- [Dataset](#dataset)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [How to run locally](#how-to-run-locally)
- [Limitations and future work](#limitations-and-future-work)
- [Acknowledgements](#acknowledgements)

---

## Project overview

Aspiring data scientists often struggle to know which skills to prioritise — should they focus on Python or R? SQL or NoSQL? Cloud platforms or deep learning frameworks? This project answers those questions directly by analysing 635 real UK data science job listings, extracting required skills using NLP, and visualising salary and seniority distributions across the market.

The project is deliberately meta — using data science to understand data science hiring — making it immediately relevant to anyone entering the field.

---

## Key findings

**Machine learning is the most requested skill** — appearing in 260 out of 635 job listings (41%), ahead of SQL (167), TensorFlow (135), and Python (85).

**Python is sixth, not first** — despite being the dominant data science language, Python ranks below Machine Learning, SQL, TensorFlow, R, and Azure. This suggests employers assume Python as a baseline and value specialised skills on top of it.

**Cloud platforms are essential** — Azure (107), AWS (72), and Google Cloud Platform (69) all appear in the top 10, reflecting the industry's shift toward cloud-native data infrastructure.

**Communication skills are explicitly listed** — appearing prominently in the word cloud analysis, confirming that UK employers value the ability to communicate findings to non-technical stakeholders as much as technical ability.

**London dominates but commands a premium** — the vast majority of roles are London-based, with median salaries significantly higher than other UK cities. Manchester is the strongest alternative hub.

**Mid-level roles dominate the market** — 439 of 635 roles (69%) are mid-level, with only 5 explicitly junior roles. This suggests the market rewards candidates who can position themselves above entry level.

---

## Dataset

### Source

| Dataset | Source | Rows | Licence |
|---|---|---|---|
| UK Data Science Jobs | Kaggle | 635 | Public |

### Key columns used

| Column | Description |
|---|---|
| `Job Title` | Role title — used to extract seniority level |
| `Skills` | Comma-separated list of required skills |
| `Salary` | Annual salary in GBP |
| `City` | Job location |
| `Remote` | Whether the role is remote |
| `Country` | Country — filtered to England |

---

## Project structure

```
ds-job-market/
│
├── job_market.ipynb        # Full analysis: skill extraction, salary analysis, visualisations
├── Cleaned_Dataset.csv     # UK data science job listings
├── .gitignore
└── README.md
```

---

## Methodology

### 1. Data loading and exploration

635 UK data science job listings were loaded from a Kaggle dataset. Initial exploration revealed all rows had salary data (mean £65k) and skills listed as comma-separated strings.

### 2. Skill extraction

Skills were extracted by splitting the comma-separated `Skills` column, stripping whitespace, and flattening into a single list of 2,946 individual skill mentions. A `Counter` was used to rank skills by frequency.

### 3. Seniority classification

A keyword-matching function was applied to job titles to classify roles into Junior, Graduate, Mid, Senior, and Lead categories. Roles with no seniority keyword defaulted to Mid.

### 4. Visualisations

Three visualisations were produced:
- **Interactive bar chart** (Plotly) — top 20 most requested skills by frequency
- **Box plot** (Plotly) — salary distribution by UK city
- **Word cloud** — visual representation of skill frequency
- **Pie chart** (Plotly) — seniority level breakdown

---

## How to run locally

### Prerequisites

- Python 3.10+
- Anaconda recommended

### 1. Clone the repo

```bash
git clone https://github.com/emmanuellabinjo/ds-job-market.git
cd ds-job-market
```

### 2. Install dependencies

```bash
pip install pandas plotly wordcloud
```

### 3. Run the notebook

Open `job_market.ipynb` and run all cells in order.

---

## Limitations and future work

### Current limitations

- **Static dataset**: The analysis is based on a snapshot of job listings from early 2024. The job market changes continuously — skills in demand today may differ from six months ago.

- **635 listings is a small sample**: A larger dataset (5,000+ listings) would give more statistically reliable skill frequency rankings.

- **Skills column is pre-extracted**: The dataset came with skills already parsed. In a production version, skills would be extracted directly from raw job description text using NLP (spaCy NER or a custom skills dictionary).

- **No time dimension**: The dataset doesn't allow trend analysis — which skills are growing in demand vs declining?

### Planned improvements

- [ ] Set up a weekly automated scraper using Reed API to keep the dataset live
- [ ] Add a GitHub Actions cron job to refresh data and regenerate charts automatically
- [ ] Extract skills directly from raw job descriptions using spaCy
- [ ] Add trend analysis — track skill frequency changes over time
- [ ] Build an interactive Plotly Dash dashboard as a live web app
- [ ] Expand to include LinkedIn and Adzuna job data for broader coverage

---

## Acknowledgements

- Kaggle dataset contributors for the UK job listings data
- [Plotly](https://plotly.com/) for interactive visualisations
- [WordCloud](https://github.com/amueller/word_cloud) by Andreas Mueller

---

## Licence

This project is licensed under the MIT Licence.

---

*Built as part of a data science portfolio. Questions or suggestions? Open an issue or connect on [LinkedIn](https://linkedin.com/in/emmanuel-labinjo).*