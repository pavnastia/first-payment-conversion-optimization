# First-Payment Conversion Optimization

## Project Overview

This project evaluates the effectiveness of a low-balance reminder through an A/B test. The main objective is to increase first-payment conversion among newly registered users.

Users receive 20 bonus credits upon registration. In the test group, a pinned chat reminder appears when the balance reaches 5 credits or fewer and disappears after the first payment.

## Project Documentation

The full analysis includes SQL queries, BigQuery results, statistical calculations, visualizations, and step-by-step monitoring decisions.

- [Full documentation — English](https://app.notion.com/p/First-Payment-Conversion-Optimization-UA-424fe3d5200481699bd0c2327ebb33bd)
- [Full documentation — Ukrainian](https://app.notion.com/p/First-Payment-Conversion-Optimization-ENG-424fe3d520048181abadc03822dead57?source=copy_link)


## Project Objectives

- Estimate the required sample size and experiment duration using historical data.
- Monitor experiment performance on Days 1, 3, 7, 14, 21, and 28.
- Evaluate conversion rates, relative uplift, and statistical significance.
- Investigate experiment anomalies.
- Assess the impact of a fixed conversion window.
- Provide data-driven recommendations to the product team.

## Tools & Technologies

- SQL (GoogleSQL)
- Google BigQuery
- A/B Testguide
- Evan's Awesome A/B Tools
- Notion

## Key Results

| Metric | Cumulative conversion | 7-day conversion window |
|---|---:|---:|
| Control CR | 4.40% | 4.17% |
| Test CR | 4.71% | 4.40% |
| Relative uplift | +7.22% | +5.65% |
| P-value | 0.0156 | 0.1065 |

The preliminary historical baseline was 5.45%, with approximately 6,640 daily registrations and a target sample size of 27,614 users per group (10% relative MDE).

Two major anomalies were identified:

- Reminder events recorded for 89 control users.
- A 15-day gap in first reminder impression tracking.

Although the cumulative result was nominally statistically significant, the additional seven-day conversion-window analysis did not confirm significance.

## Product Recommendation

Do not proceed with a full rollout at this stage. Investigate and resolve the technical anomalies, then rerun the experiment with a predefined conversion window and stopping criteria.

## Repository Contents

- [SQL analysis](https://github.com/pavnastia/first-payment-conversion-optimization/blob/main/sql_analysis) — queries used for data validation, experiment monitoring, anomaly investigation, and final evaluation.

The original datasets are not included in this repository. To reproduce the analysis, the source CSV files must be loaded into BigQuery.
