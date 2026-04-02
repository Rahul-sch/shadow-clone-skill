# 🥷 Shadow Clone

**Turn any Discord VIP chat or Telegram signal group into a fully automated, sub-second execution engine.**

## The Problem

Thousands of people pay $100+/month for Discord and Telegram signal groups, but they **miss the trades** because they're at work, asleep, or just not fast enough. By the time you see "BUY NVDA 170" and open your broker, the move is already gone.

## The Solution

Shadow Clone is an OpenClaw skill that scaffolds a **FastAPI signal interception server**. It captures trade calls from Discord or Telegram, parses them in under 200ms, and routes them to a paper trader or live broker — automatically.

```
Discord/Telegram Signal → Webhook → Parse → Risk Check → Execute → Log
       "BUY NVDA 170 SL 168"                 ↓
                                     Paper Trader / Alpaca
```

## ✨ Features

- **🧠 Smart NLP Parser** — Understands 5 signal formats out of the box
- **📡 Dual Webhook Support** — Discord and Telegram receivers built-in
- **📄 Paper Trading Engine** — Zero config, no API keys needed to start
- **🏦 Alpaca Integration** — Bracket orders with stop-loss and take-profit
- **🛡️ Risk Controls** — Position sizing, daily loss limits, cooldown, duplicate detection
- **📊 SQLite Audit Trail** — Every signal logged, every execution tracked
- **⚡ Sub-200ms Latency** — Regex-based parsing, no heavy ML in the hot path

## 🚀 Quick Start

```bash
cd shadow-clone
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8000
```

Test it:

```bash
curl -X POST http://localhost:8000/test \
  -H "Content-Type: application/json" \
  -d '{"message": "BUY NVDA 170.00 SL 168.00 TP 175.00"}'
```

```json
{
  "status": "executed",
  "signal": {
    "ticker": "NVDA", "direction": "buy",
    "entry_price": 170.0, "stop_loss": 168.0, "take_profit": 175.0,
    "confidence": 1.0
  },
  "execution": {
    "order_id": "f1bb3160", "filled_price": 170.0,
    "quantity": 5, "message": "Opened BUY 5 NVDA @ $170.00"
  }
}
```

## 📡 Supported Signal Formats

| Format | Example | Confidence |
|--------|---------|------------|
| Standard | `BUY NVDA 170.00 SL 168.00 TP 175.00` | 1.00 |
| Emoji | `NVDA 🟢 Buy @ 170.00 \| SL: 168.00` | 1.00 |
| Alert | `🚀 NVDA Entry: 170.00 Stop: 168.00 Target: 175.00` | 1.00 |
| Options | `$NVDA calls 170` | 0.65 |
| Conversational | `Buying NVDA at 170, stop at 168` | 0.85 |

Custom patterns for your specific group = ~5 lines of regex.

## 🏗️ Architecture

```
shadow-clone/
├── server.py               # FastAPI entry (7 endpoints)
├── parser/
│   ├── signal_parser.py    # NLP engine with confidence scoring
│   ├── patterns.py         # 5 regex patterns (extensible)
│   └── normalizer.py       # Ticker/direction/price normalization
├── router/
│   ├── paper_trader.py     # Built-in paper trading (zero config)
│   ├── broker_base.py      # Abstract broker interface
│   └── alpaca_router.py    # Alpaca API integration
├── webhooks/
│   ├── discord_hook.py     # Discord webhook receiver
│   └── telegram_hook.py    # Telegram webhook receiver
├── storage/
│   └── trade_log.py        # SQLite audit trail
├── config.py               # Env-based config
├── requirements.txt
└── .env.example
```

## 🛡️ Risk Controls

| Control | Default | Description |
|---------|---------|-------------|
| Max Position Size | $1,000 | Per-trade capital limit |
| Daily Loss Limit | $500 | Stops routing after hitting floor |
| Cooldown | 30s | Min gap between same-ticker executions |
| Duplicate Window | 60s | Skip identical signals within window |
| Confidence Threshold | 0.50 | Skip low-confidence parses |

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/test` | Test signal parsing directly |
| `POST` | `/webhook/discord` | Discord webhook receiver |
| `POST` | `/webhook/telegram` | Telegram webhook receiver |
| `GET` | `/signals` | Recent signals list |
| `GET` | `/positions` | Open positions |
| `GET` | `/health` | Health check |

## 🔌 Setup Guides

- [Integration Guide](references/integration-guide.md) — Discord webhooks, Telegram bots, localtunnel/ngrok
- [Signal Formats](references/signal-formats.md) — All pattern details + how to add custom ones

## 🧪 Tests

```
✅ 10/10 parser tests passing
✅ Full server pipeline (parse → risk → execute → log)
✅ Risk controls (cooldown, duplicates, loss limits)
✅ Non-signals correctly rejected
```

## License

MIT

---

*Built with [OpenClaw](https://openclaw.ai) • Companion to [Quant-Vis](https://github.com/Rahul-sch/quant-vis-skill)*
