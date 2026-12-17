<div align="center">

# 🔎 SearchLiteX
### Mini Search Engine

**Crawl → Tokenize → Inverted Index → TF-IDF Rank → REST Search**

Python · Java 21 · FastAPI · PostgreSQL · Docker · pytest

[![Tests](https://github.com/jadu12git/SearchLiteX/actions/workflows/ci.yml/badge.svg)](https://github.com/jadu12git/SearchLiteX/actions/workflows/ci.yml)

</div>

## Overview

SearchLiteX is a document-focused search engine with an HTTP API. It ingests manually supplied documents or crawls explicitly provided public HTML URLs, maintains a PostgreSQL inverted index and ranks query matches using TF-IDF with cosine similarity. A **Java 21 command-line client** consumes the Python REST API.

## Architecture

```mermaid
flowchart LR
    A["Document or public HTML URL"] --> B["FastAPI ingestion + safe fetch"]
    B --> C["HTML extraction + tokenization"]
    C --> D[("PostgreSQL documents + term postings")]
    Q["User query"] --> E["Query tokenize + TF-IDF cosine ranking"]
    D --> E
    E --> R["Ranked JSON API results"]
    J["Java REST client"] --> E
```

## Features

- **HTML ingestion:** Explicit public HTTP(S) links with no redirects, public-IP checks, HTML-only responses and a 1MB body limit
- **Index:** Lowercase Unicode tokenization, term-frequency postings, and document metadata persisted in PostgreSQL
- **Ranking:** Log-scaled TF, smoothed inverse document frequency, cosine similarity; stable tie-breaking
- **Duplicate pages:** Re-crawling or re-adding the same URL updates its document and postings instead of creating duplicates
- **Search API:** Ranked results with titles, snippets, URLs and scores
- **Java:** Standalone Java 21 CLI invokes the live search endpoint
- **Tests:** pytest unit tests and actual Docker/PostgreSQL/API integration test

## Run locally

Requires Docker Desktop.

```bash
git clone https://github.com/jadu12git/SearchLiteX.git
cd SearchLiteX
docker compose up -d --build
curl http://localhost:8000/health
```

Swagger API: http://localhost:8000/docs

### Add documents

```bash
curl -X POST http://localhost:8000/api/documents \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.org/articles/python","title":"Python Search","content":"Python search engines use inverted indexes and ranking."}'

curl -X POST http://localhost:8000/api/documents \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.org/articles/java","title":"Java APIs","content":"Java applications communicate with REST APIs."}'
```

Crawl a public HTML page (network access required):

```bash
curl -X POST http://localhost:8000/api/crawl -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/"}'
```

Search:

```bash
curl 'http://localhost:8000/api/search?q=python%20search&limit=10'
```

Java 21 client (requires local JDK):

```bash
java java-client/SearchLiteXClient.java "python search"
```

## REST endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/health` | Database readiness |
| POST | `/api/documents` | Add or update text by URL |
| POST | `/api/crawl` | Fetch and index one public HTML URL |
| GET | `/api/documents` | List indexed documents |
| GET | `/api/search?q=...&limit=10` | Ranked matches |
| DELETE | `/api/documents/{id}` | Remove page and postings |
| GET | `/docs` | Interactive OpenAPI documentation |

## Verified local test results

**Local validation reported October 23, 2026:** The user ran the pytest suite successfully and observed `ALL SEARCHLITEX INTEGRATION CHECKS PASSED` against the Dockerized FastAPI service and real PostgreSQL database. These are locally reported results, not independent proof of CI success.

| Verification | Result |
|---|---|
| Python pytest suite | **Passed locally** (exact count not recorded) |
| Docker image and PostgreSQL startup | **Passed locally** |
| Live API + PostgreSQL integration suite | **Passed locally** |
| Duplicate URL handling, indexing and TF-IDF query | **Verified by integration suite** |
| Actual remote HTML crawling | **Not independently verified by existing integration suite** |
| Java client execution against API | **Not independently verified by existing integration suite** |
| GitHub Actions | **See live workflow status badge and Actions tab** |

## Tests

The live integration script requires Python 3.11 or newer (it uses exception groups and exception notes for cleanup diagnostics).

```bash
docker compose up -d --build
python3 tests/integration.py
```

For pytest without local installation:

```bash
docker run --rm -v "$PWD":/app -w /app python:3.12-slim sh -c "pip install -r requirements.txt && pytest -q"
```

The integration suite uses actual PostgreSQL + FastAPI containers to test upserts, duplicate URL handling, TF-IDF queries, empty queries, document listing, stale-posting removal after updates, and search-result removal after deletion. GitHub Actions also checks Python tests, the Java client compilation, and the live integration suite. See [Actions](https://github.com/jadu12git/SearchLiteX/actions) for real results.

## Ranking and indexing explained

On ingestion, SearchLiteX normalizes text to lowercase Unicode tokens and stores each document-term frequency as a PostgreSQL posting. Updating the same URL replaces its postings in one database transaction. At search time, it tokenizes the query, computes smoothed inverse-document-frequency weights across the indexed corpus, and ranks matching documents using cosine similarity. Results include the page URL, title, snippet and score. This straightforward implementation favors clarity and testability over large-corpus efficiency: the current ranking code reads all documents and postings into Python memory rather than performing candidate retrieval using a selective SQL posting-list intersection.

## Engineering trade-offs

| Decision | Benefit | Limitation |
|---|---|---|
| PostgreSQL inverted-index postings | Durable, inspectable indexing | Ranking currently loads the indexed corpus into application memory; not designed for large scale |
| TF-IDF cosine similarity | Explainable deterministic relevance | No semantic search, stemming, phrase or Boolean query operators |
| Explicit URL fetching | Constrained crawl scope | No recursive link traversal, robots.txt scheduling or crawling at scale |
| Same-URL upsert | Prevents duplicate pages on re-index | Different URLs with identical content remain separate documents |
| Java CLI over REST | Real cross-language client | Not an additional Java backend; Python implements indexing and ranking |
| Docker Compose | Reproducible local development | No authentication, TLS, observability or production orchestration |

**Security note:** The crawler rejects private/reserved DNS resolutions, disables redirects and proxy-env reliance, and restricts content size. Because DNS can change between checking and connecting, this is **not a production-grade SSRF defense**. Do not expose the crawl API publicly without stronger network egress restrictions, authentication and DNS pinning.

## Further verification and future development

- Exercise `/api/crawl` against a permitted public HTML page and verify the page can be found afterward; the live integration suite currently seeds documents directly rather than crawling the internet.
- Execute the Java 21 CLI against the running API to confirm the cross-language request path beyond Java compilation.
- Add crawler URL-policy tests using network-isolated fixtures and pagination/performance measurements. The existing live integration suite already checks posting replacement and deletion.
- Improve candidate retrieval by querying posting lists in PostgreSQL before scoring rather than loading all rows.

## Scope

Portfolio-scale educational search engine, **not Google-scale search infrastructure**. No external deployment is required; the repository contains configuration for local containerized execution. Production deployment would need authentication, quotas, robust URL fetch isolation, migrations, pagination and scalable retrieval/ranking.

**Built by [Joseph Adu](https://github.com/jadu12git).**
