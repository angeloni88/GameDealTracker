# Game Deal Tracker

Web dashboard + notification system for tracking PC game deals across 15+ stores. Add games to a watchlist with target prices, browse current deals, and get alerted via Telegram and Discord when prices drop.

Powered by the [CheapShark API](https://www.cheapshark.com/) — covers Steam, Epic, GOG, Humble Bundle, Green Man Gaming, Fanatical, and more.

## Features

- **Game Search** — search across all supported stores, add to watchlist with a target price
- **Deal Feed** — browse top deals with filters (store, sort, max price)
- **Game Detail** — current deals across all stores with price history
- **Watchlist Dashboard** — track all your watched games, current best prices, alert status
- **Price Alerts** — automatic checks every 6h, sends Telegram + Discord notifications when deals hit your target
- **Manual Check** — "Check Now" button for immediate price checks

## Download

### Windows

1. Go to the [Releases](https://github.com/angeloni88/GameDealTracker/releases) page
2. Download **GameDealTracker.exe**
3. Double-click the file — the app opens automatically in your browser
4. Follow the setup wizard to configure your Discord and/or Telegram notifications

No Python, no Docker, nothing else to install. Just download and run.

### Linux / macOS

Requires [Python 3.10+](https://www.python.org/downloads/).

```bash
# Download the latest release
# Extract the archive, then:
pip install -r requirements.txt
python run.py
```

The app opens automatically in your browser. Follow the setup wizard on first launch.

---

## Setting up notifications

On first launch, the app shows a setup wizard where you can configure your notification channels.
You can also access it anytime from **Settings** in the navigation bar.

### Discord (recommended — easiest)

1. Open your Discord server and go to the channel where you want to receive alerts
2. Click the gear icon (Edit Channel) → **Integrations** → **Webhooks**
3. Click **New Webhook**, give it a name (e.g. "Game Deals"), and click **Copy Webhook URL**
4. Paste the URL in the setup page

### Telegram

1. Open Telegram and search for [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the instructions to create a bot
3. Copy the **bot token** you receive
4. Send any message to your new bot, then open this URL in your browser (replace `YOUR_TOKEN` with your token):
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
5. Find your **chat ID** in the response (`"chat":{"id":123456789}`)
6. Enter both the token and chat ID in the setup page

---

## How to use it

1. Click **Search** in the navigation bar
2. Type a game name (e.g. "Hades") and hit Search
3. Set your target price and click **+ Watchlist**
4. Go back to the **Dashboard** to see your watchlist
5. Click **Check Now** to trigger an immediate price check

Prices are checked automatically every 6 hours. When a game drops to your target price, you'll get an alert on Discord and/or Telegram.

## Support

If you find this useful, consider supporting the project:

[![PayPal](https://img.shields.io/badge/PayPal-Donate-blue?logo=paypal)](https://paypal.me/angeloni88)
