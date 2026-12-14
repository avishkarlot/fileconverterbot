# Document Conversion Bot

This Telegram bot facilitates document conversion between different formats:

- **DOCX to PDF**
- **PDF to DOCX**
- **XLSX to CSV**
- **CSV to XLSX**

Install dependencies:
```sh
pip install -r requirements.txt
```

## Setup

1. Obtain a Telegram Bot API token from [BotFather](https://core.telegram.org/bots#botfather).
2. Set the token in the environment before starting the bot:

   ```sh
   export TELEGRAM_BOT_API_TOKEN="your-token-here"
   ```

   On Windows PowerShell:

   ```powershell
   $env:TELEGRAM_BOT_API_TOKEN = "your-token-here"
   ```

   The bot exits with a clear error if the variable is missing. Never commit the token to the repository.

## Running the Bot

Run the bot:
```sh
python main.py
```

## Usage

1. Start a chat with your bot on Telegram.
2. Send the `/start` command to the bot.
3. Upload a document. Supported formats are DOCX, PDF, XLSX, and CSV.
4. Select a format to convert the document to using the provided options.
5. The bot will convert the document and send it back to you.

![Usage Example](images/fileconverterbot.png)


```

