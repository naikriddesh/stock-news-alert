# Tesla Stock News Alert 📈

A Python script that monitors Tesla (TSLA) stock prices and automatically sends SMS alerts with relevant news articles via Twilio if the stock price fluctuates significantly.

## Features
- Fetches daily stock data using the Alpha Vantage API.
- Calculates daily price fluctuations.
- Fetches relevant news articles using NewsAPI if the price changes by more than a specified percentage.
- Sends SMS alerts directly to a verified phone number using Twilio.

## Setup
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Create a `.env` file in the root directory and add your API keys:
   - STOCK_API_KEY
   - NEWS_API_KEY
   - TWILIO_SID
   - TWILIO_AUTH_TOKEN
   - VIRTUAL_TWILIO_NUMBER
   - VERIFIED_NUMBER
4. Run the script: `python main.py`