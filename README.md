# GTelegramBot

A working template for building Telegram bots with Python and the `python-telegram-bot` library. This code provides a solid foundation that can be used to build any Telegram bot by extending the command handler system and adding custom functionality.

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure the bot:**
   Create a `.env` file in the project root:
   ```
   TELEGRAM_BOT_TOKEN=your_actual_bot_token_here
   ```

## Usage

Run the bot:
```bash
python src/main.py
```

## Project Structure

```
GTelegramBot/
├── src/
│   ├── __init__.py
│   ├── main.py                    # Main entry point
│   ├── bot.py                     # Bot implementation
│   ├── command_handlers_manager.py # Manages command handlers
│   ├── command_handlers_registry.py # Registry for command handlers
│   ├── icommand_handlers_manager.py # Interface for command handlers manager
│   ├── icommand_handlers_registry.py # Interface for command handlers registry
│   └── commands/
│       ├── __init__.py
│       ├── icommand_handler.py    # Interface for command handlers
│       └── ping.py                # Example ping command handler
├── tests/                         # Test files
├── requirements.txt               # Python dependencies
├── pytest.ini                    # Pytest configuration
└── README.md
```

## Stopping the Bot

Press `Ctrl+C` in the terminal to stop the bot gracefully.

## Requirements

- Python 3.12+
- python-telegram-bot 20.7+
- python-dotenv 1.0.0+
- pytest (for testing)
- pytest-asyncio (for async test support)
- pytest-cov (for test coverage)
- pytest-mock (for mocking in tests)
