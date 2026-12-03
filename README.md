# Semantic Product Search Engine

Product search over a prepared Amazon ESCI catalog stored in MongoDB. The backend
combines a fine-tuned MiniLM encoder, full-text keyword retrieval, spelling
correction, query expansion, and a blended cross-encoder reranker.

## Repository layout

```text
.
├── frontend/                   Next.js website
├── docs/                       Setup, architecture, training, and study guides
├── .github/                    GitHub Actions workflows
├── backend/                    Python application workspace
│   ├── api/                    HTTP API
│   ├── src/                    Shared Python modules
│   │   ├── data/               MongoDB catalog access
│   │   ├── search/             Correction, expansion, and ranking
│   │   ├── semantic/           Meaning-based search and evaluation
│   │   └── keyword_search/     Keyword search (BM25)
│   ├── scripts/                Import, packaging, and startup commands
│   ├── tests/                  Automated checks
│   ├── data/                   dataset/ source, training, and evaluation data
│   ├── models/                 Local model weights (Git ignored)
│   ├── indexes/                Derived vector caches (Git ignored)
│   ├── reports/                Created when evaluation saves reports (Git ignored)
│   └── colab/                  Generated upload bundles (Git ignored)
├── requirements.txt            Repository dependency entry point
└── pytest.ini                  Existing test discovery configuration
```

## Setup from a fresh checkout

Use Python 3.11 and Node.js 20.9 or newer. MongoDB is required to serve the app.
The offline evaluation runs from the prepared data and local model weights.

From the repository root, download and prepare the Amazon ESCI catalog
and its validation and test splits:

```sh
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m src.semantic.download_esci
python -m src.semantic.prepare_esci --pairs 20000 --validation-queries 200 --test-queries 200 --seed 42
```

Follow the [Colab training guide](docs/colab-training.md) to generate the bundle,
train the encoder, and export the weights. Follow the [backend model setup](docs/backend.md#prepare-data-and-models)
to put the encoder and reranker weights in place. Keep the MongoDB import for
the serving steps below.

### Run the app

From `backend/`, copy the environment template, configure your MongoDB connection and encoder path in `.env`, and start
MongoDB before importing the catalog:

```sh
cp .env.example .env
# Set MONGO_URI in .env and point SEMANTIC_MODEL_PATH at the installed encoder.
.venv/bin/python scripts/import_catalog.py
sh scripts/start_backend.sh
```

In another terminal, from the repository root:

```sh
cd frontend
npm ci
cp .env.example .env.local
# Fill in the Clerk development keys in .env.local for app sign-in.
npm run dev:frontend
```

The API uses port 8000. The frontend prints its URL at startup. The first
backend startup builds the product vectors. Later runs reuse the local index.

## Search flow

FastAPI routes in `backend/api/main.py` call the reusable search engine from
`api/search_service.py`. `src/search/product_search.py` prepares the query, finds
hybrid matches, and reranks them. Spelling rules live in `typos.py`; `hybrid.py`
combines keyword and semantic rankings.

Interactive API documentation: `http://127.0.0.1:8000/docs`.

## Model artifacts

The dataset and model weights are generated locally or in Colab. Keep the
prepared split and the model export from the same run when comparing numbers.
See the [Colab guide](docs/colab-training.md) for packaging, training, and
optional reranker fine-tuning.

## Documentation

- [Backend reading guide](backend/READING_GUIDE.md)
- [Backend commands and endpoints](backend/README.md)
- [MongoDB backend and model setup](docs/backend.md)
- [Architecture and configuration](docs/architecture.md)
- [Google Colab training](docs/colab-training.md)
- [Command reference](docs/commands.md)
- [Spelling and fine-tuning experiments](docs/typo-search.md)
- [Error analysis: where and why search fails](docs/error-analysis.md)
- [Learning to rank (LambdaMART) experiment](docs/learning-to-rank.md)
- [Study notes](docs/study-notes.md)

## Data and evaluation

MongoDB is the serving source of truth for all 42,617 Amazon product records.
Offline JSON files are import/evaluation artifacts; the API has no JSON fallback.
The search page also offers optional Google Shopping results through SerpApi.
Set `SERPAPI_API_KEY` in `backend/.env` and restart the backend; see the
[shopping setup](backend/README.md#google-shopping-search-optional). Shopping
results come from the external provider and do not use the MongoDB search index.
Local weights and vector caches are separate from the product database.
All local dataset files are under backend/data/dataset/, with raw/ and prepared/ subfolders.

## Search quality dashboard

The public `/quality` page shows how much each stage of the search pipeline
helps, measured on held-out Amazon ESCI test queries with human relevance labels
(Exact, Substitute, Complement, Irrelevant). It reports NDCG@10, MRR@10,
Recall@10, Hit@5 and per-stage latency, split into clean queries and queries
with typos, and includes examples where the pipeline helps most and where it
still fails.

| Stage | NDCG@10 | MRR@10 | Recall@10 | Hit@5 | p50 latency |
|---|---|---|---|---|---|
| Keyword (BM25) | 0.388 | 0.492 | 0.345 | 0.634 | 10 ms |
| + Spelling correction | 0.433 (+12%) | 0.546 | 0.380 | 0.693 | 44 ms |
| Semantic only | 0.440 (+13%) | 0.547 | 0.377 | 0.683 | 18 ms |
| Hybrid retrieval | 0.524 (+35%) | 0.633 | 0.465 | 0.794 | 55 ms |
| Hybrid + reranker (served) | 0.600 (+54%) | 0.699 | 0.532 | 0.847 | 1,485 ms |

992 test queries (200 clean, 792 with one synthetic typo) over 42,617 products; latency measured on 2 CPU threads.

### Reproduce the report

Run from `backend/` with the environment, prepared dataset, and weights from
the setup above. Set the model paths to the directories you installed. These
examples use the encoder layout from the backend setup guide.

```sh
export SEMANTIC_MODEL_PATH=models/esci-minilm-20k
export RERANKER_MODEL_PATH=models/ms-marco-MiniLM-L6-v2
.venv/bin/python scripts/evaluate_quality.py --split test --threads 2 --limit 50 --output /tmp/esci-quality-smoke.json
.venv/bin/python scripts/evaluate_quality.py --split test --threads 2
.venv/bin/python scripts/error_analysis.py --run
```

The first command is a 50-query smoke run. The second regenerates
[quality_report.json](backend/quality/quality_report.json), the full test split
used by the dashboard. The third reruns the [validation error analysis](docs/error-analysis.md)
and updates [error_analysis.json](backend/quality/error_analysis.json) and its
figures. The offline evaluator uses in-memory vector retrieval over the same
embeddings and does not require MongoDB. Compare the ranking scores with the
committed reports. Exact scores require matching weights, splits, and ranking
settings. Latency also depends on the machine and its runtime versions.

The dashboard shows pointwise 95% percentile intervals from 5,000 bootstrap resamples
for ranking scores, paired score changes, and latency summaries. A query family keeps
the clean query and its typo variants together during resampling. Paired, two-sided
randomization tests use 10,000 stage-label swaps at the family level. The dashboard
marks a comparison significant when the Holm-adjusted p-value is below 0.01, adjusting
across the reported comparisons, ranking metrics, and search groups.
See [Smucker et al. on paired retrieval comparisons](https://doi.org/10.1145/1321440.1321528)
and the [Holm adjustment documentation](https://search.r-project.org/R/refmans/stats/html/p.adjust.html).

See [Colab training and evaluation](docs/colab-training.md) for reproducible
validation and test comparisons. Amazon ESCI source attribution and license
are included with the prepared dataset.
