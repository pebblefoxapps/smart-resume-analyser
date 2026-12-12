# Smart Resume Analyser

An explainable resume checker and job recommender for Malaysian job seekers. Upload a resume and get a transparent ATS-readiness score, improvement suggestions grounded in your own resume text, and live Malaysian job postings ranked by how well they fit.

Built by [Pebblefox](https://github.com/pebblefoxapps). Originally developed as a final-year Computer Science project.

> **Also available as an AI agent skill.** The scorer and job matching are packaged as [**Resume ATS Checker**](https://www.agensi.io/skills/resume-ats-checker) for Claude Code, Codex, Cursor and other agents on Agensi.

## What the score means

The ATS-readiness score measures how easily applicant tracking systems can parse a resume and how well it follows widely used resume conventions. Every point comes from a fixed, documented rule, so the same resume always gets the same score and every lost point can be traced to a specific check.

It is not a simulation of any particular ATS product, and it does not predict whether an employer will accept a resume.

## Features

- **Multi-format parsing:** PDF, DOCX and TXT, with a fallback chain (pdfplumber, then PyPDF2; python-docx for Word files).
- **Hybrid entity extraction:** spaCy NER plus a PhraseMatcher over a 1,379-entry skills database and regex contact detection, with an optional LLM cleanup pass for mis-tagged entities.
- **Job category classification:** Sentence Transformer embeddings with Logistic Regression, trained on ResumeAtlas (13,389 resumes, 43 categories). Predictions below 0.40 confidence go to one LLM call limited to the same 43 labels, falling back to the classifier's top prediction.
- **Transparent ATS-readiness scoring:** 11 rule-based checks in four weighted categories (Keywords 30%, Formatting 25%, Structure 25%, Content Quality 20%).
- **Dual-source job matching:** JSearch and LinkedIn Job Search queried in parallel, merged, de-duplicated and ranked by cosine similarity to the resume, with employment-type filters and per-source failure isolation.
- **Personalised suggestions:** deterministic rules decide which issues exist; the LLM only rewords the explanation using the candidate's own resume text.
- **User platform:** guest mode, email registration with OTP, Google sign-in, password reset, analysis history, score-trend chart and job bookmarks.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Flask 3, Flask-Login, Flask-SQLAlchemy, SQLite |
| NLP | spaCy 3.8 (`en_core_web_sm`) with PhraseMatcher |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`), PyTorch |
| Classifier | scikit-learn Logistic Regression |
| LLM | Llama 3.3 70B via the Groq API |
| Job data | JSearch and LinkedIn Job Search (RapidAPI) |
| Auth | Authlib (Google OAuth 2.0), Gmail SMTP for OTP emails |
| Frontend | HTML, CSS and JavaScript with Tailwind CSS |

## How it works

`POST /api/analyze` runs a six-stage pipeline:

```
1. Upload       validate and save the file
2. Parse        extract plain text (PDF / DOCX / TXT)
3. Extract      skills, education, contact details (spaCy + skills DB + regex)
4a. Classify    predict the job category (classifier, LLM only if unsure)
4b. Score       11 rule-based checks -> 0-100 ATS-readiness score
4c. Match       fetch live jobs, de-duplicate, rank by embedding similarity
5. Suggest      rule-based issues, explained in the candidate's own words
```

The LLM is used at three bounded points (entity cleanup, low-confidence classification, suggestion wording). It never sets a score or decides whether an issue exists, and every LLM step has a deterministic fallback.

## Setup

Requires Python 3.11.

```bash
git clone https://github.com/pebblefoxapps/smart-resume-analyser.git
cd smart-resume-analyser
python -m venv venv
source venv/bin/activate          # Windows: .\venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
python -m spacy download en_core_web_sm
```

Copy `backend/.env.example` to `backend/.env` and fill in your keys. Only `RAPIDAPI_KEY` and `FLASK_SECRET_KEY` are needed for the core features. Groq, Google sign-in and email are optional.

The trained classifier is not stored in the repository. Download the ResumeAtlas dataset to `backend/data/labeled/resume_atlas.csv`, then train it:

```bash
cd backend
python training/train_classifier.py
```

Run the app:

```bash
cd backend
python app.py                     # http://localhost:5000
```

## Project structure

```
backend/
  app.py                  Flask app and page routes
  api/                    analysis, bookmark and auth endpoints
  parsers/                resume text extraction
  ml/                     entity extraction, classifier, ATS scorer,
                          job matcher, suggestion engine, LLM client
  utils/                  job API clients, mailer, OAuth helpers
  training/               classifier training and evaluation
  scripts/                skills database builder, weight sensitivity analysis
  data/processed/         skills database
  data/raw/               synthetic diagnostic resumes and results
frontend/                 HTML pages and JavaScript
```

## Evaluation

- **Parsing:** every file in the diagnostic suite (PDF, DOCX and TXT) parsed successfully.
- **Classification:** 72% top-1, 86% top-3 and 91% top-5 accuracy on a held-out ResumeAtlas test set (43 classes). The low-confidence LLM path is not benchmarked separately.
- **ATS-readiness scoring:** scores span 39 to 98 across the synthetic suite, and each planted flaw is detected. Per-file results are in [`backend/data/raw/README.md`](backend/data/raw/README.md).
- **Robustness:** a 17-scenario weight sensitivity analysis gives Spearman correlations of 0.976 to 0.999 with the baseline ranking, so the ranking of resumes does not depend on the exact weights.
- **Usability:** a questionnaire with 50 participants rated the suggestions highest and the explanation of how the score is calculated lowest.

## Known limitations

- The score does not depend on a job description. It measures general readiness, not fit to a specific posting.
- Scoring was validated on synthetic resumes, not real labelled outcomes.
- Skill detection uses a closed vocabulary; the LLM cleanup pass reduces but does not remove misses.
- Entity extraction has known organisation and location false positives and no entity-level precision or recall evaluation.
- Job relevance is not measured with retrieval metrics such as Precision@K.
- The LinkedIn API free tier limits monthly requests; the app caches results and falls back to JSearch only.
- LLM features need the Groq API; template text is used when it is unavailable.

## License

Copyright (c) 2026 Pebblefox. All rights reserved. You may view the code, but you may not copy, modify or redistribute it without permission.
