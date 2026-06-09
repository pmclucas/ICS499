# Getting Started Plan — AI-Powered Data Dashboard
## Text-Based Prototype (Phase 1 MVP)

---

## Overview

This plan walks through building a small-scale, text-based prototype that:
1. Loads data from two CSV files
2. Summarizes the data as plain text
3. Sends that summary to Claude via the Anthropic API
4. Prints Claude's report recommendations to the terminal

No UI, no report generation — just the core pipeline working end to end.

---

## Project Folder Structure

```
ai_dashboard/
├── main.py
├── data_loader.py
├── ai_engine.py
├── requirements.txt
├── .env
└── sample_data/
    ├── file1.csv
    └── file2.csv
```

---

## Step 1 — Set Up Your Project Folder

Create the folder structure above on your machine. Add two small CSV files inside `sample_data/` to test with. Made-up data is perfectly fine at this stage — for example:

- `file1.csv` — a sales file with columns like `date`, `product`, `revenue`, `region`
- `file2.csv` — a customer file with columns like `customer_id`, `name`, `region`, `signup_date`

The data does not need to be real or large. A few dozen rows is enough to test with.

---

## Step 2 — Install Dependencies

Create `requirements.txt` with the following contents:

```
pandas
anthropic
python-dotenv
```

Then run this command in your terminal from inside the project folder:

```bash
pip install -r requirements.txt
```

This installs:
- **pandas** — for loading and summarizing CSV files
- **anthropic** — the official Python SDK for calling Claude
- **python-dotenv** — for loading your API key from a `.env` file safely

---

## Step 3 — Store Your API Key Safely

Create a file called `.env` in the root of your project folder with this content:

```
ANTHROPIC_API_KEY=your_key_here
```

Replace `your_key_here` with your actual key from [console.anthropic.com](https://console.anthropic.com).

> **Important:** Never commit your `.env` file to GitHub. Create a `.gitignore` file and add `.env` to it so it is never accidentally uploaded.

```
# .gitignore
.env
```

---

## Step 4 — Build `data_loader.py`

This file has one job: load both CSVs with pandas and return a plain-text summary of each one. The summary is what gets sent to Claude — not the raw data rows.

The summary should describe:
- File name
- Row count
- Column names and their data types
- A sample row of values

**Example output from this module:**

```
File: sales.csv | 200 rows
Columns: date (datetime64), product (object), revenue (float64), region (object)
Sample values — date: 2024-01-01, product: Widget A, revenue: 149.99, region: North

File: customers.csv | 85 rows
Columns: customer_id (int64), name (object), region (object), signup_date (datetime64)
Sample values — customer_id: 1001, name: Jane Smith, region: North, signup_date: 2023-06-15
```

**`data_loader.py`:**

```python
import pandas as pd

def load_and_summarize(filepath1: str, filepath2: str) -> str:
    summaries = []

    for filepath in [filepath1, filepath2]:
        df = pd.read_csv(filepath)
        filename = filepath.split("/")[-1]
        row_count = len(df)
        columns = ", ".join([f"{col} ({dtype})" for col, dtype in df.dtypes.items()])
        sample = df.iloc[0].to_dict()
        sample_str = ", ".join([f"{k}: {v}" for k, v in sample.items()])

        summary = (
            f"File: {filename} | {row_count} rows\n"
            f"Columns: {columns}\n"
            f"Sample values — {sample_str}"
        )
        summaries.append(summary)

    return "\n\n".join(summaries)
```

---

## Step 5 — Build `ai_engine.py`

This file takes the text summaries from Step 4 and sends them to Claude via the Anthropic API. Claude is asked to read the data descriptions and recommend 3–5 useful report formats.

**`ai_engine.py`:**

```python
import anthropic
import os
from dotenv import load_dotenv

load_dotenv()

def get_report_recommendations(summary_text: str) -> str:
    client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

    message = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": f"""You are a data analyst assistant. Below are summaries of two CSV datasets.

Recommend 3 to 5 report formats that would provide useful insights from this data.
For each recommendation, include:
- A short title for the report
- What insights it would show
- Which columns from the data it would use

{summary_text}"""
            }
        ]
    )

    return message.content[0].text
```

---

## Step 6 — Build `main.py`

This is the entry point that ties everything together. It calls `data_loader.py` to get the summary, passes it to `ai_engine.py`, and prints Claude's recommendations to the terminal.

**`main.py`:**

```python
from data_loader import load_and_summarize
from ai_engine import get_report_recommendations

print("Loading CSV files...")
summary = load_and_summarize("sample_data/file1.csv", "sample_data/file2.csv")

print("\n--- Data Summary ---")
print(summary)

print("\nSending to Claude for analysis...")
recommendations = get_report_recommendations(summary)

print("\n--- Claude's Report Recommendations ---")
print(recommendations)
```

---

## Step 7 — Run It

From your terminal, inside the `ai_dashboard/` folder, run:

```bash
python main.py
```

If everything is set up correctly you will see:
1. The data summary printed to the terminal
2. Claude's report recommendations printed below it

This is the proof-of-concept moment. Claude has read your data and told you what reports make sense.

---

## What You Have at the End of Step 7

A working end-to-end pipeline:

```
CSV files
    ↓
data_loader.py  →  plain-text summary
    ↓
ai_engine.py    →  Anthropic API call
    ↓
Claude's report recommendations printed to terminal
```

No UI, no report generation, no complexity — just the core loop running.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|-------------|-----|
| `ModuleNotFoundError: anthropic` | Dependencies not installed | Run `pip install -r requirements.txt` |
| `AuthenticationError` | API key missing or wrong | Check your `.env` file and key value |
| `FileNotFoundError` on CSV | Wrong file path | Check that `sample_data/file1.csv` exists |
| Claude returns no content | `max_tokens` too low | Increase `max_tokens` to `2048` in `ai_engine.py` |

---

## Where to Go Next

Once this prototype runs cleanly, the natural next steps are:

1. **Parse Claude's response** into a numbered list so recommendations are easier to read
2. **Let the user pick** a recommendation by typing a number in the terminal
3. **Actually build the report** for the chosen format using pandas and export it as a CSV
4. **Add more files** — extend `data_loader.py` to accept any number of CSVs
5. **Add a Streamlit UI** — swap `main.py` for a browser-based interface (Phase 2)

---

*This document is part of the AI-Powered Data Dashboard capstone project.*
