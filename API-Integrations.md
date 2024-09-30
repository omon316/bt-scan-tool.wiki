# API Integrations

## GPT Integration
The GPT integration allows you to analyze scanned Bluetooth data using the OpenAI API.

### Configuration
1. Get your OpenAI API key from your account dashboard.
2. Set the key in your application's environment or `config.json`.

## Telegram Integration
Send real-time notifications to a Telegram chat when devices are discovered.

### Configuration
1. Create a Telegram bot via [BotFather](https://t.me/BotFather).
2. Note down your bot's API token.
3. Set the API token and chat ID in `config.json`.

When a new device is discovered, a notification will be sent to the specified chat.
