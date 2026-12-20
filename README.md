# Akili Markets Trader

Systematic trading platform with a FastAPI backend and a Next.js dashboard. It generates signals, backtests strategies and paper trades, with strict risk limits enforced in code.

> **Educational project, not financial advice.** Trading carries a real risk of loss. Binance testnet and paper mode are the defaults.

## Features

- Momentum, mean reversion, breakout and scalper signals
- Backtesting, paper trading and performance tracking
- Live market data from Binance and Deriv
- Risk manager with hard caps on risk per trade, daily loss and drawdown
- Live trading stays locked until a paper record qualifies: 30 days, 100+ trades, 45% win rate and a 1.2 profit factor
- Plain-language trade explanations through Groq

## Tech stack

**Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, APScheduler, pandas
**Frontend:** Next.js 14, TypeScript, Tailwind CSS, React Query, Lightweight Charts

## Getting started

Backend (needs PostgreSQL and Redis):

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in your own values
uvicorn main:app --reload
```

Frontend:

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000/api" > .env.local
npm run dev
```
