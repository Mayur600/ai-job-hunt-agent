# AI Job Hunt Agent

An AI-powered job search assistant designed to help professionals discover relevant opportunities, evaluate job compatibility, identify recruiters, generate personalised outreach and manage job applications.

## Project Goal

Build an intelligent job-search system that reduces manual effort and helps candidates make informed career decisions.

## Key Features

- Resume parsing and skill extraction
- Job discovery from multiple sources
- Job description analysis
- Resume-to-job matching and scoring
- Explanation of why a job matches
- Recruiter discovery with verified contact sources
- Personalised email generation
- Human approval before sending emails
- Duplicate job detection
- Application tracking and history
- Daily automated job discovery

## Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| LLM | Google Gemini |
| Agent Orchestration | LangGraph |
| Backend | FastAPI |
| Frontend | Streamlit |
| Database | SQLite |
| PDF Processing | PyPDF |
| ORM | SQLAlchemy |
| Scheduling | APScheduler |
| Version Control | Git and GitHub |

## Project Structure

```text
AI-Job-Hunt-Agent/
├── frontend/
├── backend/
├── agents/
├── services/
├── integrations/
├── database/
├── tests/
├── data/
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## Safety and Reliability

- Never invent recruiter email addresses.
- Preserve the source of job and recruiter information.
- Never send an email without explicit user approval.
- Detect duplicate job listings.
- Maintain application history.

## Development Status

**Phase 1: Project setup and environment configuration — Completed.**

Further development will cover resume intelligence, job discovery, matching, recruiter research, outreach and application tracking.

## Author

Mayur Kulkarni