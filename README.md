# ⚡ TradingView → Rithmic Trading Bridge

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![uvloop](https://img.shields.io/badge/uvloop-0.19+-7B2D8B?style=flat-square)](https://github.com/MagicStack/uvloop)
[![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?style=flat-square)](https://docs.pydantic.dev)
[![Rithmic](https://img.shields.io/badge/Rithmic-R%7CProtocol%20API-003580?style=flat-square)](https://www.rithmic.com)
[![CME Group](https://img.shields.io/badge/CME%20%7C%20CBOT%20%7C%20NYMEX%20%7C%20Nasdaq-Futures-CC0000?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=flat-square)]()

**A production-ready async Python bridge connecting TradingView Pine Script strategy alerts to the Rithmic R|Protocol API™ for automated futures order execution on CME, CBOT, NYMEX, and Nasdaq exchanges.**

[Features](#-features) · [Architecture](#-architecture) · [Quick Start](#-quick-start) · [Alert Format](#-tradingview-alert-format) · [Security](#-security) · [Deployment](#-production-deployment)

</div>

---

## ⚠️ Safety Warning

**This software executes real futures contracts. Real money is at risk.**

- ✅ Always test on Rithmic **Paper Trading** before any live deployment
- ✅ Start with minimum contract sizes (1 contract)
- ✅ Verify your risk limits in `accounts.yaml` before going live
- ✅ Monitor logs continuously during initial deployment
- ✅ Have an emergency shutdown procedure ready before starting

---

## 🧭 Overview

The TradingView → Rithmic Bridge closes the gap between strategy development and live execution. When a Pine Script strategy fires an alert, this bridge receives the webhook, validates it via IP whitelist and secret header authentication, parses the payload using typed Pydantic v2 models, and routes the order to the correct Rithmic account — all within TradingView's strict 3-second webhook response window.

Built for professional futures traders running automated strategies through Rithmic's institutional-grade execution infrastructure.

---

## ✨ Features

- 🔀 **Multi-Account Routing** — Route different strategy signals to different Rithmic accounts from a single server
- ⚡ **Sub-3-Second Response** — Async architecture with uvloop ensures TradingView's timeout is always met
- 🔒 **Dual Security Layer** — IP whitelist (TradingView's published IPs) + `X-TV-Secret` header validation
- 📋 **Typed Signal Validation** — Pydantic v2 models reject malformed payloads before they reach the exchange
- 🔄 **Auto-Reconnect** — Exponential backoff reconnection handles Rithmic connection drops without manual intervention
- 📋 **Market + Limit Orders** — Full order type support with mandatory price validation for limit orders
- 📝 **Structured Audit Logs** — Every signal, order submission, and fill logged with timestamps for compliance
- 🏎️ **Fully Async** — Rithmic operations are non-blocking; multiple accounts execute in parallel
- 🖥️ **Health Endpoint** — `/health` reports server status and all configured account IDs

---

## 🏗️ Architecture

```mermaid
sequenceDiagram
    participant TV as TradingView\nPine Strategy Alert
    participant WH as FastAPI Webhook\nServer (uvloop)
    participant VAL as Signal Validator\n(Pydantic v2)
    participant AM as Account Manager
    participant RA as Rithmic Account A
    participant RB as Rithmic Account B
    participant EX as Exchange\nCME · CBOT · NYMEX

    TV->>WH: HTTPS POST /webhook
    WH->>WH: Validate IP whitelist\nValidate X-TV-Secret header
    WH-->>TV: 202 Accepted (immediate)
    WH->>VAL: Parse JSON payload
    VAL->>AM: TradingViewSignal (typed)
    AM->>RA: route if account_id matches
    AM->>RB: route if account_id matches
    RA->>EX: Submit via R|Protocol API
    RB->>EX: Submit via R|Protocol API
    EX-->>RA: Fill notification
    RA->>WH: Structured audit log
```

---

## 🗂️ Folder Structure

```
tradingview-rithmic-bridge/
├── src/
│   ├── webhook_server.py       # FastAPI app — IP whitelist, routing, background tasks
│   ├── rithmic_clients.py      # Rithmic client wrapper + AccountManager
│   ├── signal_models.py        # Pydantic v2 models — full signal validation
│   └── logging_config.py       # Structured JSON logging configuration
│
├── config/
│   └── accounts.yaml.template  # Template — copy to accounts.yaml and fill credentials
│
├── logs/                       # Auto-created structured audit log files
├── run_server.sh               # Server launcher (dev / production / custom port)
├── requirements.txt            # Python dependencies
├── QUICKSTART.md               # Full deployment checklist + Nginx + systemd guide
├── IMPLEMENTATION_SUMMARY.md   # Architecture decisions and technical notes
├── screenshots/                # Project screenshots
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Notes |
|-------------|-------|
| Python 3.10+ | Required for uvloop |
| Rithmic Account | Paper or Live (not TEST) |
| Rithmic API Access | Must pass R\|Protocol conformance test |
| TradingView Pro+ | Pro, Pro+, or Premium for webhook alerts |

### Installation

```bash
git clone https://github.com/Quantech-innovation/tradingview-rithmic-bridge.git
cd tradingview-rithmic-bridge

python3.10 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

cp config/accounts.yaml.template config/accounts.yaml
chmod 600 config/accounts.yaml      # Restrict read permissions
nano config/accounts.yaml           # Add Rithmic credentials
```

### Run — Development

```bash
./run_server.sh --dev
# Starts at http://0.0.0.0:8000 with auto-reload
```

### Run — Production

```bash
./run_server.sh --port 8000
# Then configure Nginx on port 443 → 8000 (see QUICKSTART.md)
```

---

## 📡 TradingView Alert Format

Paste into your TradingView alert **Message** field:

#### Market Order
```json
{
  "account_id": "ACCOUNT_A",
  "symbol": "{{ticker}}",
  "exchange": "{{exchange}}",
  "action": "{{strategy.order.action}}",
  "qty": {{strategy.order.contracts}},
  "order_type": "market",
  "tv_time": "{{time}}",
  "tv_strategy": "MyStrategy"
}
```

#### Limit Order
```json
{
  "account_id": "ACCOUNT_A",
  "symbol": "{{ticker}}",
  "exchange": "{{exchange}}",
  "action": "{{strategy.order.action}}",
  "qty": {{strategy.order.contracts}},
  "order_type": "limit",
  "price": {{strategy.order.price}},
  "tv_time": "{{time}}"
}
```

**Webhook URL:** `https://your-server/webhook`
> TradingView supports **ports 80 and 443 only.**

---

## 📋 Signal Payload Schema

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `account_id` | string | ✅ | Rithmic account ID to route to |
| `symbol` | string | ✅ | Symbol — e.g. `"ES"`, `"NQ"`, `"CL"` |
| `exchange` | string | ✅ | Exchange — e.g. `"CME"`, `"NYMEX"` |
| `action` | string | ✅ | `"buy"` or `"sell"` |
| `qty` | integer | ✅ | Contracts (> 0) |
| `order_type` | string | ❌ | `"market"` (default) or `"limit"` |
| `price` | float | ⚠️ limit only | Limit price |
| `tv_time` | string | ❌ | Alert timestamp (audit log) |
| `tv_strategy` | string | ❌ | Strategy name (audit log) |

---

## 🔐 Security

| Layer | Implementation |
|-------|---------------|
| **IP Whitelist** | Every request validated against TradingView's published server IPs |
| **Secret Header** | `X-TV-Secret` custom header checked on every POST |
| **File Permissions** | `chmod 600 config/accounts.yaml` |
| **TLS / HTTPS** | Nginx reverse proxy with Let's Encrypt (example in `QUICKSTART.md`) |
| **No Secrets in Code** | All credentials in `accounts.yaml` — always gitignored |
| **Immediate 202 Response** | Background task execution prevents timeout replay issues |

---

## 🖥️ Production Deployment

```bash
# Enable and start systemd service
sudo systemctl enable tv-rithmic-bridge
sudo systemctl start tv-rithmic-bridge
sudo systemctl status tv-rithmic-bridge

# Health check
curl https://your-domain/health
```

Full Nginx config, systemd service file, and pre-launch checklist in `QUICKSTART.md`.

---

## 📸 Screenshots

<div align="center">

| Health Endpoint | Webhook Audit Log | Configuration |
|:-:|:-:|:-:|
| ![Health](screenshots/health.png) | ![Log](screenshots/log.png) | ![Config](screenshots/config.png) |

*Screenshots coming soon.*

</div>

---

## ⚖️ Disclaimer

This software is provided as-is without warranty. The authors are not responsible for financial losses. Trading futures involves substantial risk. Always test with paper trading first and comply with your broker's API terms of service.

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
