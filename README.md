# Exchange Bot

A Python Telegram bot that converts fiat currencies, Bitcoin and precious metals using the APILayer Exchange Rates Data API. It guides users through a Ukrainian-language, menu-driven conversion workflow.

## Features

- Convert between supported fiat currencies, Bitcoin, gold and silver, subject to API availability.
- Select source and target assets using Telegram reply keyboards.
- Enter an amount and receive the converted value and an indicative unit exchange rate.
- Validate numeric input and enforce an amount range greater than zero and up to 1,000,000.
- Maintain separate in-memory conversion sessions by Telegram chat ID.
- Handle HTTP request failures and unsuccessful API responses with user-facing error messages.

## Supported assets

| Category | Codes |
| --- | --- |
| Fiat currencies | UAH, USD, EUR, GBP, JPY, CNY, KZT, AED, PLN |
| Cryptocurrency | BTC |
| Precious metals | XAU (gold), XAG (silver) |

Gold and silver quantities are expressed in troy ounces. Actual asset and conversion-pair availability depends on the API provider and account plan.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Python | Application and conversion logic |
| pyTelegramBotAPI (TeleBot) | Telegram handlers and reply keyboards |
| requests | HTTP requests to the exchange-rate API |
| APILayer Exchange Rates Data API | Conversion data |
| python-dotenv | Environment-based configuration |

## Project structure

```text
exchangebot/
├── main.py           # Telegram bot, menus, sessions and input validation
├── api.py            # External conversion API client
├── config.py         # Environment variable loading
├── requirements.txt # Pinned Python dependencies
└── .gitignore
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Moon11ght/exchangebot.git
cd exchangebot
```

You need Python 3.10 or newer (recommended), an internet connection and API credentials.

### 2. Install dependencies

```bash
python -m venv .venv
```

Activate the virtual environment:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- Linux / macOS: `source .venv/bin/activate`

```bash
python -m pip install -r requirements.txt
```

### 3. Configure credentials

Create a `.env` file in the project root:

```dotenv
telegram_api_key=your_telegram_bot_token
exchange_api_key=your_exchange_api_key
```

Obtain a Telegram bot token through [BotFather](https://t.me/BotFather) and an API key for the [APILayer Exchange Rates Data API](https://apilayer.com/marketplace/exchangerates_data-api). Variable names are case-sensitive. Do not commit your `.env` file or real API keys.

### 4. Run the bot

```bash
python main.py
```

The bot runs using long polling.

## Bot commands

| Command | Description |
| --- | --- |
| `/start` | Start the bot and open the main menu |
| `/menu` | Reset the session and open the main menu |
| `/help` | Display conversion instructions |

## Usage

1. Send `/start` and select an asset category.
2. Choose the source asset.
3. Select the target asset from the menu.
4. Enter a positive numeric amount (for example, `100` or `25.50`).
5. View the conversion result and indicative unit rate.

## How it works

```mermaid
flowchart LR
    U[Telegram user] <--> B[TeleBot handlers]
    B <--> S[In-memory chat session]
    B <--> A[Conversion API client]
    A <--> E[APILayer Exchange Rates Data API]
```

The bot stores source and target selections in a per-chat `UserSession`. Once the amount is validated, the API client sends an HTTP GET request to the conversion endpoint with a five-second timeout. The response is rounded to two decimal places and presented to the user. The session is reset after a completed conversion attempt.

## Notes

- This is an informational conversion tool, not a trading or money-transfer service.
- Results depend on the API response, supported symbols and rate limits.
- Conversion results and displayed unit rates are rounded to two decimal places; very small values may lose precision.
- Session state is stored in memory and is not preserved when the bot restarts.

## Author

[Moon11ght](https://github.com/Moon11ght)
