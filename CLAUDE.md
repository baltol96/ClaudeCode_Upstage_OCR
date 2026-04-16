# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Receipt Expense Tracker — a 1-day sprint web app where users upload receipt images/PDFs and Upstage Vision LLM automatically parses them into structured expense data. No database; JSON file storage only.

## Development Commands

### Backend (Python FastAPI)
```bash
cd backend
python -m venv venv
source venv/Scripts/activate        # Windows
pip install -r requirements.txt
uvicorn main:app --reload            # Dev server at :8000
```

### Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev        # Dev server at :5173
npm run build      # Production build → dist/
npm run preview    # Preview production build
```

### Environment Variables
Copy `.env` to `backend/.env` (or configure in Vercel):
- `UPSTAGE_API_KEY` — Upstage API authentication key
- `VITE_API_BASE_URL` — Backend API base URL (optional, defaults to same domain)
- `DATA_FILE_PATH` — Path to expenses.json on server

## Architecture

### System Flow
```
Browser (React + Vite + TailwindCSS + Axios)
    │  HTTP REST
    ▼
FastAPI Backend
    POST /api/upload → PIL/pdf2image (Base64) → LangChain → ChatUpstage Vision LLM → JSON → expenses.json
    GET  /api/expenses → read expenses.json → response
    DELETE/PUT /api/expenses/{id} → update expenses.json
    GET  /api/summary → aggregate expenses.json
    │  GitHub Push → auto deploy
    ▼
Vercel (frontend static + backend serverless)
```

### Planned Directory Structure
```
receipt-tracker/
├── frontend/
│   ├── src/
│   │   ├── pages/          # Dashboard, UploadPage, ExpenseDetail
│   │   ├── components/     # DropZone, ParsePreview, ExpenseCard, SummaryCard, FilterBar, Badge, Modal, Toast
│   │   └── api/            # Axios instance (axios.js)
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── main.py
│   ├── routers/            # upload.py, expenses.py, summary.py
│   ├── services/           # ocr_service.py (LangChain+Upstage), storage_service.py (JSON R/W)
│   ├── data/
│   │   └── expenses.json
│   └── requirements.txt
├── vercel.json
└── .env
```

### LangChain OCR Pipeline
File upload → PIL/pdf2image → Base64 encode → `ChatUpstage` (model: `document-digitization-vision`) via LangChain chain → `JsonOutputParser` → structured expense object → append to `expenses.json`.

### Data Schema (expenses.json entries)
```json
{
  "id": "uuid-v4",
  "created_at": "ISO 8601",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{"name": "", "quantity": 0, "unit_price": 0, "total_price": 0}],
  "subtotal": 0, "discount": 0, "tax": 0, "total_amount": 0,
  "payment_method": "string",
  "raw_image_path": "uploads/..."
}
```

### Vercel Deployment Config
```json
// vercel.json
{
  "builds": [
    { "src": "frontend/package.json", "use": "@vercel/static-build" },
    { "src": "backend/main.py", "use": "@vercel/python" }
  ],
  "routes": [
    { "src": "/api/(.*)", "dest": "backend/main.py" },
    { "src": "/(.*)", "dest": "frontend/dist/$1" }
  ]
}
```

## Key Technical Decisions

- **No database** — `expenses.json` append-only storage. On Vercel serverless, file system resets between invocations; mitigate with `localStorage` on the client or deploy backend to Railway/Render instead.
- **OCR model** — Upstage `document-digitization-vision` via `langchain-upstage`. System prompt forces JSON-only responses.
- **PDF handling** — `pdf2image` requires Poppler installed on the system (`apt-get install poppler-utils` on Linux).
- **Design system** — TailwindCSS, primary color Indigo-600 (`#4F46E5`), font Pretendard (fallback: Noto Sans KR), category badges are color-coded by type.
- **File limits** — JPG, PNG, PDF only; max 10MB.
- **Scope** — No auth, no multi-user, Korean/English receipts only.

## Sample Receipts

`images/` contains test receipt images (emart, starbucks, CU, lotte, lotteria, ikea, uniqlo, CGV, megabox, medical, taxi) and a PDF sample for testing OCR. `images/ui/` contains UI mockup screenshots showing expected UI states and error scenarios.

## Backend Dependencies (requirements.txt)
```
fastapi==0.111.0
uvicorn[standard]==0.29.0
python-multipart==0.0.9
langchain==0.2.0
langchain-upstage==0.1.0
pillow==10.3.0
pdf2image==1.17.0
python-dotenv==1.0.1
```
