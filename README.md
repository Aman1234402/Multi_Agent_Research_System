# Multi_Agent_Research_System

A LangChain-based research pipeline that searches the web, reads a relevant
page, drafts a structured report, and asks a critic model to evaluate the
report.

## How It Works

The pipeline in `pipeline.py` runs four stages:

1. **Search agent** — uses Tavily to find recent, reliable information.
2. **Reader agent** — selects a relevant URL and scrapes it for more detail.
3. **Writer chain** — combines the search and scraped results into a report.
4. **Critic chain** — scores the report and provides strengths and areas for
   improvement.

## Requirements

- Python 3.10 or later recommended
- A Groq API key
- A Tavily API key

## Setup

From the project directory, create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
python -m pip install -r requirements.txt
```

Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

## Run

```powershell
python pipeline.py
```

Enter a research topic at the prompt. The pipeline prints the search results,
scraped content, final report, and critic feedback.

## Project Structure

- `pipeline.py` — orchestrates the four-stage research workflow.
- `agents.py` — configures the Groq model, search/reader agents, writer chain,
  and critic chain.
- `tools.py` — defines the Tavily web-search and URL-scraping tools.
- `requirements.txt` — Python dependencies.

## Configuration

The default chat model is `openai/gpt-oss-120b`, configured in `agents.py`.
The Tavily search tool requests up to five results. The reader agent can scrape
up to approximately 3,000 characters of text from a selected page.

## Note

`tools.py` currently contains a module-level demonstration call to
`web_search.invoke(...)`. Because the tools module is imported before the
pipeline runs, this can make an extra Tavily request and may require a valid
Tavily key earlier than expected. For normal pipeline use, remove or comment
out that demonstration call.

## Troubleshooting

- **Missing API key:** confirm both variables are present in `.env` and that
  `python-dotenv` can locate the project `.env` file.
- **Module or package not found:** activate the virtual environment and rerun
  `python -m pip install -r requirements.txt`.
- **Page cannot be scraped:** the scraper depends on the target site's
  availability and may be blocked by anti-bot protections or network policy.
