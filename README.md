   ----- Multi-Agent Research Assistant---------

A lightweight research pipeline built with LangChain, Gemini, Tavily, and Streamlit.

The system searches the web, extracts relevant content, generates a structured report, and evaluates the result with a critic chain.

Architecture:----
Topic
Search Agent
Reader Agent
Web Scraper
Writer Chain
Critic Chain
Result

----------features:----------

Tavily-based web search
LangChain agents and chains
URL selection
Multi-strategy web extraction
Gemini-based report generation
Automated report evaluation
Streamlit UI
Reusable Python pipeline

------------stack:---------------------

Python 3.13
LangChain / LangChain Core
Google Gemini
Tavily
Streamlit
Requests
Trafilatura
Readability
BeautifulSoup
lxml
python-dotenv
--------------Project Structure:-------------
.
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
└── src/
    ├── agents/
    │   └── agents.py
    ├── pipeline/
    │   └── pipeline.py
    └── tools/
        └── tools.py

File	Purpose
app.py	Streamlit UI
main.py	Gemini connectivity test
agents.py	Agents and LLM chains
tools.py	Search and scraping tools
pipeline.py	Pipeline orchestration
Setup
1. Clone:---
git clone <repository-url>
cd <repository-directory>

2. Create environment:----
python -m venv .venv


Windows:

.venv\Scripts\Activate.ps1


macOS/Linux:

source .venv/bin/activate

3. Install dependencies:--
pip install -r requirements.txt

4. Configure API keys:-

Create .env:

GEMINI_API_KEY=your_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key


Do not commit .env.

Run:
Streamlit:

streamlit run app.py

Gemini test
python main.py

-------------python pipeline:----------------

from src.pipeline.pipeline import run_research_pipeline

result = run_research_pipeline("The future of AI agents")

print(result["report"])
print(result["feedback"])

Pipeline
User Topic
    │
    ▼
Tavily Search
    │
    ▼
Reader Agent
    │
    ▼
Web Extraction
    │
    ├──────────────┐
    ▼              │
Writer Chain ◄─────┘
    │
    ▼
Critic Chain
    │
    ▼
Report + Feedback

------SEARCH:-----

The search agent uses Tavily to retrieve relevant web results.

READER:-

Selects the most relevant URL from the search results.

EXTRACTION:-

Content is extracted using:

Trafilatura
Readability
BeautifulSoup fallback

Extracted content is limited to approximately 5,000 characters per URL.

WRITER:---

Gemini generates the final structured report using the search and extracted content.

VRITIC:--

The critic chain evaluates the generated report and returns:

Score
Strengths
Areas for improvement

---------OUTPUT:-----------

The pipeline returns a result containing the generated report and critic feedback:

{
    "report": "...",
    "feedback": "..."
}

--------NOTES:--------
Search and scraped content should be independently verified.
Website access restrictions and rate limits apply.
Scraping may fail on JavaScript-heavy or protected websites.
API keys must be kept private.
The generated report should not be treated as authoritative without verification.

------------LICENSE:-----------

Apache License 2.0. See LICENSE.