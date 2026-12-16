# Resume Parser & Job Matcher (AI Mini Project)

An LLM-powered resume screening tool built with **Python**, **Groq** (`openai/gpt-oss-120b`), and **Pydantic**. It extracts structured requirements from a job description, parses `.pdf` and `.docx` resumes into clean JSON, scores each candidate from `0` to `100`, and saves the ranked results.

## How It Works

1. **Extract Job Requirements:** Parses the target job description into a structured `JobD` Pydantic model (`role`, `required_skills`, `preferred_skills`, `minimum_experience`, `education_requirements`, `responsibilities`).
2. **Read Resumes:** Reads `.pdf` files (`pypdf`) and `.docx` paragraphs + tables (`python-docx`) from the `resumes/` folder.
3. **Parse Candidate Profiles:** Uses Groq JSON mode to convert unstructured resume text into a validated `Resume` model (including nested `Experience` entries).
4. **Score & Rank Candidates:** Compares each parsed resume against the job description into a `MatchResult` (`score` + `details`), sorts candidates highest-to-lowest, saves all results to `results.json`, and prints the Top 2 and Lowest 2 candidates.

## Tech Stack

- **LLM API:** Groq (`groq`)
- **Structured Outputs:** Pydantic (`pydantic`)
- **Document Parsing:** `pypdf`, `python-docx`
- **Environment & Packaging:** `uv`, `python-dotenv`

## Project Structure

```text
day5/
├── resume_parser.py   # Main pipeline: JD extraction, resume parsing, scoring & ranking
├── resumes/           # Input folder for .pdf and .docx resumes
├── results.json       # Ranked JSON output generated after running
├── pyproject.toml     # Project metadata and dependencies
└── .env               # Local API key (ignored by Git)
```

## Setup & Run

1. **Install dependencies:**
   ```powershell
   uv sync
   ```
2. **Create a `.env` file** in this folder with your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```
3. **Add `.pdf` or `.docx` resumes** to `resumes/`, then run:
   ```powershell
   uv run resume_parser.py
   ```
