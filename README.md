# Essential News

A fully automated daily news digest that uses AI to filter global news down to only the stories that affect the state of the world. No entertainment, no celebrity news, no fluff.

**Live site:** https://bm1815.github.io/essential-news

![Screenshot](screenshot.png)

## How it works

RSS feeds → Python script → Claude API → HTML page → GitHub Pages

1. Fetches the latest articles from international RSS feeds
2. Sends each one to Claude, which decides whether it is essential (wars, geopolitics, economic shifts, public health, major policy, disasters)
3. Summarizes the stories that pass in two sentences, with a note on why they matter
4. Publishes a fresh page every day via GitHub Actions

## Tech stack

Python, Anthropic Claude API, feedparser, Jinja2, GitHub Actions, GitHub Pages

## Run it locally

1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt`
3. Create a `.env` file containing `ANTHROPIC_API_KEY=your-key`
4. Run `python main.py` and open the generated `index.html`

## Cost

Under $0.50/month in API usage. Hosting and automation are free.
