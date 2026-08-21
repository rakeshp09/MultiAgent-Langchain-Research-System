# Multi-Agent Research Assistant

An open-source research assistant that uses specialized AI agents to search
the web, extract source material, write a structured report, and review the
result.

Built with LangChain, Google Gemini, Tavily, and Streamlit.

## Overview

Enter a research topic and the assistant runs four stages:

1. The **Search Agent** finds recent web results with Tavily.
2. The **Reader Agent** selects a URL and extracts its content.
3. The **Writer Chain** creates a structured report.
4. The **Critic Chain** scores the report and suggests improvements.

The Streamlit UI displays each stage and provides a Markdown download. A
reusable Python pipeline is also available.

## Architecture

```mermaid
flowchart TD
    A[User enters a research topic] --> B[Streamlit UI: app.py]
    B --> C[Search Agent]
    C --> D[Tavily web search]
    D --> E[Search results]
    E --> F[Reader Agent]
    F --> G[Select relevant URL]
    G --> H[Web extraction tools]
    H --> I[Trafilatura]
    H --> J[Readability + BeautifulSoup fallback]
    I --> K[Scraped content]
    J --> K
    E --> L[Writer Chain]
    K --> L
    L --> M[Gemini research report]
    M --> N[Critic Chain]
    N --> O[Score and feedback]
    M --> P[Downloadable Markdown report]
```

## Technology

`Python 3.13` · `Streamlit` · `LangChain` · `Google Gemini` · `Tavily` ·
`Requests` · `Trafilatura` · `Readability` · `BeautifulSoup` · `lxml` ·
`python-dotenv`

## Quick Start

Requires Python 3.13, internet access, a [Google Gemini API key](https://ai.google.dev/),
and a [Tavily API key](https://tavily.com/).

### Install

```bash
git clone <repository-url>
cd MultiAgent-Langchain-Research-System
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For macOS/Linux, use `python3 -m venv .venv` and
`source .venv/bin/activate` instead.

### Configure

Create a `.env` file in the project root:

```dotenv
GEMINI_API_KEY=your_google_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Keep `.env` private. Start the application with:

```bash
streamlit run app.py
```

Open the local URL, enter a topic, and select **Run Research Pipeline**.

## Usage

### Python pipeline

```python
from src.pipeline.pipeline import run_research_pipeline

result = run_research_pipeline("The future of AI agents")

print(result["report"])
print(result["feedback"])
```

The result contains `search_results`, `scraped_content`, `report`, and
`feedback`.

### Connectivity check

```bash
python main.py
```

## Project Structure

```text
.
├── app.py                         # Streamlit interface and UI pipeline
├── main.py                        # Gemini connectivity smoke test
├── requirements.txt               # Python dependencies
├── LICENSE                        # Apache License 2.0
└── src/
    ├── agents/
    │   ├── __init__.py
    │   └── agents.py              # Search/reader agents and LLM chains
    ├── pipeline/
    │   ├── __init__.py
    │   └── pipeline.py            # Reusable pipeline orchestration
    └── tools/
        ├── __init__.py
        └── tools.py               # Tavily search and web scraping
```

## Limitations

- Verify search results and generated text independently.
- Scraping may fail on JavaScript-heavy, protected, or rate-limited sites.
- Respect website terms of service and provider quotas.
- Reports are research aids, not authoritative advice.

## Contributing

Open an issue or pull request with a focused change and clear validation notes.
Please do not commit secrets, generated output, or unrelated formatting changes.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE)
for the complete license text.