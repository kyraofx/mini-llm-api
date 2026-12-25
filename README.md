# Customer Classification

An AI-powered customer inquiry organizer built with Python, Streamlit, and the OpenRouter API.

*Part of [Workshop](https://github.com/kyraofx/workshop) — a collection of hands-on technical learning projects.*

**Category:** LLM Engineering  
**Learning Focus:** LLM API Integration  
**Created:** November 2026  
**Status:** Completed  
**Availability:** Local Only

## Overview

Customer Classification was created to explore LLM API integration, automated text classification, and data processing using Python.

The application helps businesses organize customer inquiries by automatically classifying messages, assigning priorities, and suggesting next actions. Users can upload customer data, review AI-generated results, and download the processed information.

## Features

- Customer inquiry uploads through CSV files
- AI-powered inquiry classification
- Priority assignment: High, Medium, Low
- AI-generated suggested next actions
- Interactive Streamlit interface
- Downloadable CSV results
- Input validation and basic error handling

## Technologies

- Python
- Streamlit
- pandas
- OpenRouter API
- GPT-OSS-20B
- HTTP and JSON

## How It Works

1. The user uploads a CSV file containing customer inquiries.
2. Python reads and processes the data using pandas.
3. Customer messages are sent to the LLM through the OpenRouter API.
4. The model generates a category, priority, and suggested action.
5. The processed results are displayed in the Streamlit interface.
6. The user downloads the organized data as a CSV file.

## Input Format

The uploaded CSV file must contain the following columns:

| Column | Description |
|---|---|
| `id` | Unique inquiry identifier |
| `customer` | Customer name |
| `message` | Customer inquiry or message |

## Project Structure

- `web_app.py` — Streamlit interface for uploading and classifying inquiries
- `analyzer.py` — Sends each inquiry to the LLM and collects the results
- `app.py` — Command-line version that classifies `inquiries.csv`
- `inquiries.csv`, `inquiries2.csv`, `invalid_inquiries.csv` — Sample input files
- `results.csv` — Example output
- `requirements.txt` — Project dependencies
- `.env.example` — Environment configuration template
- `.gitignore` — Excluded local and sensitive files

## How to Run

Clone the repository:

```bash
git clone https://github.com/kyraofx/mini-llm-api.git
cd mini-llm-api
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your OpenRouter API key:

```bash
cp .env.example .env
```

```env
OPENROUTER_API_KEY=your_api_key
```

The app reads `.env` in this folder first, then a shared `.env` one folder up (`workshop/.env`). Never commit `.env`; `.gitignore` keeps it out of Git.

Run the application:

```bash
streamlit run web_app.py
```

The application opens in your browser. Upload a CSV file to begin processing customer inquiries.

---

### About Workshop

Workshop is my personal collection of small technical projects created to explore technologies through hands-on learning and experimentation.

Projects are intentionally limited in scope. They may be deployed, run locally, remain experimental, or be unfinished. They are not intended for production use or active maintenance.

## Note

This is a portfolio demonstration using synthetic customer data. AI-generated classifications and suggested actions should be reviewed before use in real customer operations.
