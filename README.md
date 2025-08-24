# Bank Marketing Data Cleaning & PostgreSQL-Ready Pipeline (DataCamp)

## 📌 Project Overview
Personal loans are a lucrative revenue stream for banks. In this project, you clean and reshape marketing campaign data so it can be loaded into a **PostgreSQL** database and used for future campaigns.  
You start from a single raw CSV (`bank_marketing.csv`) and produce three tidy tables: **client**, **campaign**, and **economics**.

![Piggy bank](../images/piggy_bank.jpg)

---

## 🗂️ Input & Outputs

### Input
- `data/raw/bank_marketing.csv` — raw marketing data provided by the bank.

### Outputs (saved as CSV)
- `data/processed/client.csv`
- `data/processed/campaign.csv`
- `data/processed/economics.csv`

---

## 🧹 Cleaning Rules & Final Schemas

### `client.csv`

| column | dtype | description | cleaning |
|---|---|---|---|
| `client_id` | `integer` | Client ID | — |
| `age` | `integer` | Client age (years) | — |
| `job` | `object` | Client job type | Replace `.` with `_` |
| `marital` | `object` | Marital status | — |
| `education` | `object` | Education level | Replace `.` with `_`; change `unknown` → `NaN` |
| `credit_default` | `bool` | Credit in default | Boolean: `1` if `"yes"`, else `0` |
| `mortgage` | `bool` | Has housing loan | Boolean: `1` if `"yes"`, else `0` |

<br>

### `campaign.csv`

| column | dtype | description | cleaning |
|---|---|---|---|
| `client_id` | `integer` | Client ID | — |
| `number_contacts` | `integer` | Contacts in current campaign | — |
| `contact_duration` | `integer` | Last contact duration (sec) | — |
| `previous_campaign_contacts` | `integer` | Contacts in previous campaign | — |
| `previous_outcome` | `bool` | Outcome of previous campaign | Boolean: `1` if `"success"`, else `0` |
| `campaign_outcome` | `bool` | Outcome of current campaign | Boolean: `1` if `"yes"`, else `0` |
| `last_contact_date` | `datetime` | Last contact date | Build from `day`, `month`, and `year=2022`; format `YYYY-MM-DD` |

<br>

### `economics.csv`

| column | dtype | description | cleaning |
|---|---|---|---|
| `client_id` | `integer` | Client ID | — |
| `cons_price_idx` | `float` | Consumer price index (monthly) | — |
| `euribor_three_months` | `float` | Euribor 3‑month rate (daily) | — |

---

## 🛠️ Tech Stack
- **Pandas** (data wrangling)
- **Jupyter Notebook** (workflow & documentation)
- **PostgreSQL** (target database)

---

## 📁 Repository Structure
```
📂 bank-marketing-cleaning-pipeline
 ┣ 📂 data
 ┃ ┣ 📂 raw
 ┃ ┃ ┗ bank_marketing.csv
 ┃ ┗ 📂 processed
 ┃   ┣ client.csv
 ┃   ┣ campaign.csv
 ┃   ┗ economics.csv
 ┣ 📂 notebooks
 ┃ ┗ notebook.ipynb
 ┣ 📂 images
 ┃ ┗ piggy_bank.jpg
 ┣ README.md
 ┗ requirements.txt
```

---

## 🚀 Reproduce Locally
1. Create folders and place files as above.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook notebooks/notebook.ipynb
   ```
4. The cleaned CSVs will be written to `data/processed/`.

---

## ✅ Status
Project completed as part of **DataCamp Data Engineer Associate Certification**.
