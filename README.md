# Neo Bank Customer Analysis - Overview

This project uses a Le Wagon dataset from the fictional company Neo Bank, an online bank similar to Revolut. Neo Bank offers a modern, no hidden fees solution to banking.
There are four tables in the dataset: users, transactions, devices and notifications, all linked by user_id.

**Business question**: What makes a new customer become a core user?
The problem: Neo Bank has plenty of people signing up, but not all of them continue to use Neo Bank. Neo Bank doesn't know which customers are likely to keep using Neo Bank or why.
Our team analyzed the data to understand what makes a customer become a core user.

## Data
Le Wagon's Neo Bank case dataset (a fictional neobank), loaded into BigQuery.
Four tables, linked by `user_id`: **users**, **transactions**, **devices** and **notifications**.
Transactions run from January 2018 to May 2019

## Scope and definitions
| Term | Definition |
|---|---|
| Scope | Users who signed up in 2018, followed for their first three months (into early 2019 for late sign-ups) |
| Cohort | Users who signed up in the same quarter of 2018 (Q1–Q4) |
| Month after sign-up | 30-day periods: month 1 = days 0–29, month 2 = days 30–59, month 3 = days 60–89 |
| Retention rate | Users in the cohort active in month N ÷ users in the cohort × 100 |
| Core user | Made at least one transaction in each of their first three months |

## Approach
To answer the business question, we broke it into four parts, one per team member:
1. **Who stays?** Retention by sign-up quarter, and when customers drop off
2. **How fast do they start?** Time from sign-up to first transaction
3. **What do core users do?** How they use the bank compared with other users
4. **Who are they?** The profile of core users compared with other users

## Tools
BigQuery (SQL) · Looker Studio · GitHub · Trello · Python

## Key findings



## Business Recommendations





