# AI Resume Parser & Job Matching System

An AI-powered resume parsing and candidate ranking system that uses Large Language Models (LLMs) to extract structured information from resumes, analyze job descriptions, and evaluate candidate suitability based on job requirements.

The system automates resume screening by comparing candidate qualifications, skills, education, and experience against job descriptions and generating an overall match score.

## Features

- **Resume Parsing:** Extracts candidate details, skills, work experience, education, projects, and certifications from PDF and DOCX files.
- **Job Description Analysis:** Uses an LLM to identify required skills, preferred skills, education, experience requirements, and job responsibilities.
- **AI-Powered Matching:** Compares parsed resumes with structured job requirements to evaluate candidate suitability.
- **Match Scoring:** Generates an overall candidate match percentage between 0 and 100.
- **Skill Gap Analysis:** Identifies matching skills and missing important skills.
- **Candidate Ranking:** Automatically ranks candidates based on their match scores.
- **Batch Processing:** Processes multiple resumes from a directory in a single execution.
- **Structured JSON Output:** Uses Pydantic schemas to maintain consistent and validated data structures.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Groq API | LLM inference |
| GPT-OSS-120B | Resume parsing and job matching |
| Pydantic | Data validation and structured schemas |
| PyPDF | Extracting text from PDF resumes |
| python-docx | Reading DOCX resumes |
| python-dotenv | Environment variable management |
| JSON | Structured AI responses |

## How It Works

The application follows a multi-step AI processing pipeline using prompt chaining.

### 1. Job Description Parsing

The system sends the job description to the LLM and extracts structured information, including:
- Job role
- Required skills
- Preferred skills
- Minimum experience
- Educational qualifications
- Job responsibilities

Pydantic schemas ensure the extracted information follows a predefined structure.

### 2. Resume Extraction

The application supports PDF and DOCX resume formats.

It extracts text from each document and passes the content to the LLM, which identifies:
- Candidate name, email, and phone number
- Total years of experience
- Professional experience and internships
- Technical skills
- Educational qualifications
- Projects
- Certifications

### 3. Candidate Evaluation

The parsed resume and job description are passed to the LLM for comparison.

The system evaluates:
- Matching skills
- Missing important skills
- Experience requirement fulfillment
- Overall candidate suitability

### 4. Candidate Ranking

Each candidate receives a match score between 0 and 100.

Candidates are sorted in descending order based on their scores, allowing recruiters to identify the strongest matches and lowest matches.

## Project Structure

```text
AI-Resume-Parser/
│
├── resumes/
│   ├── candidate1.pdf
│   ├── candidate2.docx
│   └── candidate3.pdf
│
├── main.py
├── .env
├── .gitignore
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd AI-Resume-Parser
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install groq pydantic python-dotenv pypdf python-docx
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/).

### 5. Add Resumes

Place candidate resumes inside the `resumes/` directory.

Supported formats:
- PDF (`.pdf`)
- Word Documents (`.docx`)

### 6. Run the Application

```bash
python main.py
```

## Example Output

```text
Processing: candidate1.pdf
Score: 87.5

Processing: candidate2.docx
Score: 72.0

Processing: candidate3.pdf
Score: 45.0

Top 2 candidates:

Candidate 1 - 87.5%
Matching Skills: Python, SQL, Data Structures
Missing Skills: AWS
Experience Requirement: Met

Candidate 2 - 72.0%
Matching Skills: Python, OOP
Missing Skills: Cloud Computing
Experience Requirement: Met

Worst 2 candidates:

Candidate 2 - 72.0%
Candidate 3 - 45.0%
```

*The scores above are illustrative examples, not actual execution results.*

## Key Concepts Implemented

- Prompt Engineering
- Prompt Chaining
- Large Language Model Integration
- Structured Data Extraction
- Pydantic Data Validation
- JSON-Based LLM Responses
- Document Text Extraction
- AI-Based Candidate Evaluation
- Automated Candidate Ranking

## Future Improvements

- Build a web interface using React.js.
- Add resume upload functionality.
- Store candidate profiles and evaluation results in MongoDB or PostgreSQL.
- Implement semantic similarity using embeddings.
- Provide detailed skill-wise scoring instead of relying only on an overall LLM-generated score.
- Add downloadable candidate evaluation reports.
- Introduce configurable job descriptions for recruiters.
- Add safeguards against biased or inconsistent AI-based candidate evaluations.

## Disclaimer

This project is intended to assist with resume screening and candidate evaluation. AI-generated match scores should be treated as decision-support information rather than definitive hiring decisions. All candidate evaluations should be reviewed by a human recruiter.

---

**Developed using Python, Groq API, Pydantic, and Large Language Models.**
