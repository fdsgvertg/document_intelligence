# Document Intelligence System

Extract structured data from **invoices**, **contracts**, and **scanned forms**.

Pipeline: **Upload → OCR → Classify → Extract → Validate → Human Review Queue**

Comparable in spirit to AWS Textract, Google Document AI, and Rossum — implemented as a self-contained Python service.

## Features

| Capability | Implementation |
|------------|----------------|
| **OCR** | Digital PDF text via `pdfplumber`; scanned PDF/images via Tesseract (`pdf2image` + `pytesseract`) with light preprocessing |
| **Classification** | Weighted keyword/regex signals → invoice, receipt, contract, form, unknown |
| **Structured extraction** | Type-specific field extractors (invoice #, dates, amounts, parties, form KVs, etc.) |
| **Confidence scoring** | Per-field and overall confidence; OCR word-level scores when available |
| **Validation** | Required fields, arithmetic checks (subtotal + tax ≈ total), low-OCR / low-classification flags |
| **Human review queue** | Low-confidence docs flagged; review API supports approve / reject / correct |

## Quick Start

```bash
# System deps (Debian/Ubuntu)
# sudo apt-get install tesseract-ocr poppler-utils

pip install -r requirements.txt

cd /path/to/document_intelligence
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open http://localhost:8000/docs

### Process a document

```bash
curl -X POST http://localhost:8000/documents/process \
  -F "file=@samples/sample_invoice.pdf"
```

### Review queue

```bash
# List pending
curl http://localhost:8000/reviews/pending

# Approve / correct
curl -X POST http://localhost:8000/documents/{id}/review \
  -H "Content-Type: application/json" \
  -d '{"action":"approved","corrections":{"vendor_name":"ACME Corporation"},"notes":"Fixed vendor"}'
```

### Demo

```bash
python demo.py
```

Sample PDFs are in `samples/` (invoice, contract, employee form).

## Architecture

```
                    ┌─────────────┐
  PDF / Image  ──►  │  OCR Layer  │  pdfplumber (digital)
                    │             │  Tesseract (scanned)
                    └──────┬──────┘
                           ▼
                    ┌─────────────┐
                    │ Classifier  │  invoice | contract | form | …
                    └──────┬──────┘
                           ▼
                    ┌─────────────┐
                    │ Extractors  │  type-specific fields + confidence
                    └──────┬──────┘
                           ▼
                    ┌─────────────┐
                    │ Validation  │  required fields, math checks, thresholds
                    └──────┬──────┘
                           ▼
              high conf ──► COMPLETED
              low conf  ──► NEEDS_REVIEW ──► Human review API
```

## API

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/documents/process` | Upload & process PDF/image |
| `GET` | `/documents` | List processed documents |
| `GET` | `/documents/{id}` | Full extraction result |
| `GET` | `/reviews/pending` | Human review queue |
| `POST` | `/documents/{id}/review` | Approve / reject / correct |
| `GET` | `/health` | Service + Tesseract status |

## Configuration

Environment / `.env`:

- `FIELD_CONFIDENCE_THRESHOLD` (default `0.65`) — mark field for review below this
- `DOCUMENT_CONFIDENCE_THRESHOLD` (default `0.55`) — uncertain classification
- `AUTO_APPROVE_ABOVE` (default `0.85`) — skip review queue when overall conf ≥ this
- `OCR_DPI` (default `300`)
- `MAX_UPLOAD_MB` (default `20`)

## Extending

- **Vision-language model**: plug a VLM (e.g. GPT-4o / Claude / local LLaVA) into `extractors.py` for harder layouts; keep regex extractors as a fast path / fallback
- **Cloud OCR**: swap `ocr.py` for Textract / Document AI / Azure Read while keeping the same `OCRResult` interface
- **Persistence**: replace the in-memory `_DOCUMENTS` dict in `pipeline.py` with Postgres / S3
- **Templates**: add per-vendor invoice templates for higher precision on known layouts

## Production checklist

- [ ] Authn/authz on upload and review endpoints
- [ ] Virus scanning on uploads
- [ ] Persistent storage for files + extraction results
- [ ] Async processing (Celery / RQ) for large batches
- [ ] Metrics: extraction accuracy, review rate, OCR confidence histograms
