# 🤖 Browser Agent — AI-Powered Browser Automation

A ready-to-use browser automation agent that combines [browser-use](https://github.com/browser-use/browser-use) with Google Gemini and headless Chrome via CDP (Chrome DevTools Protocol).

## Features

- **AI-driven browser control** — Give natural language tasks, the agent executes them
- **Headless Chrome** — Runs on servers without display via CDP
- **Google Gemini integration** — Uses Gemini 2.0 Flash as the LLM
- **Plug-and-play** — Single Python script, no complex setup

## Installation

```bash
pip install browser-use playwright langchain-google-genai
playwright install chromium
```

## Usage

```bash
# Basic task
python browser_agent.py "Go to google.com and search for cats"

# With custom max steps
python browser_agent.py "Go to acoustic.ge and find all keyboards under 500 GEL" 50
```

## How It Works

1. Launches headless Chrome with remote debugging enabled
2. Connects browser-use agent via CDP
3. Agent uses Gemini to understand the task and control the browser
4. Cleans up Chrome on exit

## Configuration

Set your Gemini API key in `.env`:

```
GOOGLE_API_KEY=your-key-here
```

## Requirements

- Python 3.11+
- Google Gemini API key
- Playwright Chromium browser

## License

MIT
