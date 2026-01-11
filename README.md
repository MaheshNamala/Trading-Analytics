Web3 Trading Analytics — Market Sentiment vs Trader Behavior

This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts real trader performance and risk-taking behavior.
It aligns psychological market indicators with executed trades to uncover risk-on / risk-off trading signals.

This repository is designed to be fully reproducible in VS Code or Google Colab.

Project Structure

ds_Mahesh/
 ├── notebook_1.ipynb       # Main analysis (end-to-end)
 ├── notebook_2.ipynb       # (Optional) further experiments
 ├── csv_files/
 │    ├── fear_greed_index.csv
 │    ├── historical_data.csv
 │    └── merged_sentiment_trades.csv
 ├── outputs/
 │    ├── sentiment_vs_pnl.png
 │    ├── sentiment_vs_volume.png
 ├── ds_report.pdf
 └── README.md

Environment Setup

Recommended:

Python 3.10+

Jupyter / VS Code or Google Colab

Install dependencies:

pip install pandas numpy matplotlib seaborn scipy

How to Run

Open notebook_1.ipynb

Ensure both CSV files are in csv_files/

Run all cells from top to bottom

Outputs will be generated automatically:

csv_files/merged_sentiment_trades.csv

Charts inside outputs/

Methodology

Clean and normalize Bitcoin Fear & Greed Index

Clean and normalize historical trader executions

Align both datasets by calendar date

Compute trader metrics:

PnL, volume, net position, risk

Analyze relationship between sentiment and trader behavior

Generate lag-based Risk-On / Risk-Off signal

Statistical Techniques Used

Pearson correlation

Spearman rank correlation

Lagged sentiment analysis

Event-based comparisons (Fear vs Greed)

Alignment Strategy

Trades are grouped by Timestamp IST → date
Sentiment is grouped by date

They are merged using an inner join on date.

This ensures each observation reflects:

Market sentiment → Same-day trader behavior


Lagged sentiment is used to test predictability.

Key Insight

Fear creates large profit opportunities but extreme risk.
Greed creates stability but lower returns.

This allows construction of a dynamic risk-management signal.

Reproducibility Notes

No random numbers are used

All calculations are deterministic

CSV inputs fully define the output

Results will be identical on any machine

Possible Extensions

Add liquidation and funding-rate data

Intraday sentiment alignment

Machine learning model using sentiment as a feature

Strategy backtesting