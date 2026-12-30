# HR Compass

**A CV screening tool that shows how it reached each score.**

I come from HR, and I wanted to see what AI can and cannot do in the first round of recruitment. HR Compass compares CVs with a job description, ranks the candidates and explains the result. The decision stays with the recruiter.

![Ranked candidates](docs/hr-ranking.png)

*All candidates in the pictures are invented.*

## What it does

- Reads CVs in PDF format and compares them with a job description
- Ranks candidates and shows the six parts of every score
- Lists matched skills and missing skills
- Flags wording that could lead to bias, such as gendered or age-related terms
- Writes a short analysis of each candidate with GPT-4o-mini (optional)
- Suggests interview questions and prepares email templates
- Exports the results as PDF and CSV

## How the scoring works

**Step 1: text comparison.** This runs on your own computer and costs nothing. The final score is a weighted sum:

| Part | Weight |
|---|---|
| Text similarity between CV and job description (TF-IDF) | 35% |
| Matched skills | 25% |
| Relevant experience | 15% |
| Keyword density | 15% |
| Culture fit (soft-skill words) | 5% |
| Seniority match | 5% |

![Score breakdown](docs/hr-scores.png)

**Step 2: AI analysis (optional).** With an OpenAI API key, GPT-4o-mini also reads each CV and writes a summary, skill gaps and a recommendation. It does not change the score from step 1. Without a key, the tool still works with step 1 only.

## Safety

- Known prompt injection phrases in CVs are removed before the text goes to the AI model
- Each AI answer is checked against a fixed format before it is used
- Each AI call is written to an audit log with time, cost and a note on personal data
- The API key is read from a local file that is not part of this repository

More detail: [SECURITY.md](SECURITY.md) and [DECISIONS.md](DECISIONS.md).

## Limits

- **Use the scores for ranking, not as a pass mark.** In my test, a well-suited invented CV scored only 47 out of 100, although it was correctly ranked first.
- Step 1 compares words, not meaning. It can miss a good candidate who uses different terms.
- The bias check uses simple word and name lists. It can miss bias and it can give false alarms.
- Personal data is detected but **not removed** before a CV goes to OpenAI. Do not use real CVs without a legal basis and the candidate's information.
- Scanned CVs without selectable text cannot be read.
- Recruitment tools are classed as high-risk under the EU AI Act. This is a learning project, not a product ready for real hiring.

## Run it

You need Python 3.11 or later.

```bash
git clone https://github.com/Leilabtl/hr-compass.git
cd hr-compass
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The app opens at http://localhost:8501.

For the AI analysis, copy `.env.example` to `.env` and add your OpenAI API key.

Run the tests (119):

```bash
python -m pytest
```

## Built with

Python, Streamlit, scikit-learn, pdfplumber, OpenAI API, ReportLab, pytest, Docker
