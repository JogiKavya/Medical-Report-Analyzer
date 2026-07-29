# MedAI Analyzer

A premium dark-mode medical-report analyzer that converts PDFs/images into clear, patient-friendly health insights. Built for academic demonstrations and easily extensible into a production healthcare SaaS.

## Features

- Responsive premium patient portal: dashboard, report upload, report insights, and report-aware AI chat.
- Secure Express API foundation with file validation, rate limiting, CORS, and Gemini integration.
- Report-value states (normal, high, low, critical), health score, risk snapshot, and recommended actions.
- Architecture ready for JWT roles (Patient, Doctor, Admin), MySQL persistence, OCR, exports, notifications, and doctor workflows.

## Architecture

```text
React + Vite client ──► Express API ──► Gemini AI
       │                      │
       └── Dashboard UI       ├── OCR pipeline (planned: Tesseract / PyMuPDF)
                              └── MySQL (planned: users, reports, values, analysis)
```

## Run locally

1. Install Node.js 20+.
2. From the project root run `npm install`, then `npm run install:all`.
3. Copy `server/.env.example` to `server/.env` and add credentials (optional for demo UI/API mode).
4. Start the app: `npm run dev`.
5. Open `http://localhost:5173`.

## Environment variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Enables live Gemini report analysis |
| `JWT_SECRET` | Used for production JWT authentication |
| `MYSQL_*` | MySQL connection settings |
| `PORT` | API port, default `5000` |

## Project structure

```text
client/src/     React pages, reusable UI, theme
server/src/     Express API routes and AI integration
server/.env.example  Environment-variable template
```

## Important medical note

MedAI must always present AI output as educational support—not a diagnosis or treatment plan. A qualified medical professional must review concerning or critical findings.

## Future scope

Add Tesseract/PyMuPDF OCR workers, MySQL models and migrations, JWT role guards, real email/PDF exports, multilingual translations, clinician review, charts, and audit logging before handling real patient data.
