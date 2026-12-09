# Survey Analysis: Service Quality, Satisfaction and Loyalty

An AI-assisted, end-to-end analysis of a citizen-service survey (SPSS file, 340 raw responses, 325 after cleaning). The project takes the raw data through inspection, cleaning, exploratory analysis, an Excel dashboard and business insights.

> **Built with AI tools:** Cursor AI (main tool), with Antigravity and OpenCode also used. Every step was driven by written prompts, and every result was checked against the data before it was kept.

---

## Project goal

Understand how respondents rate a public service across 8 areas, which areas drive Satisfaction and Loyalty, and what should be improved first.

## Data at a glance

- **Source:** SPSS file with 3 demographic questions (Gender, Age, Education) and 52 Likert-scale questions (1 = Totally Disagree, 5 = Totally Agree)
- **Eight topics:** Ease of Interaction, Fulfillment, Security & Privacy, Citizen Care, Trustworthiness, Perceived Value, Satisfaction, Loyalty
- **Size:** 340 raw rows × 55 columns → 325 rows × 67 columns after cleaning

---

## Workflow

```
Raw .sav  →  1. Inspect  →  2. Clean  →  3. Explore (EDA)  →  4. Dashboard  →  5. Insights  →  6. One results workbook
```

| Stage | What was done | Result |
|---|---|---|
| **1. Inspection** | Loaded the SPSS file with codes and labels. Checked missing values, exact duplicates, ratings outside 1–5, and respondents who gave the same answer to every question (straight-lining). | No missing or invalid values; 15 duplicate rows; 30 straight-liners (20 after removing duplicates) |
| **2. Cleaning** | Converted codes to labels, put Age and Education in logical order, removed duplicates (kept the first copy), flagged straight-liners instead of deleting them, and built 8 topic scores by averaging each topic's questions. | `survey_clean.csv` (325 respondents) |
| **3. Exploratory analysis** | Demographic profile, topic and question averages, % Agree / Neutral / Disagree, Satisfaction and Loyalty by group, and Spearman correlations between topics. Kept deliberately simple and descriptive. | 14 summary tables and 11 charts |
| **4. Dashboard** | Built a static Excel dashboard with KPI cards, 6 charts and a Key Insights box. | `Survey_Dashboard.xlsx` |
| **5. Business insights** | Turned the numbers into findings, strengths and weaknesses, five recommendations and limitations. | Insights text |
| **6. Consolidation** | Combined all tables, charts and the insights text into a single workbook so the results are in one place. | `All_Results.xlsx` |

## Key decisions

- **Duplicates removed, straight-liners only flagged.** Exact copies are almost certainly entry errors; straight-liners may be genuine answers, so they were kept and marked.
- **Mapped codes by label, not by number.** Age and Education codes were not in logical order, so sorting by code would have scrambled the groups.
- **Spearman instead of Pearson.** Likert ratings are ordinal, so rank-based correlation is more appropriate.
- **Descriptive EDA only.** No regression or significance tests; the aim was a clear picture of the data that a beginner can follow.

## Key findings

1. Loyalty is highest at 3.57/5; Satisfaction averages 3.36/5, and only 34.2% score Satisfaction ≥ 4.
2. Citizen Care is the lowest-scoring area at 3.07/5, with 24.4% Disagree answers.
3. Trustworthiness is most strongly linked to Satisfaction (Spearman r = 0.71), then Fulfillment (r = 0.70).
4. Satisfaction is Loyalty's strongest link (r = 0.58), then Perceived Value (r = 0.56).
5. Master's Degree respondents score highest on both Satisfaction (3.49) and Loyalty (3.70); gender gaps are tiny.

## How AI was used

AI coding tools handled the heavy lifting: writing the notebooks and scripts and building the Excel files from prompts. The work was organised in stages, and each stage ended with a review before the next began.

- **Prompt-driven:** each stage started from a written prompt with clear goals, rules and expected outputs.
- **Checked, not trusted:** results were re-run from a clean state, tables were compared with their source files, and the numbers in the insights were cross-checked against the data.
- **Issues caught and fixed during review:** Pearson changed to Spearman, a chart layout that was cut off when printed, a text-cleaning bug that turned ">=56" into "=56", and a script that deleted chart images needed by another script.

## Project structure

```
survey_project/
  notebooks/    inspection, cleaning and EDA notebooks
  scripts/      config.py, build_dashboard.py, combine_outputs.py
  data/         cleaned survey data
  dashboard/    Survey_Dashboard.xlsx
  outputs/      All_Results.xlsx (all tables, charts and insights)
```

## Dashobard
<img width="826" height="752" alt="Screenshot 2026-12-09 141948" src="https://github.com/user-attachments/assets/84a5fab9-fd4f-4a41-8ead-fb2def2121b5" />



## Limitations

- Answers are self-reported from a single questionnaire.
- The sample is concentrated in ages 26–45 and Master's degree holders; the 56+ group has only 6 people.
- Correlation shows association, not causation.
- The file contains no question wording, so low-scoring questions can be identified but not interpreted in detail.
