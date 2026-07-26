# Ai_resume_parser

# AI Resume Parser & Candidate Matching System

An AI-powered application that parses resumes, extracts structured information, compares candidates with job descriptions, and ranks applicants based on skill matching using Large Language Models (LLMs).

## Features

- Parse PDF and DOCX resumes
- Extract structured candidate information
- Parse Job Descriptions into structured data
- Compare resumes with job descriptions
- Generate candidate match scores
- Rank candidates automatically

## Tech Stack

- Python
- Groq API (LLM)
- Pydantic
- PyPDF
- python-docx

## Project Structure

```
project/
│── resumes/
│── main.py
│── requirements.txt
│── .env
```

## Installation

```bash
git clone <repository-url>
cd project
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file.

```env
GROQ_API_KEY=your_api_key
```

## Run

```bash
python main.py
```

## Output

The application:

- Parses resumes
- Extracts structured information
- Matches candidates with the Job Description
- Generates a match score
- Ranks candidates

## Future Improvements

- FastAPI backend
- Streamlit/Web UI
- Database integration
- Support for more resume formatss
