# AI-Powered Data Dashboard — Design Document

**Project:** AI-Powered Data Dashboard
**Type:** Computer Science Capstone Project
**Version:** 1.0
**Date:** June 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Goals & Success Criteria](#2-goals--success-criteria)
3. [System Architecture](#3-system-architecture)
4. [Feature Breakdown](#4-feature-breakdown)
5. [Technology Stack](#5-technology-stack)
6. [Data Flow](#6-data-flow)
7. [AI Integration Strategy](#7-ai-integration-strategy)
8. [Report Format System](#8-report-format-system)
9. [Web App Transition Plan](#9-web-app-transition-plan)
10. [Suggested Enhancements](#10-suggested-enhancements)
11. [Risks & Mitigations](#11-risks--mitigations)
12. [Milestones & Timeline](#12-milestones--timeline)

---

## 1. Project Overview

The AI-Powered Data Dashboard is a tool that accepts one or more CSV files from the user, analyzes their structure and content using an AI model, and proposes intelligent report formats. The user selects a format and receives a generated CSV report as output.

The project is designed in two phases:

- **Phase 1 (Capstone MVP):** A local Python CLI or lightweight desktop app.
- **Phase 2 (Web App):** A hosted, browser-based version with expanded features.

### Core User Journey

```
User uploads CSV(s)
        ↓
System profiles the data (columns, types, row counts, relationships)
        ↓
AI generates 3–5 report format suggestions with descriptions
        ↓
User selects a format (or customizes one)
        ↓
System generates and outputs the report as a CSV file
```

---

## 2. Goals & Success Criteria

| Goal | Success Metric |
|------|----------------|
| Accept 1+ CSV files | Handles up to 10 CSVs with varying schemas |
| Intelligently suggest report formats | AI produces at least 3 distinct, relevant suggestions |
| Generate downloadable reports | Output CSV is well-formed and matches selected format |
| Gracefully handle bad data | Errors are caught with clear user-facing messages |
| Transition-ready architecture | Code is modular and separable into API + frontend |

---

## 3. System Architecture

### Phase 1 — CLI / Local App

```
┌─────────────────────────────────────────────────────┐
│                    User Interface                    │
│           (CLI prompts or Tkinter/Streamlit)         │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                  Orchestrator Layer                  │
│        (manages flow: ingest → analyze → select      │
│                    → generate → export)              │
└────────┬─────────────────────────────────┬──────────┘
         │                                 │
┌────────▼──────────┐           ┌──────────▼──────────┐
│   Data Profiler   │           │    AI Suggestion     │
│  (pandas-based)   │           │      Engine          │
│                   │           │  (OpenAI / Anthropic │
│ - column types    │           │       API)           │
│ - null counts     │           │                      │
│ - unique values   │           │ - generates formats  │
│ - relationships   │           │ - explains each one  │
└────────┬──────────┘           └──────────┬──────────┘
         │                                 │
┌────────▼─────────────────────────────────▼──────────┐
│               Report Generator                      │
│     (applies transformations, aggregations,          │
│           formatting, and exports CSV)               │
└─────────────────────────────────────────────────────┘
```

### Phase 2 — Web App

```
Browser (React frontend)
        ↓  REST or WebSocket
FastAPI backend (Python)
        ↓
Same Orchestrator / Profiler / AI / Generator modules (unchanged)
        ↓
Cloud Storage (S3 or local) for file I/O
```

The key architectural decision is to keep all business logic in Python backend modules from day one — the CLI or Streamlit UI in Phase 1 simply wraps those same modules. Transitioning to a web app then only requires writing the API layer and a React frontend.

---

## 4. Feature Breakdown

### 4.1 File Ingestion

- Accept single or multiple CSV files via file picker or drag-and-drop.
- Auto-detect delimiter (comma, tab, semicolon).
- Infer data types per column: numeric, date, categorical, free text, boolean.
- Report ingestion errors (malformed rows, encoding issues, empty files) clearly.
- Support for joining/merging multiple CSVs if they share a key column.

### 4.2 Data Profiler

The profiler generates a metadata summary sent to the AI. It should capture:

- Column names and inferred types
- Row count, null percentage per column
- Numeric columns: min, max, mean, standard deviation
- Categorical columns: cardinality, top 5 values
- Date columns: range, detected frequency (daily, monthly, etc.)
- Cross-file relationships (shared column names that could serve as join keys)

### 4.3 AI Suggestion Engine

The profiler metadata is sent as a structured prompt to an LLM. The model returns 3–5 report format suggestions, each containing:

- A short title (e.g., "Monthly Sales Summary by Region")
- A plain-language description of what the report shows
- The specific columns and aggregation logic it requires
- A confidence rating or relevance note

The AI is prompted in JSON mode so suggestions can be parsed reliably and displayed to the user.

### 4.4 Report Format Selection

The user is shown the suggestions and can:

- Select one as-is
- Edit a suggestion (modify columns, grouping, or aggregation)
- Request a new batch of suggestions with a natural-language hint
- Manually define a custom format

### 4.5 Report Generator

Takes the selected format definition and:

- Applies the specified filtering, grouping, and aggregation logic via pandas
- Handles missing values according to a configurable strategy (drop, fill, flag)
- Produces a clean, well-labeled CSV
- Optionally generates a summary row or metadata header at the top of the CSV

### 4.6 Export

- Downloads the result as a `.csv` file
- (Enhancement) Also exports as `.xlsx` with basic formatting
- Logs what transformations were applied (audit trail)

---

## 5. Technology Stack

### Recommended Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Language | **Python 3.11+** | Best-in-class data tooling; pandas, polars, and AI SDKs are all Python-native |
| Data processing | **pandas** (or **polars** for performance) | Industry standard for CSV manipulation and aggregation |
| AI API | **Anthropic Claude API** or **OpenAI API** | Both offer reliable JSON mode; Claude tends to produce well-structured analytical reasoning |
| Phase 1 UI | **Streamlit** | Fastest path to a working demo with file upload, dropdowns, and download buttons — no frontend code needed |
| Phase 2 backend | **FastAPI** | Async, typed, auto-generates OpenAPI docs, easy to deploy |
| Phase 2 frontend | **React + TypeScript** | Component model suits the multi-step wizard UX; TypeScript reduces bugs at scale |
| Phase 2 styling | **Tailwind CSS** | Utility-first, fast iteration, pairs well with shadcn/ui components |
| Testing | **pytest** | Unit test each module independently; mock the AI API calls |
| Dependency management | **uv** or **pip + requirements.txt** | uv is significantly faster and handles virtual envs cleanly |

### Why Streamlit for Phase 1

Streamlit lets you build a functional UI entirely in Python — no HTML, CSS, or JavaScript required. It handles file upload widgets, interactive selection menus, and file download buttons out of the box. This lets the team focus on the data pipeline and AI logic rather than UI plumbing for the capstone demo.

### Why FastAPI + React for Phase 2

When transitioning to a web app, the Python business logic stays 100% intact. FastAPI exposes it as a REST API, and the React frontend consumes it. This is a very common, well-documented architecture with abundant hiring-market relevance for a capstone portfolio piece.

---

## 6. Data Flow

```
Input CSVs
    │
    ▼
[Ingestion Module]
  - Load with pandas
  - Detect delimiter & encoding
  - Infer column types
  - Validate structure
    │
    ▼
[Profiler Module]
  - Compute statistics per column
  - Detect potential join keys across files
  - Build structured metadata dict
    │
    ▼
[AI Prompt Builder]
  - Serialize metadata to a clean prompt
  - Include any user hints or preferences
  - Request JSON-structured suggestions
    │
    ▼
[LLM API Call]
  - Returns 3–5 report format objects
    │
    ▼
[User Selection UI]
  - Display suggestions with descriptions
  - Allow edit or custom entry
    │
    ▼
[Report Generator]
  - Execute pandas transformations
  - Apply aggregations and groupings
  - Handle nulls and edge cases
    │
    ▼
[Export Module]
  - Write output CSV
  - Optionally append metadata header
  - Serve download to user
```

---

## 7. AI Integration Strategy

### Prompt Design

The quality of suggestions depends heavily on the prompt. A good prompt structure:

```
You are a data analyst assistant. Below is a profile of the uploaded dataset(s).
Based on this profile, suggest 3–5 meaningful report formats that would provide
business or analytical value to the user.

Dataset Profile:
{json_profile}

Return ONLY a valid JSON array. Each item must have:
- "title": string
- "description": string (1–2 sentences, plain language)
- "required_columns": list of column names
- "aggregation": describe grouping/aggregation logic
- "relevance_note": why this format suits this data
```

### JSON Mode

Use the API's JSON mode (or a system prompt enforcing JSON-only output) so suggestions can be parsed reliably without fragile string parsing.

### Fallback Handling

If the LLM returns malformed JSON or fewer than 3 suggestions, the system should retry once with a simplified prompt, then fall back to a set of generic default suggestions (e.g., row count by category, numeric summary statistics, date-range aggregation).

### API Key Management

Store API keys in environment variables (`.env` file, never committed to version control). In Phase 2, manage them as server-side secrets — the API key must never be exposed to the browser.

---

## 8. Report Format System

### Built-in Format Templates

In addition to AI-generated suggestions, provide a small library of always-available templates users can select directly:

| Template | Description |
|----------|-------------|
| Summary Statistics | Min, max, mean, median, std dev for all numeric columns |
| Frequency Table | Count and percentage for each unique value in a categorical column |
| Time Series Rollup | Aggregate a numeric column by a date column (daily/weekly/monthly) |
| Cross-tab | Count or sum a numeric column grouped by two categorical columns |
| Null Audit | Show null counts and percentages per column |
| Top-N Ranking | Rank rows by a selected numeric column, return top N |

These serve as fallbacks, examples, and a starting point for custom formats.

### Custom Format Builder (Enhancement)

A form-based interface where users can specify:

- Group-by columns
- Aggregation method (sum, count, mean, max, first)
- Sort order
- Optional filter conditions

---

## 9. Web App Transition Plan

The goal is zero rewrite of business logic. The transition adds a thin API layer on top of existing Python modules.

### Step 1 — Wrap Modules in FastAPI Endpoints

```
POST /api/upload          → ingest files, return profile ID
GET  /api/suggestions/{id} → return AI format suggestions for a profile
POST /api/generate        → run report generator, return download URL
GET  /api/download/{id}   → serve the generated CSV
```

### Step 2 — Build React Frontend

A multi-step wizard UI with these views:

1. **Upload** — drag-and-drop file zone, support for multiple files
2. **Profile Preview** — show column types, row counts, detected joins
3. **Suggestions** — card-based layout, one card per format suggestion
4. **Editor** (optional) — let user tweak selected format
5. **Download** — result preview and download button

### Step 3 — Deployment

For a capstone / portfolio deployment, the following are low-cost and straightforward:

- **Backend:** Render.com or Railway (free tier supports FastAPI)
- **Frontend:** Vercel (free, excellent for React apps)
- **File storage:** Local disk for MVP; S3 or Cloudflare R2 for production
- **Secrets management:** Environment variables in the hosting dashboard

---

## 10. Suggested Enhancements

These are beyond the MVP but worth noting for future iterations or to differentiate the capstone:

### Data Quality Scoring
Before generating suggestions, surface a data quality score to the user — flagging high null rates, duplicate rows, inconsistent date formats, or suspicious outliers. This helps users clean data before reporting.

### Natural Language Query
Allow the user to type a plain-English request like "show me monthly revenue by product category" and have the AI translate it into a format definition, bypassing the suggestion-selection step entirely.

### Chart Preview
After generating a CSV report, automatically render a basic chart (bar, line, or pie) as a visual preview inside the app. Libraries: `matplotlib` or `plotly` in Streamlit; Recharts in React.

### Multi-file Join Detection
If two CSVs share a common column (e.g., both have `customer_id`), automatically suggest join-based reports that span both files.

### Report History
Store a log of previously generated reports within a session (or across sessions in Phase 2 with a database) so users can regenerate or compare outputs.

### Export to Excel
Output an `.xlsx` file with basic formatting (bold headers, auto-column widths, freeze panes) in addition to CSV. This is straightforward with `openpyxl` and dramatically improves perceived quality for non-technical end users.

### Shareable Report Links (Phase 2)
Generate a short-lived URL for a report that can be shared with a colleague without requiring them to re-upload data.

---

## 11. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| LLM API cost overruns | Medium | Medium | Cache profiler output; only call API when data changes. Set a max token budget per call. |
| LLM returns unparseable JSON | Low | Medium | Use JSON mode; add retry logic; fall back to template suggestions |
| Very large CSV files cause slow processing | Medium | High | Stream reads with `chunksize` in pandas; add a file size warning |
| Sensitive data in uploaded CSVs | Medium | High | Add a data privacy disclaimer; process in-memory only; do not log row-level data |
| Ambiguous column types (e.g., "001" as numeric or ID) | High | Low | Allow user to override detected types in a pre-generation step |
| Scope creep during capstone | High | High | Lock MVP scope to the core 6-step flow; track enhancements as "backlog" |

---

## 12. Milestones & Timeline

Suggested schedule for a semester-length capstone:

| Week | Milestone |
|------|-----------|
| 1–2 | Project setup, repo, dependencies, design doc finalized |
| 3–4 | Ingestion module + Data Profiler complete with unit tests |
| 5–6 | AI Suggestion Engine working end-to-end (CLI test) |
| 7–8 | Report Generator with 3 built-in templates |
| 9–10 | Streamlit UI integrating all modules |
| 11 | Export module, error handling, edge case testing |
| 12 | Polish, documentation, demo prep |
| 13+ | (Optional) Begin Phase 2 FastAPI + React scaffold |

---

## Appendix: Directory Structure (Phase 1)

```
ai-data-dashboard/
├── app.py                  # Streamlit entry point
├── requirements.txt
├── .env.example
├── README.md
│
├── core/
│   ├── ingestion.py        # CSV loading and type inference
│   ├── profiler.py         # Statistical profiling
│   ├── ai_engine.py        # LLM prompt building and API calls
│   ├── report_generator.py # Pandas transformation logic
│   └── exporter.py         # CSV (and xlsx) output
│
├── templates/
│   └── formats.py          # Built-in report format definitions
│
└── tests/
    ├── test_ingestion.py
    ├── test_profiler.py
    ├── test_ai_engine.py
    └── test_report_generator.py
```

---

*This document is a living design artifact. Update it as scope, technology choices, or architecture evolves throughout the project.*
