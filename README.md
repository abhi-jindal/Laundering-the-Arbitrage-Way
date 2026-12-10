# Laundering the Arbitrage Way: Currency Timing in Illicit Transactions

**QST843 Big Data Analytics – Team 7**
Abhi Jindal, Bill Odiase, Daaksha Arun, Jason Nguyen, Junqi Fang

## Overview
Only 0.13% of bank transfers are money laundering, so compliance teams need to know where to look first. Using PySpark on a Google Cloud Dataproc cluster, we analyzed all 179.7 million transfers in IBM's synthetic AML dataset, converted every amount to USD with official U.S. Treasury exchange rates, tested 18 hypotheses about currency, timing, payment format and account behavior, and built a logistic regression model (Spark MLlib) to rank transfers for review.

## Key findings
- ACH carries 88% of laundering; ACH transfers between different banks run at 8.2× the average rate.
- Laundering is 2.3× more common at weekends and 1.75× more common in business hours, even within ACH.
- 54% of accounts that use two currencies are involved in laundering, against 8% of single-currency accounts.
- Reviewing the top 5% of transfers ranked by our model catches 68% of laundering.

## Files
| File | What it is |
|---|---|
| `QST7-Laundering-the-Arbitrage-Way-Currency-Timing-in-Illicit-Transactions.ipynb` | Full analysis notebook with code, outputs and 18 charts |
| `QST7-Laundering-the-Arbitrage-Way.pdf` | Presentation slides |

## Data (not included, due to size)
- IBM Transactions for Anti-Money Laundering (HI-Large, 16 GB): https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml
- U.S. Treasury Reporting Rates of Exchange: https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange

## Tools
PySpark 3.5 (DataFrames, Spark SQL, MLlib), Google Cloud Dataproc and Cloud Storage, pandas, matplotlib.
