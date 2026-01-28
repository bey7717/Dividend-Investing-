S&P 500 Dividend Scoring Model 📊
This project implements a Weighted Scoring Model to evaluate and rank S&P 500 stocks based on their dividend performance and growth potential. It fetches real-time financial data using the Yahoo Finance API to calculate a normalized "Dividend Score" for each ticker.

🚀 Features

Automated Data Collection: Retrieves key financial metrics (Dividend Yield, Payout Ratio, Earnings Growth, etc.) directly from Yahoo Finance.


Custom Scoring Algorithm: Applies a weighted system to normalize different financial metrics into a single, comparable score.


Portfolio Ranking: Automatically sorts stocks to identify the top 10 dividend-performing assets.


Error Handling: Built-in handling for missing quotes and API errors during the data retrieval process.

🛠️ Tech Stack

Language: Python 
Libraries:
pandas: Data manipulation and analysis.
yfinance: Real-time financial market data.
numpy: Numerical operations.
scipy: Statistical functions

The model produces a ranked list of stocks. High-ranking stocks identified in the provided data include:
BXP (Boston Properties Inc.) 
VNO (Vornado Realty Trust Inc.) 
DLR (Digital Realty Trust Inc.)
