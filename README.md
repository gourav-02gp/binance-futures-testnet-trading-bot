# Binance Futures Testnet Trading Bot

A modular command-line trading bot built using Python and Binance Futures Testnet API (Demo environment).

## Project Structure

trading_bot/
│
├── bot/
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   └── logging_config.py
│
├── logs/
├── cli.py
├── requirements.txt
└── .env

## Features

- Place MARKET orders
- Place LIMIT orders
- Price validation before order execution
- Error handling
- Logging system
- Secure API key storage using .env
- Modular architecture

## Tech Stack

- Python
- python-binance
- argparse
- dotenv
- Logging module

## Setup

1. Install dependencies:

pip install -r requirements.txt

2. Create .env file:

BINANCE_API_KEY=your_testnet_key  
BINANCE_API_SECRET=your_testnet_secret  

## Usage

MARKET Order:

python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.002

LIMIT Order:

python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.002 --price 61000

## Important Notes

- This project uses Binance Futures Testnet (Demo).
- Minimum notional value rules apply.
- Limit orders must respect market price validation.

## Author

Gourav Patil