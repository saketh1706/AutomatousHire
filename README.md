# AutomatousHire

> **Autonomous screening. Human decisions.**

AutomatousHire is a full-stack AI resume-screening web application built with **Flask**, **PyMuPDF**, and **Groq-hosted LLMs**. It evaluates batches of PDF resumes against a job description using a transparent weighted rubric, extracts verbatim evidence quotes, detects hidden prompt-injection text inside PDFs, and ranks candidates in a dark-mode recruiter dashboard.

---

## Features

- **Weighted Rubric Evaluation:** Scores every candidate on a 0–100 scale across **Skills Alignment (40%)**, **Relevant Experience (35%)**, and **Quantifiable Impact (25%)**, penalizing unverified skills listed only in keyword dumps.
- **Hidden-Text & Prompt-Injection Guard:** Inspects individual PDF text spans via PyMuPDF (`page.get_text("dict")`) to flag microscopic fonts (`< 2pt`) or pure white text (`#FFFFFF` / `16777215`), while treating all extracted resume text as untrusted data.
- **Blind Screening (Bias-Free Mode):** Optional toggle that anonymizes candidate names to `Candidate (Anonymized)` and instructs the evaluator to disregard university prestige, graduation year, gender, and geographic location.
- **Multi-Model Rate-Limit Failover & Caching:** Automatically fails over across Groq model buckets (`openai/gpt-oss-120b` → `openai/gpt-oss-20b` → `qwen/qwen3.8-27b`) on `429` errors and caches evaluations via SHA-256 hashing (`temperature=0`, `seed=42`) for consistent repeat runs.
- **Recruiter Workspace UI:** Single-file responsive dashboard featuring drag-and-drop batch PDF uploads, live search, verdict filtering, animated sub-score bars, collapsible tailored interview questions, print/PDF styling, and RFC 4180 CSV export with formula-injection protection.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3, Flask |
| **PDF Parsing & Security** | PyMuPDF (`fitz`) |
| **AI Inference** | OpenAI Python SDK → Groq API (`https://api.groq.com/openai/v1`) |
| **Models** | `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b` |
| **Frontend** | Single-file HTML / Vanilla JS / Tailwind CSS (CDN) |

---

## Project Structure

```text
automatoushire/
├── app.py                     # Flask backend, PDF scanner, caching & Groq AI evaluator
├── templates/
│   └── index.html             # Single-file recruiter dashboard UI
├── generate_ap_resumes.py     # (Optional) Script to generate sample test PDF resumes
├── requirements.txt           # Python dependencies
└── README.md
```

---

## Quick Start

### 1. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Install Dependencies
```bash
pip install flask pymupdf openai
```

### 3. Configure Your Groq API Key
Get an API key from [console.groq.com/keys](https://console.groq.com/keys) and set it as an environment variable:

**Windows (PowerShell):**
```powershell
$env:GROQ_API_KEY="gsk_your_api_key_here"
```

**Windows (Command Prompt):**
```cmd
set GROQ_API_KEY=gsk_your_api_key_here
```

**macOS / Linux:**
```bash
export GROQ_API_KEY="gsk_your_api_key_here"
```

### 4. Run the Application
```bash
python app.py
```

Open **`http://127.0.0.1:5000`** in your browser.

---

## Scoring Rubric & Verdicts

Each sub-score is evaluated independently from **0 to 100**, and `match_score` is calculated deterministically on the backend:

```text
match_score = round(0.40 * skills_score + 0.35 * experience_score + 0.25 * impact_score)
```

| Score Range | Verdict |
| :--- | :--- |
| **82 – 100** | `Strong Hire` |
| **68 – 81** | `Interview` |
| **50 – 67** | `Hold` |
| **0 – 49** | `Reject` |

---

## API Reference

### `GET /`
Renders the AutomatousHire web workspace (`templates/index.html`).

### `POST /screen`
Screens one or more uploaded PDF resumes against a job description.

**Request (`multipart/form-data`):**
- `job_description` *(string, required)* — Role requirements and responsibilities.
- `blind_mode` *(string, optional)* — `"true"` or `"false"` (default `"false"`).
- `resumes` *(file[], required)* — One or more `.pdf` files (25 MB max batch size).

**Response (`200 OK`):**
```json
{
  "blind_mode": false,
  "total_uploaded": 1,
  "total_processed": 1,
  "candidates": [
    {
      "candidate_name": "Jane Doe",
      "filename": "jane_doe_resume.pdf",
      "match_score": 88,
      "sub_scores": {
        "skills_score": 90,
        "experience_score": 85,
        "impact_score": 89
      },
      "verdict": "Strong Hire",
      "summary": "Two concise sentences summarizing fit and trade-offs.",
      "matched_skills": ["Python", "Flask", "SQL"],
      "missing_skills": ["Kubernetes"],
      "red_flags": [],
      "evidence_quote": "Reduced API response latency by 40% across 2M daily requests.",
      "interview_questions": [
        "Tailored technical question 1",
        "Tailored technical question 2",
        "Tailored behavioral question 3"
      ],
      "hidden_text_warning": false
    }
  ],
  "errors": []
}
```

---

## Responsible AI Disclaimer

AutomatousHire provides AI-assisted recommendations to support, not replace, human judgment. All hiring decisions should be reviewed by a qualified person and comply with applicable employment and anti-discrimination laws.
