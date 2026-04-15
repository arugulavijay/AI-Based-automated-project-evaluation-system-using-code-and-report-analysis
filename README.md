# EvalAI - Academic Evaluation System

Professional AI-powered system for evaluating student software projects, source code, and project reports.

## Features

- **AI Code Analysis**: Evaluates complexity, structure, quality, and maintainability.
- **Documentation Review**: Analyzes report completeness, clarity, and formatting.
- **Plagiarism Detection**: Scans for potential academic integrity issues.
- **GitHub Integration**: Ingest source code directly from public repositories.
- **Interactive Chat**: Chat with an AI assistant about the project report.

## Tech Stack

- **Frontend**: React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend**: Node.js, Express, MongoDB, Mongoose
- **AI**: Google Gemini 1.5 Flash, Meta Llama 3.2 (via Hugging Face)

## Getting Started

### Prerequisites

- Node.js (v18+)
- MongoDB (Local or Atlas)
- API Keys (Google Gemini or Hugging Face)

### 1. Backend Setup

```bash
cd server
npm install
cp .env.example .env # Configure your MONGODB_URI and JWT_SECRET
npm run dev
```

### 2. Frontend Setup

```bash
npm install
npm run dev
```

The application will be available at `http://localhost:8080`.
