# Invoice Processing Service

![tests](https://github.com/afiaahmedAI/Invoice-Processing-Service/actions/workflows/tests.yml/badge.svg)

A small service that takes invoice text, queues it, and returns structured JSON plus a one-line summary. An API service accepts the invoice, a worker processes it in the background, and the result is read back by job id.

## Block diagram

```
+-------------------------------------------------------------+
|  Client                                                     |
+------------------+----------------------------^-------------+
                   | POST /ingest               | GET /result/<job_id>
                   v                            |
+------------------+----------------------------+-------------+
|  API (FastAPI)                                              |
+---------+----------------------------------------^----------+
          | push job                               | read status
          v                                        |
+---------+---------+                    +---------+----------+
|  Redis queue      |                    |  Postgres (jobs)   |
+---------+---------+                    +---------^----------+
          | pop job                                | write result
          v                                        |
+---------+----------------------------------------+----------+
|  Worker: extract fields, build summary, save outcome        |
+-------------------------------------------------------------+
```

## How it works

1. `POST /ingest` stores a job in Postgres with status `QUEUED` and pushes it onto a Redis list.
2. The worker pops the job, extracts the fields, and saves the result with status `COMPLETED`, or `FAILED` with an error message.
3. `GET /result/{job_id}` returns the status, summary and extracted fields.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness check |
| POST | `/ingest` | Submit `raw_text` or a `file` |
| GET | `/result/{job_id}` | Status, summary and extraction |
| GET | `/jobs` | Recent jobs, optional `status`, `limit` (1 to 100), `offset` |

## Run it

```
cp .env.example .env
docker compose up --build
curl http://localhost:8000/health
```

Submit an invoice and read the result:

```
curl -X POST http://localhost:8000/ingest \
  -F $'raw_text=Invoice #INV-1001
From: Acme Corporation
Invoice Date: 2026-03-01
Currency: USD
Total Amount Due: 1200.50'

curl http://localhost:8000/result/<job_id>
```

You can also upload a text file with `-F "file=@sample_data/invoice_1.txt"`.

## Retries

The worker tries each job up to `MAX_ATTEMPTS` times (default 3), waiting `RETRY_DELAY_SECONDS` (default 1) between attempts, before marking it `FAILED`.

## Extracted fields

Required: `document_type`, `invoice_number`, `invoice_date`, `vendor_name`, `currency`, `total_amount`. Optional: `due_date`, `tax_amount`, `po_number`, `payment_terms`, `confidence_score`. A second example, `sample_data/invoice_2.txt`, includes a PO number and payment terms.

## Tests

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
ruff check .
```

The tests use Python 3.10 or newer (the Docker images use 3.11). The API tests replace the database and the queue with stubs, so they need no running services. They cover the field extraction, the defaults when nothing matches, and the `/health`, `/ingest` and `/result` endpoints.

## Project layout

```
api/        FastAPI service
worker/     queue consumer and extraction rules
shared/     pydantic schemas used by both
docs/       architecture notes
infra/k8s/  placeholder for manifests
tests/      pytest suite
```

## Limitations

- Extraction is a set of regular expressions. It works on plain-text English invoices that follow a labelled layout and will miss other formats. The vendor name stops at the next field label, so a vendor whose name contains a word such as Total or Invoice is cut short.
- Uploads and text larger than 1 MB (`MAX_UPLOAD_BYTES`) are rejected with HTTP 413.
- PDFs and images are not parsed. A binary upload is stored as a placeholder string.
- Line items and addresses exist in the schema but are never filled in. The PO number and payment terms are only picked up when they are labelled, for example `PO Number: PO-7731` and `Payment Terms: Net 30`.
- The confidence score is the weighted share of fields found in the text. It measures completeness, not whether the values are correct.
- There is no authentication. Jobs are not separated per user.
- Failed jobs are retried (3 attempts, 1 second apart by default) with the whole job repeated. The extractor is deterministic, so retries help with transient failures such as a database outage, not with input it cannot parse.
- The Kubernetes folder only holds a placeholder README.
- The tests stub the database and queue. The full Docker Compose stack is not covered by automated tests.
