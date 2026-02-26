📊 Trader Performance vs Market Sentiment

This project analyzes how Bitcoin market sentiment (Fear/Greed Index) influences trader behavior and performance on Hyperliquid.

The objective is to:
Quantify performance differences across sentiment regimes
Identify behavioral shifts in trading activity
Segment traders based on activity patterns
Propose actionable sentiment-aware trading strategies

📂 Repository Structure
trader-sentiment-analysis/
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── pnl_by_sentiment.png
│   ├── winrate_by_sentiment.png
│   └── segmentation_analysis.png
│
├── requirements.txt
├── README.md
└── .gitignore



⚙️ Setup & How to Run

1️⃣ Clone Repository
git clone <your-repo-link>
cd trader-sentiment-analysis
2️⃣ Create Virtual Environment (Recommended)
python -m venv venv
source venv/Scripts/activate   # Windows (Git Bash)
3️⃣ Install Dependencies
pip install -r requirements.txt
4️⃣ Run Notebook

Open:

notebooks/analysis.ipynb

Run all cells sequentially from top to bottom.

📈 Output Charts & Tables

The repository includes the following outputs in the /outputs folder:

PnL distribution by sentiment

Win rate comparison across sentiment regimes

Trade activity comparison

Frequent vs Infrequent trader performance analysis

All charts are generated directly from the notebook.

📄 Executive Summary (Short Write-Up)
Methodology

Two datasets were used: Bitcoin Fear/Greed sentiment data and historical Hyperliquid trader activity.

Data cleaning steps included:

Converting timestamps to datetime format

Extracting daily dates from trader timestamps

Aggregating trader data to daily per-account level

Merging trader performance with daily sentiment classification

Feature engineering included:

Daily PnL per trader

Win indicator (PnL > 0)

Average trade size

Trade count per day

Fee (activity proxy)

Trader segmentation (Frequent vs Infrequent based on median activity)

Key Insights

Profitability increases during Greed regimes.
Average daily PnL rises significantly from Fear to Extreme Greed, indicating stronger performance in bullish momentum environments.

Extreme Fear reduces win probability.
Win rate drops to ~42% in Extreme Fear conditions, reflecting increased uncertainty and reduced trading edge.

Traders increase activity during Fear periods.
Trade frequency, fees, and position sizes are higher during Fear regimes despite lower win rates, suggesting emotionally driven or reactive trading behavior.

Frequent traders outperform in Extreme Greed.
Frequent traders generate substantially higher returns during high-momentum periods, while infrequent traders struggle during euphoric phases.

Strategy Recommendations
Strategy 1 – Momentum Optimization

During Extreme Greed regimes:

Increase trading frequency selectively for historically frequent traders.

Limit exposure for infrequent traders.

Frequent traders demonstrate stronger performance in high-momentum environments.

Strategy 2 – Risk Management in Fear Regimes

During Extreme Fear regimes:

Reduce position size.

Reduce overall trading activity.

Apply stricter risk controls.

Lower win rates and higher volatility reduce predictive reliability.
