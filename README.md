# Portfolio

My personal portfolio website built with Flask and deployed on Render.

Live site: https://portfolio-xpmq.onrender.com

## Built With
- Python (Flask)
- HTML / CSS
- SQLite
- Gunicorn
- Telegram Bot API

## Contact Form
Messages submitted through the contact form are saved to a local SQLite database (`portfolio.db`). Since Render's free tier resets the local filesystem on restarts, I also connected a Telegram bot to send me the messages directly so I don't miss anything.

The bot token and chat ID are kept in Render's environment variables (`TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`) and not hardcoded in the repo.

## Files
- `app.py` - Flask backend, database setup, and Telegram alert logic
- `templates/` - HTML pages
- `static/` - CSS files
- `procfile` - Render start command
- `requirements.txt` - Python dependencies
