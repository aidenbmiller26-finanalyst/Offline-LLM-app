<div align="center">

# 📊 FinSight — Offline Financial Analyst

**A privacy-first financial document analyzer that runs entirely on your machine.**
Upload a CSV, JSON, TXT, or PDF and get an instant analyst-style dashboard — KPIs, trend charts,
anomaly detection, and risk flags — without a single byte leaving your device.

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

</div>

---

## ✨ Why FinSight?

Most financial-analysis tools require uploading sensitive documents to a third-party cloud.
FinSight flips that model: **all parsing, math, and summarization happen locally.** If you have a
local LLM runtime installed it will enrich the narrative; otherwise it falls back to fast,
deterministic heuristics — so it works fully offline, every time.

## 🎬 Demo

> _Add a screenshot or GIF of the app here, e.g._ `docs/demo.gif` _, then reference it below._

```
![FinSight demo](docs/demo.gif)
```

<!-- Replace the placeholder above once you've captured a short screen recording of an upload → analysis run. -->

## 🚀 Features

- **Multi-format ingestion** — parse CSV, JSON, TXT, and PDF documents.
- **KPI dashboard** — revenue, costs, net margin, and an automated risk signal at a glance.
- **Interactive charts** — multi-series trend area, period comparison bars, and a revenue-composition donut (Plotly).
- **Anomaly detection** — flags metrics that fall outside the recent baseline using z-scores.
- **Risk & opportunity scan** — surfaces risk flags, opportunities, and highlights from the content.
- **Period-over-period analysis** — start → end deltas for every detected numeric metric.
- **100% on-device** — no network calls; ideal for confidential financial data.
- **Optional local LLM** — richer summaries when a local model runtime is available.

## 📋 Prerequisites

- **Python 3.9+**
- A modern web browser (Streamlit opens the app in one automatically)
- _Optional:_ a local LLM runtime exposed on your `PATH` as `gemma` (see [below](#-optional-local-llm))

## 🛠️ Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd "Offline LLM App"

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the app
streamlit run app.py
```

The app opens at **http://localhost:8501**. Drag in a document — try the bundled
[`data/sample_financials.csv`](data/sample_financials.csv) — and click **Run local analysis**.

## 🤖 Optional: local LLM

If a local model runtime is available on your `PATH` as `gemma`, FinSight will call it automatically
for richer summaries. Configure it with environment variables:

```bash
export USE_OFFLINE_LLM=1     # 1 = use the local model (default), 0 = heuristics only
export LOCAL_MODEL=gemma4    # model name passed to the runtime (default: gemma4)
```

When no runtime is detected, FinSight transparently falls back to deterministic heuristics — no setup required.

## 📁 Project structure

```
.
├── app.py                       # Streamlit UI: layout, styling, charts
├── src/financial_app/
│   ├── ingestion.py             # File parsing (CSV / JSON / TXT / PDF)
│   ├── analysis.py              # Metrics, trends, anomalies, risk scoring
│   └── local_llm.py             # Optional local LLM integration + fallback
├── data/sample_financials.csv   # Example dataset to try the app
├── tests/test_analysis.py       # Unit tests
├── requirements.txt
└── .streamlit/config.toml       # Theme configuration
```

## 🧪 Running tests

```bash
pytest
```

## 🔒 Privacy

FinSight performs all processing on your machine. Documents are parsed in-memory (PDFs use a
short-lived temp file that is deleted immediately after extraction), and **no data is sent to any
external server**. See [SECURITY.md](SECURITY.md) for how to report vulnerabilities.

## 📄 License

Released under the [MIT License](LICENSE).
