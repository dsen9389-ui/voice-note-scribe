Voice Note Scribe Bot

Overview
This bot transcribes voice messages, creates bullet point summaries and can export the notes to a cloud document service. It is built with Python 3.11, aiogram 3.x and aiosqlite.

Features
- Instant transcription of voice messages using Whisper (placeholder implementation)
- Automatic generation of concise bullet point summaries
- Export of meeting notes to cloud document services

Local Setup
1. Install Python 3.11
2. Clone the repository
3. Create a virtual environment and install dependencies with pip install -r requirements.txt
4. Copy .env.example to .env and insert your Telegram bot token
5. Run the bot with python main.py

Free Cloud Deployment
Render
Create a new Python service, set the start command to python main.py, add the environment variable BOT_TOKEN and enable the free plan.

Koyeb
Create a new service, select Python 3.11 runtime, set the start command to python main.py, add BOT_TOKEN as an environment variable and deploy.
