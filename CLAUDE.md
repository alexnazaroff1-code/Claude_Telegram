# Claude Telegram Plugin

A Telegram bot that integrates Claude AI as a conversational assistant.

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. Run the bot:
   ```bash
   python bot.py
   ```

## Configuration

Set the following environment variables in `.env`:

- `TELEGRAM_BOT_TOKEN` — Your Telegram bot token from [@BotFather](https://t.me/BotFather)
- `ANTHROPIC_API_KEY` — Your Anthropic API key from [console.anthropic.com](https://console.anthropic.com)
- `CLAUDE_MODEL` — Claude model to use (default: `claude-sonnet-4-6`)
- `MAX_HISTORY` — Number of conversation turns to keep in memory (default: `20`)

## Features

- Conversational memory per Telegram user
- `/start` — Welcome message
- `/reset` — Clear conversation history
- `/help` — Show available commands
- Streams Claude responses for faster feedback
- Graceful error handling
