# Multi-Agent AI Scientist

An autonomous, multi-agent research assistant that discovers academic literature, builds a research knowledge graph, identifies potential research gaps, evaluates hypotheses, and produces a structured literature review.

## Features

- **Literature retrieval:** searches academic sources including arXiv and Semantic Scholar, with an offline benchmark corpus available for reproducible runs.
- **Research extraction:** identifies methods, datasets, metrics, and subject-predicate-object relationships from retrieved papers.
- **Knowledge graph:** builds a NetworkX graph, calculates centrality, explores structural holes, and exports graph data and visualizations.
- **Hypothesis generation:** proposes research hypotheses informed by the retrieved literature and graph analysis.
- **Adversarial review:** evaluates and refines hypotheses through a Principal Investigator / Reviewer 2 feedback loop.
- **Publication generation:** creates Markdown, LaTeX, and PDF research-review artifacts.

## Architecture

The pipeline is coordinated by `main.py` and uses five specialized agents:

| Agent | Responsibility |
| --- | --- |
| Librarian | Retrieves papers and indexes their content for retrieval-augmented generation (RAG). |
| Data Miner | Extracts research information and constructs the knowledge graph. |
| Principal Investigator | Identifies research gaps and proposes testable hypotheses. |
| Reviewer 2 | Critically evaluates hypotheses and provides refinement feedback. |
| Postdoc / Writer | Synthesizes the findings into publication-ready artifacts. |

Supporting modules in `tools/` handle literature search, LLM access, retrieval, graph construction, manuscript schemas, and rendering.

## Project structure

```text
theScientist-main/
├── agents/                 # The five research agents
├── tools/                  # Search, RAG, graph, LLM, and manuscript utilities
├── tests/                  # Automated tests
├── output/                 # Generated reports and knowledge-graph artifacts
├── main.py                 # Pipeline entry point
├── requirements.txt        # Python dependencies
├── .env.example            # Environment-variable template
├── .gitignore
└── README.md
```

## Requirements

- Python 3.10 or newer
- pip
- An OpenRouter API key for LLM-enabled runs

## Setup

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/<your-username>/<your-repository>.git
   cd <your-repository>
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. Configure environment variables:

   **Windows (PowerShell):**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux:**

   ```bash
   cp .env.example .env
   ```

   Open `.env` and replace the placeholder with your OpenRouter API key. Never commit `.env` or share your API key publicly.

## Run the project

Run the full research pipeline with the default topic:

```bash
python main.py
```

Choose a research topic and adjust the number of papers or review iterations:

```bash
python main.py --topic "Federated Learning in Healthcare" --max-papers 20 --max-iterations 3
```

Run with the curated offline benchmark corpus:

```bash
python main.py --offline
```

See all available command-line options:

```bash
python main.py --help
```

## Output

Generated artifacts are written to `output/`. Depending on the run, these include:

- `literature_review.md` — research review in Markdown
- `literature_review.tex` — LaTeX source
- `literature_review.pdf` — rendered PDF
- `knowledge_graph.json` — structured knowledge-graph data
- `knowledge_graph.png` / `knowledge_graph.jpg` — graph visualizations
- `topics/` — topic-specific output directories

The repository includes sample output artifacts. New runs may update or create files in this directory.

## Run tests

From the project root, run:

```bash
pytest -v
```

## Security notes

- Keep API keys and other credentials in your local `.env` file.
- Do not commit private datasets, credentials, or personally identifiable information.
- Review generated research and citations before relying on or publishing the results. AI-generated hypotheses and summaries should be independently verified.

## License

See [LICENSE](LICENSE) for license information.
